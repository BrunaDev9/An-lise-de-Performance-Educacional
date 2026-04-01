# 📑 Análise de Performance Educacional - SAEB 2023 (Python & Pandas)

Este projeto apresenta uma análise exploratória dos microdados do **SAEB 2023** (Sistema de Avaliação da Educação Básica), com foco no desempenho em Matemática e Língua Portuguesa dos alunos do Ensino Médio em todo o Brasil.

O objetivo foi identificar padrões regionais, disparidades entre redes de ensino (Pública vs. Privada) e validar correlações entre diferentes áreas do conhecimento usando técnicas avançadas de Ciência de Dados.

## 🚀 Destaques Técnicos
* **Processamento de Dados:** Manipulação de dataset real com mais de 150.000 registros brutos.
* **Data Wrangling:** Limpeza de dados complexos, tratamento de tipos (Casting), conversão de padrões decimais e higienização de nulos.
* **Geospatial Analysis:** Plotagem de mapas de calor (Choropleth Maps) usando `Geopandas` para visualização de performance por estado.
* **Estatística Descritiva:** Uso de Correlação de Pearson e análise de densidade via Hexbin Plots para evitar *overplotting*.
* **Auditoria de Dados:** Implementação de rotinas de validação para identificação e confirmação de outliers de excelência na rede pública.

## 🛠️ Tecnologias Utilizadas
* **Linguagem:** Python 3
* **Bibliotecas:** Pandas, NumPy, Matplotlib, Seaborn, Geopandas.
* **Ambiente:** Google Colab.

## 🔍 Principais Insights
1. **Disparidade de Rede:** A rede privada mantém uma média superior, porém, a análise identificou casos isolados de altíssima performance na rede pública que superam a média nacional.
2. **Efeito Alicerce:** Existe uma correlação positiva forte entre o desempenho em Língua Portuguesa e Matemática, reforçando a importância da interpretação de texto no raciocínio lógico.
3. **Destaque Regional:** O estado do **Amazonas (AM)** apresentou destaques significativos de proficiência em Matemática na rede pública dentro da amostra analisada.

---
**Desenvolvido por Bruna Veras** *Estudante de Ciência da Computação | Aspirante à Analista de Dados*
