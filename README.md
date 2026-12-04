# 📈 Inteligência de Mercado com Big Data e Mídias Sociais (Projeto Integrador V – B)

Solução de Big Data desenvolvida para o **Projeto Integrador V – B** do curso de Big Data e Inteligência Artificial da **PUC Goiás**. O projeto aplica técnicas de coleta, armazenamento distribuído e análise de dados públicos de mídias sociais para identificar tendências, comportamentos e oportunidades de mercado que apoiem a tomada de decisão em uma organização real.

## Objetivo
Transformar dados públicos extraídos de mídias sociais em indicadores estratégicos e recomendações fundamentadas, passando por todo o ciclo de dados: coleta, tratamento (ETL), armazenamento em HDFS, consultas analíticas em HiveQL e visualização interativa.

## Arquitetura e Etapas do Projeto
1. **Diagnóstico Organizacional:** Mapeamento da necessidade de negócio junto à organização parceira.
2. **Coleta e Tratamento de Dados (ETL):** Extração de dados públicos via Python/APIs, normalização de arquivos JSON aninhados, validação de valores nulos/vazios e remoção de duplicatas com Pandas.
3. **Armazenamento Distribuído:** Organização e carga dos dados tratados no **Apache Hadoop (HDFS)**.
4. **Análise de Dados:** Criação de consultas analíticas em **Apache Hive (HiveQL)** para identificação de padrões, tendências e KPIs.
5. **Visualização e Recomendações:** Construção de dashboard analítico com gráficos e indicadores para apoiar a gestão.

## Tecnologias Utilizadas
* **Python** (Pandas, Jupyter Notebook) — Coleta, normalização e tratamento de dados
* **Apache Hadoop (HDFS)** — Armazenamento distribuído
* **Apache Hive (HiveQL)** — Modelagem e consultas analíticas em SQL
* **Streamlit** — Dashboard interativo de indicadores
* **Docker** — Conteinerização do ambiente Big Data

## 📁 Estrutura do Projeto
```text
├── notebooks/
│   └── analise_exploratoria.ipynb   # Limpeza, normalização de JSON e análise exploratória
├── scripts/
│   └── queries_hive.hql             # Consultas analíticas em HiveQL
├── app/
│   └── dashboard.py                 # Dashboard analítico (Streamlit)
├── pyproject.toml                   # Dependências do projeto
└── README.md                        # Documentação do projeto