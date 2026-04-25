# 👓 optical-data-analysis

> Análise de 4.086 transações de uma ótica de bairro em São Paulo para definir estratégia de e-commerce, segmentação de público e plano de marketing digital.

---

## 📊 Sobre o projeto

A **Ótica Sara Marangoni** é uma ótica de bairro consolidada com 15 meses de histórico de vendas (Jan/2025 – Mar/2026). Este projeto analisa os dados de transações para responder três perguntas estratégicas:

1. **Quem é o público-alvo?** (segmentação por gênero, faixa etária e comportamento de compra)
2. **Quais produtos têm maior potencial online?** (análise de marcas, ticket médio e margem)
3. **Como estruturar o e-commerce?** (catálogo, marketing digital, sazonalidade)

---

## 📈 Números-chave

| Indicador | Valor |
|---|---|
| Faturamento total (15 meses) | **R$ 1.976.310** |
| Clientes ativos | **1.686** |
| Transações analisadas | **4.086** |
| SKUs de armações | **1.465** |
| Ticket médio feminino | **R$ 606** |
| Ticket médio masculino | **R$ 484** |
| Margem média armações | **60–79%** |
| Transações em 10x | **13% do total** |

---

## 🔍 O que está neste repositório

```
optical-data-analysis/
├── optical_analysis.ipynb   ← Notebook principal com toda a análise
├── requirements.txt         ← Dependências Python
└── README.md
```

### O notebook cobre:
- **EDA completa** — distribuição de tickets, volume por período, outliers
- **Segmentação de público** — gênero, faixa etária, comportamento de parcelamento
- **Análise de marcas** — faturamento, ticket médio e potencial online por marca
- **Sazonalidade** — meses de pico para campanhas (Março, Agosto, Dezembro)
- **Estratégia de e-commerce** — catálogo recomendado, plano de marketing, ROI estimado

---

## 🚀 Como rodar

```bash
# 1. Clone o repositório
git clone https://github.com/sarahmfurlan-sudo/optical-data-analysis
cd optical-data-analysis

# 2. Instale as dependências
pip install -r requirements.txt

# 3. Abra o notebook
jupyter notebook optical_analysis.ipynb
```

> **Nota:** os dados utilizados são simulados com base nos KPIs reais do negócio para preservar a privacidade dos clientes. Para usar com dados reais, substitua a célula de geração de dados por `df = pd.read_excel('suas_vendas.xlsx')`.

---

## 💡 Principais insights

- **Público primário:** Mulheres 26–45 anos — ticket 25% maior que homens
- **Marcas âncora:** AMOR e COLCCI representam 40% do faturamento
- **Alta tolerância ao crédito:** 13% das vendas em 10x favorece e-commerce com parcelamento
- **Mercado em crescimento:** e-commerce óptico cresce 28% ao ano (ABIÓPTICA 2024)
- **Payback estimado:** 4–6 meses para implantação de loja online

---

## 🛠️ Stack

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.0-darkblue?logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12-teal)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)

---

## 👩‍💻 Autora

**Sarah Marangoni Furlan**  
Análise de Dados · Automação · Marketing Digital com IA  
[linkedin.com/in/sarah-mfurlan](https://linkedin.com/in/sarah-mfurlan) · [github.com/sarahmfurlan-sudo](https://github.com/sarahmfurlan-sudo)
