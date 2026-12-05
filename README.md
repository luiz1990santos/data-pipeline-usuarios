# Data Pipeline de Usuários

Projeto pessoal de Engenharia de Dados e Analytics Engineering, desenvolvido para praticar o fluxo de dados desde a ingestão de uma API até a disponibilização de modelos analíticos com SQL e dbt.

O projeto começou com Python, SQL Server e Airflow. Com a evolução dos estudos, passei a trabalhar também com transformação analítica, qualidade de dados, documentação e modelagem dimensional utilizando dbt Core.

Atualmente, o ambiente analítico utiliza **DuckDB**, um banco de dados local voltado para processamento analítico. A ideia é continuar evoluindo o projeto de forma prática, sem depender de serviços pagos e sem descartar a estrutura de ingestão que já foi desenvolvida.

## Arquitetura

O projeto possui dois fluxos complementares.

### Pipeline de ingestão — Python, Airflow e SQL Server

```mermaid
flowchart TD
    A[Random User API] --> B[Extração com Python]
    B --> C[Raw - JSON]
    C --> D[Transformação com Pandas]
    D --> E[Bronze - CSV]
    E --> F[SQL Server - STAGING_USERS]
    F --> G[SQL Server - SILVER_USERS]
    H[Airflow - Orquestração] -.-> B
    H -.-> D
    H -.-> F
    H -.-> I[PIPELINE_RUNS]
```

### Pipeline analítico — DuckDB e dbt

```mermaid
flowchart LR
    A[CSV Bronze consolidado] -->|Carga manual| B[DuckDB - usuarios_raw_v2]
    B --> C[dbt Source]
    C --> D[stg_usuarios]
    D --> E[int_usuarios_validos]
    E --> F[dim_usuarios]
```

Os dois fluxos compartilham os dados da Bronze, mas ainda não estão integrados automaticamente. O Airflow orquestra o pipeline original com SQL Server, enquanto a carga do CSV no DuckDB é realizada manualmente. As transformações analíticas são executadas pelo dbt.

## Tecnologias utilizadas

| Tecnologia | Utilização no projeto |
| --- | --- |
| Python e Pandas | Extração, normalização e validação inicial dos dados |
| Apache Airflow | Orquestração do pipeline original, controle de etapas e retries |
| Docker | Ambiente local de execução do Airflow |
| SQL Server | Persistência do pipeline original e controle de execuções |
| DuckDB | Armazenamento e processamento analítico local |
| dbt Core | Transformações SQL, testes, documentação e lineage |
| DuckDB UI | Exploração dos dados e validação das consultas SQL |
| BigQuery | Ambiente analítico utilizado anteriormente |
| Git e GitHub | Versionamento e acompanhamento da evolução do projeto |

## Pipeline de ingestão

A Random User API fornece dados fictícios de usuários. A resposta original é armazenada em JSON na camada Raw, permitindo preservar os dados recebidos antes de qualquer transformação.

Na etapa seguinte, os dados são normalizados com Pandas e gravados em CSV na camada Bronze. São realizadas validações iniciais, como identificação do usuário, formato de e-mail e data de nascimento. Os registros recebem uma classificação `OK` ou `NOK`, sem descartar os registros inválidos do arquivo de origem analítica.

O pipeline original também possui:

- Identificação de cada execução por meio do `run_id`.
- Controle de status, início, término, duração e mensagens de erro na tabela `PIPELINE_RUNS`.
- Logs, tratamento de exceções e rollback em falhas de carga no SQL Server.
- DAG do Airflow versionada, com etapas de extração, transformação, carga e finalização, além de retries na extração.

No SQL Server, a `STAGING_USERS` recebe os registros dos lotes processados. A `SILVER_USERS` recebe os registros classificados como `OK` que ainda não existem pelo identificador do usuário. A carga utiliza `ROW_NUMBER()` para selecionar uma ocorrência por ID dentro do lote e `MERGE` para evitar novas inserções de IDs já existentes na Silver.

Esse mecanismo protege a Silver contra reinserções do mesmo usuário, mas não significa que todas as etapas do pipeline sejam integralmente idempotentes. A Staging mantém o histórico das cargas.

## Por que migrar do BigQuery para o DuckDB?

A camada analítica foi inicialmente construída no BigQuery Sandbox. Durante a evolução do projeto, identifiquei que a expiração automática dos objetos em 60 dias poderia comprometer a continuidade dos estudos e a preservação dos dados utilizados nas validações.

Optei pelo DuckDB para manter um ambiente local, gratuito e persistente, sem necessidade de contratar infraestrutura cloud. A migração preservou a estrutura do dbt e as regras de transformação já desenvolvidas, exigindo principalmente ajustes nas referências da Source e nas funções de conversão de datas.

O DuckDB também permite consultar arquivos CSV diretamente com SQL, antes mesmo de criar uma tabela física. Isso facilita a exploração e a validação dos dados de origem. O suporte a Parquet poderá ser explorado em uma etapa futura.

## Camadas analíticas com dbt

Os dados brutos são armazenados no catálogo `portfolio`, schema `bronze`. Os modelos dbt são materializados como views no schema `portfolio_ae`.

| Objeto | Camada | Responsabilidade |
| --- | --- | --- |
| `usuarios_raw_v2` | Bronze / Source | Preservar os dados do CSV consolidado, com 20 colunas `VARCHAR` e inconsistências intencionais |
| `stg_usuarios` | Staging | Padronizar os nomes das colunas, converter datas de forma segura e manter registros com inconsistências |
| `int_usuarios_validos` | Intermediate | Selecionar os registros classificados como `OK` pela origem e construir o nome completo |
| `dim_usuarios` | Marts | Disponibilizar os atributos analíticos dos usuários; a regra de uma linha por usuário ainda está em desenvolvimento |

A função `source()` referencia a origem dos dados, enquanto `ref()` estabelece as dependências entre os modelos. Essa organização permite alterar a localização física dos dados sem reescrever todas as referências SQL e gera o lineage utilizado na documentação do dbt.

As conversões temporais utilizam `TRY_CAST`, com tratamento em UTC para manter a referência temporal utilizada anteriormente. O campo original de nascimento é preservado na Staging para investigação de inconsistências.

## Validações realizadas

**Referência da migração: 05/12/2026.** A massa consolidada contém múltiplas execuções da API e inconsistências simuladas para estudo de qualidade de dados.

| Indicador | Resultado |
| --- | ---: |
| Registros na Bronze | 50.302 |
| Colunas na Bronze | 20 |
| IDs distintos não nulos na Bronze | 44.832 |
| Registros sem ID na Bronze | 359 |
| Identificadores de execução distintos na Bronze | 162 |
| Registros na Staging | 50.302 |
| Registros classificados como NOK | 2.820 |
| Registros na Intermediate | 47.482 |
| Registros na dimensão | 47.482 |
| IDs distintos na dimensão | 42.575 |

Durante a migração, identifiquei uma diferença de um registro entre o BigQuery e o DuckDB. A consulta de investigação confirmou que o cabeçalho do CSV havia sido carregado como uma linha de dados no BigQuery. No DuckDB, o cabeçalho foi interpretado corretamente.

As contagens foram reconciliadas após desconsiderar essa linha. Também validei os tipos de dados e as contagens de valores não nulos nas conversões de nascimento, cadastro e processamento, com 50.302 registros convertidos em cada campo nas duas plataformas. Essas verificações não constituem uma comparação de todos os valores campo a campo.

## Qualidade dos dados e testes

Os testes do dbt ajudam a identificar problemas nos dados e verificar se os modelos atendem às regras esperadas. A execução dos cinco testes dos modelos principais apresentou o seguinte resultado:

| Modelo | Teste | Resultado |
| --- | --- | --- |
| `stg_usuarios` | `accepted_values` de VALIDACAO | PASS |
| `stg_usuarios` | `not_null` de ID_USUARIO | FAIL — 359 registros com ID nulo |
| `stg_usuarios` | `unique` de ID_USUARIO | FAIL — 598 IDs com mais de uma ocorrência |
| `dim_usuarios` | `not_null` de ID_USUARIO | PASS |
| `dim_usuarios` | `unique` de ID_USUARIO | FAIL — 594 IDs com mais de uma ocorrência |

As três falhas são conhecidas e foram mantidas para orientar as próximas melhorias. A Staging atualmente preserva múltiplas observações do usuário, incluindo registros inválidos, por isso seus testes de ID precisam ser revistos de acordo com a granularidade e a responsabilidade da camada.

Na dimensão, o objetivo é ter uma linha por usuário. Atualmente, os 47.482 registros representam 42.575 IDs distintos, resultando em 4.907 registros excedentes em relação ao grain pretendido. O teste `unique` detecta 594 IDs repetidos, e não o total de linhas excedentes.

A classificação `OK` ainda é herdada da origem e não garante que todos os dados atendam às futuras regras analíticas. A Intermediate está documentada, mas ainda não possui testes automatizados próprios.

A dimensão, portanto, está funcional para desenvolvimento e validação, mas ainda não está consolidada para consumo analítico definitivo.

## Estrutura principal do repositório

```text
data-pipeline-usuarios/
├── dags/
│   └── pipeline_usuarios_extract.py
├── src/
│   ├── extract.py
│   ├── transform.py
│   ├── load.py
│   ├── load_sql.py
│   ├── run_control.py
│   └── main.py
├── data/                          # Dados locais (não versionados)
│   ├── raw/
│   └── bronze/
├── sql/
│   ├── ddl/
│   ├── dml/
│   └── qrys/
├── dbt_usuarios/
│   ├── dbt_project.yml
│   └── models/
│       ├── staging/
│       │   ├── sources.yml
│       │   ├── schema.yml
│       │   └── stg_usuarios.sql
│       ├── intermediate/
│       │   ├── schema.yml
│       │   └── int_usuarios_validos.sql
│       └── marts/
│           ├── schema.yml
│           └── dim_usuarios.sql
├── requirements.txt
├── .gitignore
└── README.md
```

Estrutura resumida dos principais componentes, sem listar todos os arquivos auxiliares e modelos de exemplo.

## Como executar o ambiente analítico

O ambiente analítico é independente do SQL Server e do Airflow para a execução dos modelos dbt, desde que o CSV de origem esteja disponível.

Os comandos a seguir utilizam PowerShell no Windows. A configuração foi validada com Python 3.11.9, dbt Core 1.12.8 e adaptador dbt-duckdb 1.11.1.

### 1. Clonar o repositório e instalar as dependências

```powershell
git clone https://github.com/luiz1990santos/data-pipeline-usuarios.git
cd data-pipeline-usuarios
python -m venv .venv-duckdb
.\.venv-duckdb\Scripts\Activate.ps1
python -m pip install dbt-core==1.12.8 dbt-duckdb==1.11.1 duckdb
dbt --version
```

O `requirements.txt` original pertence ao pipeline Python com SQL Server. O ambiente dbt utiliza dependências separadas. A versão exata do motor DuckDB e o congelamento completo das dependências ainda precisam ser registrados para reprodução estrita do ambiente.

### 2. Configurar o perfil dbt

Crie uma pasta local para o arquivo do banco, fora de diretórios sincronizados e do repositório Git:

```powershell
New-Item -ItemType Directory -Force "$env:LOCALAPPDATA\duckdb-portfolio"
Write-Output "$env:LOCALAPPDATA\duckdb-portfolio\portfolio.duckdb"
```

Configure o arquivo `profiles.yml` na pasta `$HOME/.dbt/`. Substitua o caminho de exemplo pelo caminho obtido no comando anterior, utilizando barras `/`.

```yaml
dbt_usuarios:
  target: duckdb_dev
  outputs:
    duckdb_dev:
      type: duckdb
      path: 'C:/Users/SEU_USUARIO/AppData/Local/duckdb-portfolio/portfolio.duckdb'
      schema: portfolio_ae
      threads: 4
      settings:
        TimeZone: 'UTC'
```

O nome `portfolio.duckdb` deve ser mantido, pois a Source atual referencia o catálogo `portfolio`.

Acesse a pasta dbt e valide a conexão:

```powershell
cd dbt_usuarios
dbt debug
```

O resultado esperado é `All checks passed!`.

### 3. Preparar a Bronze no DuckDB

A massa consolidada utilizada nas validações não está incluída no Git. Para reproduzir os mesmos indicadores, é necessário possuir o arquivo `usuarios-consolidado-bigquery.csv` original, com as inconsistências simuladas. Uma nova extração da API não garante a mesma massa de dados.

Com o ambiente virtual ativo, abra o Python:

```powershell
python
```

```python
import os
from pathlib import Path
import duckdb

path = Path(os.environ['LOCALAPPDATA']) / 'duckdb-portfolio' / 'portfolio.duckdb'
con = duckdb.connect(str(path))
con.execute("CALL start_ui();")
```

A interface local estará disponível em `http://localhost:4213`.

Em um notebook SQL, execute os comandos abaixo, substituindo o caminho do CSV pelo caminho do seu arquivo:

```sql
CREATE SCHEMA IF NOT EXISTS portfolio.bronze;
CREATE SCHEMA IF NOT EXISTS portfolio.portfolio_ae;

CREATE TABLE portfolio.bronze.usuarios_raw_v2 AS
SELECT *
FROM read_csv(
    'C:/CAMINHO/usuarios-consolidado-bigquery.csv',
    header = true,
    all_varchar = true
);
```

A criação da tabela deve ser executada na primeira carga. Se ela já existir, valide seu conteúdo antes de decidir se precisa recarregá-la.

O parâmetro `all_varchar` evita inferir tipos antecipadamente, preservando os valores de origem para tratamento pelo dbt.

```sql
DESCRIBE portfolio.bronze.usuarios_raw_v2;

SELECT
    COUNT(*) AS total_registros,
    COUNT(DISTINCT id) AS ids_distintos,
    COUNT(*) - COUNT(id) AS ids_nulos,
    COUNT(DISTINCT run_id) AS execucoes_distintas
FROM portfolio.bronze.usuarios_raw_v2;
```

Ao utilizar a massa de referência, são esperados 50.302 registros, 44.832 IDs distintos, 359 IDs nulos e 162 identificadores de execução distintos.

Antes de executar o dbt, encerre a sessão Python com `con.close()` e `exit()` para liberar o arquivo do banco e evitar conflitos de acesso entre processos.

### 4. Validar a Source e executar os modelos

Dentro de `dbt_usuarios/`, execute:

```powershell
dbt ls --resource-type source
dbt show --inline "SELECT COUNT(*) AS total FROM {{ source('bronze', 'usuarios_raw_v2') }}"
```

Em seguida, execute os três modelos principais:

```powershell
dbt run --select stg_usuarios int_usuarios_validos dim_usuarios
```

A seleção explícita evita incluir os modelos de exemplo do dbt que ainda existem no projeto.

### 5. Executar os testes

```powershell
dbt test --select stg_usuarios int_usuarios_validos dim_usuarios
```

Com a massa de referência e os testes atuais, são esperados dois testes aprovados e três reprovados pelos motivos documentados anteriormente. O comando pode finalizar com código de saída diferente de zero enquanto essas pendências existirem.

### 6. Gerar a documentação e visualizar o lineage

```powershell
dbt docs generate
dbt docs serve --port 8081
```

A documentação pode ser acessada em `http://localhost:8081`. A porta 8081 foi escolhida para evitar conflito com o Airflow, configurado na porta 8080 no ambiente de desenvolvimento.

## Como executar o pipeline original

Para trabalhar com a etapa de ingestão e persistência no SQL Server, utilize um ambiente Python separado e instale as dependências originais:

```powershell
python -m pip install -r requirements.txt
```

Configure o arquivo `.env` local com os parâmetros de conexão ao SQL Server, instale o driver ODBC adequado e prepare as tabelas utilizando o DDL disponível em `sql/ddl/create_tables.sql`.

A partir da raiz do projeto, execute:

```powershell
python src/main.py
```

O pipeline também possui a DAG `pipeline_usuarios_extract`, configurada para execução manual no Airflow. Para executá-la, é necessário configurar o ambiente Airflow/Docker, disponibilizar os módulos de `src/` e garantir acesso ao SQL Server.

Os arquivos `.env`, perfis pessoais, bancos locais, ambientes virtuais e massas de dados não devem ser enviados ao GitHub. A configuração completa do ambiente Docker/Airflow e a distribuição de uma massa sintética reproduzível ainda são pontos de melhoria da documentação.

## Próximas evoluções

O foco atual é consolidar a camada de Analytics Engineering, mantendo a Engenharia de Dados como base complementar.

- Concluir o tratamento semântico das datas e construir indicadores temporais.
- Revisar a granularidade e os testes de qualidade da Staging.
- Adicionar testes na Intermediate.
- Consolidar a dimensão com uma regra determinística para selecionar a versão do usuário.
- Ampliar a documentação de modelos, colunas e regras de negócio.
- Trabalhar com modelos incrementais, snapshots e validação automatizada com CI.
- Automatizar a integração entre o pipeline de ingestão e o ambiente analítico.
- Explorar Parquet e comparar formatos de armazenamento em uma etapa futura.
- Disponibilizar os modelos para consumo analítico, incluindo uma possível integração com Power BI.

## Objetivo do projeto

Este repositório registra minha evolução prática em Engenharia de Dados e Analytics Engineering. Mais do que utilizar ferramentas diferentes, busco compreender como os dados são coletados, armazenados, transformados, testados e documentados até estarem prontos para consumo.

O desenvolvimento é incremental, com validação das entregas e versionamento das mudanças. As decisões de arquitetura e os problemas encontrados fazem parte do aprendizado e são documentados ao longo da evolução do projeto.

Trata-se de um projeto de portfólio e estudos, não de uma solução implantada em produção.
