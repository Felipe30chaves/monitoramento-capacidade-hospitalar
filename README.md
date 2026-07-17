# 🏥 Monitoramento da Capacidade Hospitalar e Fluxo de Pacientes

Pipeline de engenharia de dados em tempo real na Azure para monitorar a ocupação de leitos e o fluxo de pacientes entre departamentos hospitalares.

`Azure` `Event Hubs` `Kafka` `Databricks` `PySpark` `Delta Lake` `Synapse Analytics` `Power BI` `Key Vault` `Azure AD`

---

## 📌 Visão Geral

Este projeto implementa uma arquitetura ponta a ponta para ingestão, processamento e análise de dados hospitalares em tempo real, aplicando conceitos de Arquitetura Medalhão (Bronze, Silver, Gold) e boas práticas de governança e segurança na nuvem.

O objetivo é simular um cenário real de hospital, onde dados de atendimento, ocupação de leitos e fluxo de pacientes chegam continuamente e precisam ser transformados em informação confiável para tomada de decisão pelos gestores.

## 🎯 Objetivos

- Ingerir dados de pacientes em tempo real via **Event Hubs** (protocolo Kafka)
- Processar e refinar os dados em **Databricks** seguindo o padrão Bronze → Silver → Business Ready
- Orquestrar as etapas do pipeline de forma automatizada
- Disponibilizar os dados tratados em **Synapse SQL Pool** para consultas analíticas
- Gerenciar segredos e identidades com **Key Vault** e **Azure AD**
- Construir um dashboard interativo em **Power BI** com os principais KPIs hospitalares

## 🏗️ Arquitetura

![Arquitetura do Pipeline](arquitetura.png)

O fluxo de dados segue as seguintes etapas:

1. **Data Source** → dados brutos de atendimento hospitalar
2. **Data Streaming (Event Hubs / Kafka)** → ingestão em tempo real
3. **Data Lake (Databricks)**
   - **Raw Data**: dados brutos, sem transformação
   - **Cleaned Data**: dados validados, com tratamento de nulos e tipos
   - **Business Ready**: dados agregados e prontos para consumo analítico
4. **Orquestração** → controle de dependências e execução das etapas de processamento
5. **Data Warehouse (Synapse SQL Pool)** → armazenamento estruturado para consultas analíticas
6. **Power BI** → dashboard de indicadores de capacidade e fluxo hospitalar

A segurança do ambiente é garantida por **Azure Key Vault** (gerenciamento de segredos e credenciais) e **Azure AD** (controle de identidade e acesso).

## 📂 Estrutura do Projeto

```
monitoramento-capacidade-hospitalar/
│
├── databricks-notebooks/
│   ├── 01_raw_data.py
│   ├── 02_cleaned_data.py
│   └── 03_business_ready.py
├── streaming/
│   └── event_hub_producer.py
├── sql-warehouse/
│   └── ddl_synapse.sql
├── powerbi/
│   └── dashboard_capacidade_hospitalar.pbix
├── docs/
│   └── arquitetura.png
└── README.md
```

## ⚙️ Como Funciona

### 1. Ingestão de Dados
Um script simulador gera eventos de atendimento (departamento, tempo de espera, status de internação/alta) e os envia continuamente para o Event Hub via protocolo Kafka.

### 2. Processamento no Data Lake (Databricks)
- **Raw Data**: gravação direta dos eventos recebidos, sem alteração
- **Cleaned Data**: validação de schema, tratamento de nulos e padronização de tipos
- **Business Ready**: agregações e cálculo de métricas (tempo de permanência, taxa de ocupação, etc.)

### 3. Orquestração
As três etapas do Data Lake são encadeadas com dependências explícitas, garantindo que cada camada só seja processada após a conclusão da anterior.

### 4. Data Warehouse (Synapse)
Os dados da camada Business Ready são carregados no SQL Pool, estruturados em modelo dimensional (fato + dimensões) para consultas eficientes.

### 5. Segurança
Credenciais de conexão e chaves de acesso ficam armazenadas no Key Vault, e o controle de identidade dos serviços é feito via Azure AD.

### 6. Visualização
O Power BI se conecta diretamente ao Synapse SQL Pool, exibindo indicadores como:
- Taxa de ocupação de leitos por departamento
- Tempo médio de espera e de permanência
- Fluxo de admissões e altas
- Filtros interativos por departamento e período

## ✅ Principais Resultados

- Pipeline completo, do dado bruto ao dashboard, executando em tempo real
- Arquitetura escalável e replicável para outros cenários hospitalares
- Governança de segurança aplicada com Key Vault e Azure AD
- Projeto de portfólio demonstrando competências em engenharia e analytics de dados na nuvem

## 🛠️ Tecnologias Utilizadas

| Categoria | Ferramenta |
|---|---|
| Streaming | Azure Event Hubs (Kafka) |
| Processamento | Azure Databricks (PySpark, Delta Lake) |
| Orquestração | Databricks Workflows |
| Data Warehouse | Azure Synapse SQL Pool |
| Segurança | Azure Key Vault, Azure AD |
| Visualização | Power BI |
| Linguagem | Python / SQL |

## 👤 Autor

**Felipe Chaves**
Senior Data Engineer | Databricks · BigQuery · Power BI

[LinkedIn](#) · [GitHub](#)

## 📜 Licença

Este projeto está licenciado sob a licença MIT. Sinta-se à vontade para usar e adaptar para fins de estudo.
