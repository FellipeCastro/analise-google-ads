# Análise de Performance: Google Ads 📊

Este projeto consiste em uma análise detalhada de dados de campanhas do Google Ads, focada em métricas de vendas e engajamento. O objetivo principal é limpar, processar e extrair insights valiosos sobre a performance de diferentes tipos de campanhas (Pesquisa, Display e Remarketing).

## 🚀 Tecnologias Utilizadas

O projeto foi desenvolvido em Python, utilizando as seguintes bibliotecas:

* **Pandas**: Para manipulação, limpeza e análise estruturada dos dados.
* **Matplotlib**: Para a criação de visualizações e gráficos estatísticos.
* **Jupyter Notebook/Google Colab**: Ambiente de desenvolvimento para análise interativa.

## 📋 Funcionalidades e Etapas do Projeto

O notebook está estruturado em etapas claras de Ciência de Dados:

1.  **Carregamento de Dados**: Importação de datasets contendo métricas como cliques, impressões, custos, leads e conversões.
2.  **Limpeza e Tratamento (Data Cleaning)**:
    * Remoção de registros duplicados para garantir a integridade da análise.
    * Tratamento de valores nulos em colunas críticas (Cliques, Custo, Conversões).
    * Conversão de tipos de dados, como a transformação de datas para o formato `datetime`.
    * Padronização de colunas numéricas.
3.  **Análise Exploratória**: Verificação da estrutura do dataset e das principais estatísticas de performance por campanha e localização.

## 📈 Métricas Analisadas

O projeto analisa indicadores-chave de desempenho (KPIs), incluindo:
* **CTR (Click-Through Rate)**: Baseado em Cliques e Impressões.
* **Taxa de Conversão**: Eficiência de cada campanha em gerar vendas reais.
* **ROI/ROAS**: Análise do valor de venda (`Sale_Amount`) em relação ao custo da campanha (`Cost`).
* **Segmentação**: Desempenho por dispositivo (Mobile vs Desktop) e localização (São Paulo, Rio de Janeiro, Belo Horizonte).

## 📁 Estrutura do Dataset

As principais colunas processadas no projeto são:
- `Campaign_Name`: Nome da campanha.
- `Clicks` / `Impressions`: Dados de engajamento.
- `Cost`: Investimento financeiro.
- `Conversions`: Quantidade de vendas/objetivos atingidos.
- `Sale_Amount`: Valor total gerado em vendas.
- `Location` / `Device`: Dados demográficos e técnicos.

---
Desenvolvido por Fellipe Castro - Focado em Data Analytics e Business Intelligence.

