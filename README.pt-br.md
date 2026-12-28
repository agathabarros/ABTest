[🇺🇸 English](README.md) | 🇧🇷 Português

# A/B Testing: E-commerce Landing Page Analysis

## Visão Geral do Projeto
Uma empresa de comércio eletrônico desenvolveu uma nova página de destino (*landing page*) com o objetivo de aumentar a taxa de conversão de usuários. Antes de um lançamento completo, foi realizado um teste A/B para determinar se a nova página (Grupo de Tratamento) apresenta um desempenho significativamente melhor do que a página antiga (Grupo de Controle).

**Veredito Final:** A análise mostra que a nova página **não** superou a antiga. Portanto, a recomendação é **manter a página original**.

---

## Tecnologias e Ferramentas
* **Linguagem:** Python 3
* **Bibliotecas:** Pandas, NumPy, Statsmodels, Matplotlib, Seaborn.
* **Técnica:** Teste de Hipótese (Teste Z para Proporções), Tratamento de Dados (*Data Wrangling*).

---

## Fluxograma da Análise

### 1. Limpeza de Dados (Data Wrangling)
O conjunto de dados original continha aproximadamente 294.000 registros. Uma limpeza rigorosa foi necessária para garantir a validade estatística:
* **Remoção de Inconsistências:** Foram identificados e removidos **3.893 registros** onde o `group` (controle/tratamento) não correspondia ao esperado `landing_page` (antiga/nova).
* **Remoção de Duplicatas:** IDs de usuários duplicados foram verificados e removidos para garantir amostragem independente.

### 2. Análise Exploratória de Dados (EDA)
Após a limpeza, as taxas de conversão observadas foram:
* **Grupo de Controle (A):** 12,04%
* **Grupo de Tratamento (B):** 11,88%

A observação inicial sugeriu que a nova página estava, na verdade, com um desempenho ligeramente inferior ao da original.

### 3. Teste Estatístico
Para confirmar se essa diferença era estatisticamente significativa ou apenas ruído aleatório, foi realizado um **Teste Z Unilateral** com um nível de confiança de 95% ($\alpha = 0.05$).

* **Hipótese Nula ($H_0$):** $p_{new} \leq p_{old}$ (A nova página não é melhor).
* **Hipótese Alternativa ($H_1$):** $p_{new} > p_{old}$ (A nova página leva a conversões mais altas).

---

## Resultados

| Métrica | Valor |
| :--- | :--- |
| **Escore Z (Z-Score)** | -1.3109 |
| **Valor P (P-Value)** | 0.9051 |

### Interpretação
O **Valor P (0.9051)** calculado é significativamente maior do que o nível de alfa (0.05).
Isso significa que **falhamos em rejeitar a Hipótese Nula**. Não há evidências estatísticas de que a nova página aumente as conversões. De fato, o escore Z negativo indica que a nova página teve um desempenho pior do que o controle.

---

## Recomendação de Negócio
Com base na análise orientada a dados, o direcionamento para a equipe de produto é:

1.  **NÃO implementar a nova página.** Os dados não sustentam a hipótese de que o novo design gera mais vendas.
2.  **Manter a Página Antiga:** A versão original está apresentando um desempenho melhor no momento.
3.  **Investigar Problemas de UX:** A equipe de design deve revisar a nova página para entender por que ela falhou em engajar os usuários.

---
*Autora: Agatha Barros*
*🇧🇷 [Leia em Português](README_PT.md)*