# Monitoramento de Reclamações das Operadoras de Saúde (ANS)  
### ETL completo com Apache Hop + Data Lake Architecture + Dashboard em Power BI

Este projeto implementa um **pipeline real de ETL** utilizando **Apache Hop** para ingestão, limpeza, modelagem e disponibilização de dados públicos da **ANS – Agência Nacional de Saúde Suplementar**.  
O objetivo é criar um **monitor de desempenho das operadoras**, com foco em reclamações e indicadores associados, oferecendo uma visão clara e útil ao consumidor e ao mercado.

---

# Objetivo do Projeto

Os dados da ANS são públicos, porém **dispersos em múltiplos arquivos e formatos**, o que dificulta análises.  
Este projeto centraliza e transforma essas informações, oferecendo:

-  Transparência sobre reclamações de operadoras  
-  Evolução temporal do índice IGR  
-  Ranking de operadoras por desempenho  
-  Relação entre características do plano e volume de demandas  
-  Dashboard para consulta fácil

O projeto serve como **portfólio para analistas de dados**, demonstrando habilidades de:

✔ ETL profissional (Apache Hop)  
✔ Arquitetura de dados (bronze → silver → gold)  
✔ Modelagem dimensional  
✔ Tratamento de grandes volumes  
✔ Integração de dados públicos  
✔ Construção de dashboards executivos  

---

#  Fontes de Dados Públicas Utilizadas

Todos os dados vêm do diretório oficial da ANS:

https://dadosabertos.ans.gov.br/FTP/PDA/

###  Índice Geral de Reclamações (IGR)
`/FTP/PDA/IGR/igr.csv`

### Demandas dos Consumidores – NIP  
`/FTP/PDA/demandas_dos_consumidores_nip/`

### Operadoras Ativas  
`/FTP/PDA/operadoras_de_plano_de_saude_ativas/Relatorio_cadop.csv`

### Características dos Produtos  
`/FTP/PDA/caracteristicas_produtos/`

---

#  Arquitetura do Projeto

![arquitetura](docs/arquitetura.png)

O projeto segue o padrão **Data Lakehouse**:

### **1. Raw (Bronze)**  
Dados brutos conforme baixados da ANS.

### **2. Processed (Silver)**  
Dados tratados, normalizados, padronizados.

### **3. Gold**  
Tabelas fact/dim prontas para análise:

- DIM_OPERADORA  
- DIM_PRODUTO  
- FATO_IGR  
- FATO_NIP  
- FATO_OPERADORA_RESUMO  

---

# 🔧 Pipelines do Apache Hop

Todos os pipelines ficam em `/etl/hop`.

### **Workflow: ingest_ftp.hwf**
- Faz download automático dos arquivos do FTP da ANS
- Armazena em `/data/raw/`
- Registra logs de execução

### **Transformação: clean_igr.hpl**
- Normaliza colunas do IGR  
- Ajusta encoding  
- Padroniza datas  
- Remove inconsistências  

### **Transformação: clean_nip.hpl**
- Divide arquivos muito grandes em partições  
- Limpa registros  
- Padroniza CNPJ e código da operadora  

### **Transformação: clean_operadoras.hpl**
- Normaliza base CADOP  
- Cria coluna "tipo de operadora"  
- Cria chave surrogate  

### **Modelagem: model_gold.hpl**
- Cria dimensões  
- Agrega fatos  
- Gera tabelas finais em `/data/gold/`  

---

#  Modelo Dimensional

![modelo_dimensional](docs/modelo_dimensional.png)

Fatos principais:

- FATO_IGR  
- FATO_NIP  
- FATO_RECLAMACOES_OPERADORA  

Dimensões:

- DIM_OPERADORA  
- DIM_DATA  
- DIM_PRODUTO  

---

# Banco de Dados

Scripts SQL em `/db/`:

- `schema.sql` → criação das tabelas  
- `load_gold.sql` → carga final  

Banco recomendado: **PostgreSQL ou DuckDB**.

---

# Dashboard

Arquivo: `/dashboard/ans_operadoras.pbix`

Inclui:

- Ranking de operadoras por IGR  
- Evolução do índice ao longo dos meses  
- Relação entre tipo de produto e reclamações  
- Gráfico de dispersão entre IGR e volume de NIPs  
- Análises por estado e região  

Screenshots em `/dashboard/imagens/`.

---

# Como executar o projeto

### **1. Clonar o repositório**
```bash
git clone https://github.com/seuusuario/ans-operadoras-reclamacoes-etl.git
