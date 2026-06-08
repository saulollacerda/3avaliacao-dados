# 📊 Análise Salarial — Profissionais de Dados no Brasil (2024)

**Trabalho Final — Análise Avançada de Dados**  
**Centro Universitário Santo Agostinho — UNIFSA**  
**Aluno:** Saulo Pietro  
**Professora:** MA. Heloisa Guimarães  

---

## 🔍 Pergunta Central

> **Quais fatores mais influenciam o salário de um profissional de dados no Brasil em 2024?**

---

## 🧾 Resposta Resumida

Com base nos dados do State of Data Brazil 2024–2025 (5.217 respondentes), os principais fatores associados ao salário de profissionais de dados no Brasil são:

1. **Nível de senioridade** — é o maior preditor individual. Profissionais sêniores ganham, em mediana, mais do que o dobro de colegas júniores na mesma função.
2. **Cargo / função** — Engenheiros de Dados e Cientistas de Dados tendem a salários mais altos que Analistas no mesmo nível hierárquico.
3. **Região geográfica** — O Sudeste, especialmente São Paulo, apresenta medianas salariais consistentemente superiores.
4. **Gênero** — Diferença salarial observada entre homens e mulheres, com necessidade de controle por outros fatores para conclusões robustas.

---

## 📁 Estrutura do Repositório

```
saulo-state-of-data/
├── README.md
├── notebook/
│   └── saulo-analise.ipynb       ← Limpeza + análise estatística + gráficos
├── relatorio/
│   └── saulo-relatorio.pdf       ← Relatório narrativo (4–6 páginas)
└── dados/
    └── README.md                 ← Instruções para baixar a base
```

---

## 🗂️ Como Reproduzir a Análise

### 1. Baixar a base de dados
Acesse o Kaggle e faça o download do dataset:
- 🔗 [State of Data Brazil 2024–2025 no Kaggle](https://www.kaggle.com/datasets/datahackers/state-of-data-brazil-20242025)
- Faça login (conta gratuita) → clique em **Download**
- Extraia o CSV e coloque em `dados/`

### 2. Configurar o ambiente Python
```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

### 3. Executar o notebook
```bash
jupyter notebook notebook/saulo-analise.ipynb
```

> **Atenção:** Na célula da Etapa 1, ajuste a variável `CAMINHO_CSV` para o caminho correto do arquivo baixado.

### 4. Ajuste do mapeamento de colunas
O dataset usa prefixos crípticos (P1_a, P2_f…). Na Etapa 1 do notebook há uma célula que lista todas as colunas — use-a junto com o dicionário oficial do Kaggle para validar o mapeamento adotado.

---

## 🧹 Principais Decisões de Limpeza

| Problema | Decisão |
|----------|---------|
| Faixas salariais em texto | Convertidas para ponto médio numérico (ex: R$4.001–R$6.000 → R$5.000). Limitação documentada no notebook. |
| Colunas com nomes crípticos | Renomeadas via dicionário oficial. Ao menos 10 colunas-chave identificadas e renomeadas. |
| Missings em gênero e raça/cor | **Não imputados.** A ausência é intencional (respondente optou por não informar). Análises explicitam o n de cada grupo. |
| Inconsistência de cargos | Padronizados em 7 categorias via função `padronizar_cargo()` com critérios explícitos. |

---

## 📊 Dashboard Interativo

🔗 **[https://datastudio.google.com/reporting/63342a13-cd16-4cc9-923f-06083e19796e](#)**  

O dashboard contém:
- Distribuição salarial geral
- Salário mediano por senioridade
- Comparativo por cargo
- Comparativo por região
- Filtro interativo por senioridade

---

## 🛠️ Ferramentas Utilizadas

- **Python 3.10+** — pandas, numpy, matplotlib, seaborn, scipy
- **Jupyter Notebook** — análise interativa
- **Google Looker Studio** — dashboard interativo
- **Base:** State of Data Brazil 2024–2025 (Data Hackers + Bain & Company)

---

## ⚖️ Considerações Éticas

Os dados sobre desigualdade salarial por gênero e raça/cor têm implicações sociais reais. A análise não imputa esses campos e discute os vieses da pesquisa no relatório narrativo. Correlação não implica causalidade.

---

*Junho de 2026 — Teresina, PI*
