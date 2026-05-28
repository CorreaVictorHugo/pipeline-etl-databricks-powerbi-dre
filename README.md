# DRE Magazine Luiza 3.0 - Pipeline ETL com Azure Databricks e Power BI

Projeto de engenharia de dados e Business Intelligence desenvolvido para transformar dados de DRE em um pipeline analítico moderno, usando Azure Databricks, PySpark, Delta Lake, arquitetura Medallion e Power BI.

Este repositório representa a evolução de um estudo que começou em Excel e Power BI, passou por Python com SQL, e chegou a uma versão em nuvem com processamento distribuído e camadas Bronze, Silver e Gold.

Artigo no LinkedIn: [DRE Magazine Luiza 3.0 - Engenharia de Dados com Azure Databricks](https://www.linkedin.com/pulse/dre-magazine-luiza-30-engenharia-de-dados-com-azure-nunes-correa-igyhf/)

## Problema Resolvido

Empresas que dependem de planilhas para análise financeira geralmente enfrentam retrabalho, baixa rastreabilidade, risco de erro manual e dificuldade para escalar relatórios recorrentes.

Este projeto simula uma solução para esse cenário: transformar planilhas de DRE em uma base analítica confiável, organizada em camadas de dados e pronta para consumo em dashboards executivos.

## Valor Entregue

- Redução de tratamento manual no Power BI
- Padronização das contas contábeis antes da análise
- Separação entre dado bruto, dado tratado e dado analítico
- Rastreabilidade do fluxo de dados do Excel até o dashboard
- Base preparada para atualização recorrente e integração com ferramentas de BI
- Demonstração prática de uma arquitetura moderna de engenharia de dados em nuvem

## Competências Demonstradas

- Construção de pipeline ETL em ambiente Databricks
- Desenvolvimento com Python, Pandas e PySpark
- Organização de dados com arquitetura Medallion
- Persistência em Delta Lake
- Modelagem de camada analítica para Power BI
- Documentação técnica de projeto de dados
- Cuidados com versionamento, organização de repositório e segurança de credenciais

## Visão Geral

O objetivo do projeto é demonstrar como dados financeiros originalmente mantidos em planilhas podem ser organizados em um fluxo de dados mais confiável, rastreável e escalável.

O pipeline lê arquivos Excel com demonstrativos financeiros, carrega os dados no Databricks, aplica regras de limpeza e padronização com PySpark, gera uma camada analítica em Delta Lake e disponibiliza a tabela final para consumo no Power BI.

## Arquitetura

![Arquitetura do projeto](arquitetura.png)

```mermaid
flowchart LR
    A["Planilhas Excel - DRE 2023/2024"] --> B["Azure Databricks Volume"]
    B --> C["Bronze - dados brutos em Delta"]
    C --> D["Silver - limpeza, padronização e classificação"]
    D --> E["Gold - indicadores e variação YoY"]
    E --> F["Unity Catalog / tabela dre_gold"]
    F --> G["Power BI Dashboard"]
```

## Tecnologias Utilizadas

- Azure Databricks
- PySpark
- Delta Lake
- Unity Catalog
- Python
- Pandas
- SQL
- Power BI
- Excel

## Possíveis Aplicações em Projetos Reais

Este tipo de solução pode ser adaptado para:

- Automatização de DRE, fluxo de caixa e relatórios financeiros
- Consolidação de planilhas de múltiplas unidades ou filiais
- Criação de bases analíticas para dashboards gerenciais
- Migração de processos manuais em Excel para pipelines em nuvem
- Integração entre Data Lake, Databricks e Power BI

## Evolução do Projeto

| Versão | Abordagem | Objetivo |
| --- | --- | --- |
| 1.0 | Excel + Power BI | Criação do dashboard a partir de planilhas estruturadas |
| 2.0 | Python + SQL + Power BI | Tratamento dos dados antes da visualização |
| 3.0 | Azure Databricks + PySpark + Delta Lake + Power BI | Pipeline em nuvem com arquitetura Medallion |

## Camadas do Pipeline

### Bronze

Responsável por receber os dados brutos das planilhas de DRE. Nesta etapa, os arquivos de 2023 e 2024 são lidos e consolidados, mantendo rastreabilidade da origem.

Notebook principal: `01_ingestao_bronze.ipynb`

### Silver

Responsável pela limpeza e padronização dos dados. As principais transformações incluem:

- Remoção de acentos e padronização dos nomes das contas contábeis
- Conversão dos tipos de dados
- Remoção de duplicidades
- Classificação das contas em categorias como Receita, Custo, Despesa, Resultado e Dedução
- Identificação do tipo de lançamento, como débito ou crédito

Notebook principal: `02_transformacao_silver.ipynb`

### Gold

Responsável pela criação da camada analítica final. Nesta etapa, o projeto cria dimensões, calcula variações entre 2023 e 2024 e registra a tabela final no Unity Catalog para consumo no Power BI.

Notebook principal: `03_agregacao_gold.ipynb`

## Indicadores e Análises

A camada Gold permite analisar:

- Receita líquida
- Custo de mercadoria vendida
- Lucro bruto
- Despesas operacionais
- Resultado financeiro
- Resultado operacional
- Resultado líquido
- Variação absoluta entre 2023 e 2024
- Variação percentual ano contra ano

## Integração com Power BI

A tabela final é registrada no catálogo do Databricks:

```sql
CREATE TABLE IF NOT EXISTS curso_databricks.default.dre_gold
USING DELTA
LOCATION '/Volumes/curso_databricks/default/projeto_databricks/gold/dre_magluiza';
```

Com isso, o Power BI pode consumir a camada Gold como fonte analítica, evitando tratamento manual recorrente no relatório.

## Estrutura Recomendada do Repositório

```text
.
├── 01_ingestao_bronze.ipynb
├── 02_transformacao_silver.ipynb
├── 03_agregacao_gold.ipynb
├── coneccao_power_bi.ipynb
├── Nova_DRE_Magazine_Luiza_2023.xlsx
├── Nova_DRE_Magazine_Luiza_2024.xlsx
├── arquitetura.png
├── tabela versoes.png
├── Roteiro_Apresentacao_5min.md
├── README.md
└── .gitignore
```

Arquivos como tokens, vídeos, áudios, zips e exportações temporárias não devem ser versionados no GitHub.

## Como Executar

1. Crie um workspace no Azure Databricks.
2. Faça upload dos arquivos `Nova_DRE_Magazine_Luiza_2023.xlsx` e `Nova_DRE_Magazine_Luiza_2024.xlsx` para um Volume do Databricks.
3. Ajuste a constante `VOLUME_PATH` nos notebooks, caso seu caminho seja diferente.
4. Execute os notebooks na ordem:
   - `01_ingestao_bronze.ipynb`
   - `02_transformacao_silver.ipynb`
   - `03_agregacao_gold.ipynb`
5. Registre a tabela Gold no Unity Catalog.
6. Conecte o Power BI ao Databricks para criar ou atualizar o dashboard.

## Boas Práticas Aplicadas

- Separação das responsabilidades por camada: Bronze, Silver e Gold
- Uso de Delta Lake para armazenamento analítico
- Padronização e tipagem dos dados antes da camada final
- Registro da tabela analítica para consumo por ferramentas de BI
- Organização do fluxo para reduzir etapas manuais no Power BI
- Proteção de credenciais fora do controle de versão

## Segurança

Credenciais, tokens pessoais e chaves de acesso não devem ser publicados neste repositório.

Para um ambiente real, o ideal é utilizar:

- Databricks Secret Scope
- Azure Key Vault
- Variáveis de ambiente
- Controle de permissão por usuário, grupo e ambiente

## Observação

Este projeto foi desenvolvido para fins educacionais e de portfólio, usando dados financeiros estruturados para demonstrar conceitos de engenharia de dados, modelagem analítica e visualização em BI.
