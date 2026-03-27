# 📊 Análise da Experiência do Estudante

## Visão Geral

Este projeto tem como objetivo analisar o engajamento, a satisfação e a evasão de estudantes utilizando técnicas de análise de dados.

A proposta simula um cenário real de negócio, onde instituições de ensino precisam gerar insights para melhorar a retenção de alunos.

---

## Problema de Negócio

Altas taxas de evasão impactam negativamente instituições educacionais.

Este projeto busca identificar padrões relacionados a:

* Engajamento (logins, atividades realizadas)
* Satisfação (CSAT, NPS)
* Comportamento de evasão

---

## Tecnologias Utilizadas

* Python (Pandas, SQLite)
* SQL
* Power BI
* Git e GitHub

---

## Conjunto de Dados

O projeto utiliza três tabelas principais:

* **students** → dados dos alunos (idade, curso, status)
* **interactions** → métricas de engajamento (logins, atividades)
* **satisfaction** → indicadores de satisfação (CSAT, NPS)

---

## Análises Realizadas

* Cálculo do total de alunos e taxa de evasão
* Relação entre engajamento e evasão
* Impacto da satisfação na retenção de alunos

---

## Principais Insights

* Alunos com baixo engajamento apresentam maior probabilidade de evasão
* Baixos índices de NPS estão relacionados a maiores taxas de evasão
* A realização de atividades é um forte indicador de retenção

---

## Como Executar o Projeto

```bash
# Clonar o repositório
git clone https://github.com/debora-berg/student-experience-analytics

# Instalar dependências
pip install -r requirements.txt

# Executar o script principal
python scripts/data_pipeline.py
```

---

## Próximos Passos

* Implementar modelo preditivo de evasão
* Publicar dashboard online
* Automatizar pipeline de dados

---

## Autora

Débora Berg
