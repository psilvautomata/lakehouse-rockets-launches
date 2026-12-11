# Lakehouse de lançamentos espaciais

Pipeline no Databricks com dados de lançamentos espaciais da **Launch Library 2**, da The Space Devs. O bundle em [databricks.yml](databricks.yml) implanta um job que executa os quatro notebooks em ordem, da extração às tabelas analíticas.

## Fonte e escopo

- **API.** O notebook de extração consulta `/2.2.0/launch/` no ambiente público de desenvolvimento `lldev`, sem chave de API. A fonte fornece uma amostra limitada e pode ter dados defasados. O contrato atual usa a estrutura da versão 2.2.0, que a The Space Devs classifica como fora de suporte. [Endpoint](https://lldev.thespacedevs.com/2.2.0/launch/) · [Documentação da Launch Library 2](https://lldev.thespacedevs.com/docs)
- **Cobertura.** A extração coleta todos os registros disponibilizados pelo endpoint, inclusive os lançamentos agendados, em páginas de até 100 registros. A gravação só ocorre depois de comparar o total coletado com `count`.
- **Escopo analítico.** A Silver inclui lançamentos concluídos e agendados. Na Gold, `Success`, `Failure` e `Partial Failure` são estados concluídos e a taxa de sucesso divide os sucessos pelo total de concluídos.

## Camadas

```text
Launch Library 2
  └─ 01_extract → launches.bronze.landing (JSON bruto no volume)
      └─ 02_bronze → launches.bronze.launches_raw (Delta)
          └─ 03_silver → launches.silver.lancamentos (Delta)
              └─ 04_gold → launches.gold.* (três tabelas Delta)
```

O catálogo `launches` contém os schemas `bronze`, `silver` e `gold`. Os nomes acima usam os valores padrão dos parâmetros `catalogo` e `dataset`.

| Etapa | Grão e decisão de armazenamento |
| --- | --- |
| [01_extract](01_extract.ipynb) | Um JSON consolidado em `/Volumes/{catalogo}/bronze/landing/{dataset}/launches.json`, com `source`, `count` e `results`. O arquivo é sobrescrito quando o conteúdo muda. |
| [02_bronze](02_bronze.ipynb) | Uma linha por versão do arquivo ingerida em `{catalogo}.bronze.{dataset}_raw`. O Auto Loader aceita sobrescritas, preserva `results`, acrescenta `_source_file` e `_ingested_at` e guarda o checkpoint no volume `checkpoints`. A validação compara `count` com o tamanho de `results`. |
| [03_silver](03_silver.ipynb) | Uma linha por lançamento em `{catalogo}.silver.lancamentos`, com contrato tipado, comentários de tabela e colunas e metadados de origem. O UUID da API vira `id_lancamento` e `last_updated` vira `atualizado_em`, a versão do registro em UTC. O `MERGE` insere chaves novas e atualiza apenas quando a versão recebida é mais recente. |
| [04_gold](04_gold.ipynb) | Uma linha por grupo analítico. O notebook recalcula as três tabelas com `CREATE OR REPLACE TABLE`, documenta o grão com `COMMENT` e confere a soma de cada tabela contra a contagem correspondente na Silver. |

A Silver converte datas para timestamps e coordenadas para `DOUBLE`. Para programas espaciais, retém o primeiro elemento de `program` quando disponível. Na Bronze, versões iguais para o mesmo UUID são desempatas pela ingestão mais recente. A Silver mantém os lançamentos já observados e confere a contagem e a unicidade das chaves contra os UUIDs distintos da Bronze.

### Qualidade na Silver

O notebook contabiliza as linhas que violam cada regra antes do `MERGE`.

| Regra | Ação |
| --- | --- |
| `id_lancamento` e `atualizado_em` obrigatórios | Falha o job se qualquer um estiver nulo. |
| Latitude em `[-90, 90]` e longitude em `[-180, 180]`, quando presentes | Falha o job se alguma coordenada estiver fora da faixa. |
| Probabilidade meteorológica em `[0, 100]`, quando informada | Marca `dq_probabilidade_invalida` e grava `NULL` na probabilidade. |
| Latitude e longitude disponíveis | Marca `dq_coordenada_ausente` quando falta alguma coordenada e mantém o lançamento. |

### Perguntas respondidas na Gold

| Tabela | Pergunta | Grão e cobertura |
| --- | --- | --- |
| `desempenho_por_foguete` | Quais provedores e famílias de foguetes concentram os lançamentos concluídos e têm as maiores taxas de sucesso? | Uma linha por provedor e família de foguete, apenas concluídos. |
| `lancamentos_por_pais_plataforma` | Quais países e plataformas concentram os lançamentos por ano e qual é sua taxa de sucesso? | Uma linha por ano, país e plataforma, com todos os lançamentos. |
| `probabilidade_vs_resultado` | Como as taxas de conclusão e sucesso variam entre lançamentos com probabilidade meteorológica menor que 50%, de 50% ou mais e sem previsão? | Uma linha por faixa de probabilidade, com todos os lançamentos. A taxa de conclusão pode ser calculada como `concluidos / total_lancamentos`. |

## Implantar e executar o Databricks Asset Bundle

Use a Databricks CLI em um workspace com Unity Catalog, computação serverless e acesso HTTPS a `lldev.thespacedevs.com`. A identidade do job precisa de acesso de leitura e escrita nos objetos do pipeline e de permissão para criar os objetos que ainda não existirem. A primeira execução cria os schemas e volumes necessários, além do catálogo se estiver ausente.

Na raiz do repositório, substitua `<workspace-host>` pelo domínio do seu workspace e execute os comandos abaixo. O target padrão é `dev` e o identificador do job é `launches_pipeline`. [Referência da Databricks CLI para bundles](https://docs.databricks.com/aws/en/dev-tools/cli/bundle-commands)

```bash
databricks auth login --host "https://<workspace-host>" --profile lakehouse
databricks bundle validate -t dev -p lakehouse
databricks bundle deploy -t dev -p lakehouse
databricks bundle run -t dev -p lakehouse launches_pipeline
```

Os parâmetros do job são `catalogo` (catálogo no Unity Catalog) e `dataset` (subdiretório da Landing, checkpoint e prefixo da tabela Bronze). Ambos usam `launches` por padrão e aceitam letras ASCII, números e `_`, começando por uma letra ou `_`. Para rodar em outro catálogo, passe `--params catalogo=outro_catalogo,dataset=launches` ao comando `bundle run`. Os destinos Silver e Gold são fixos dentro de cada catálogo.

Em **Jobs & Pipelines**, abra a execução e confira o status **Succeeded** do job e de cada uma das quatro tarefas. Para verificar a idempotência, execute o job novamente com os mesmos parâmetros e, se a API não tiver revisões nem novos lançamentos, confira no resultado do `MERGE` da Silver que zero linhas foram afetadas.

## Git folder no Databricks

Em **Workspace → Create → Git folder**, selecione **GitHub**, cole `https://github.com/psilvautomata/lakehouse-rockets-launches.git` e selecione a branch `main`. Use a Git folder para abrir os notebooks e sincronizar os commits. Para enviar commits pelo workspace, vincule uma conta GitHub com acesso de escrita ao repositório. [Guia de Git folders](https://docs.databricks.com/aws/en/repos/git-operations-with-repos)
