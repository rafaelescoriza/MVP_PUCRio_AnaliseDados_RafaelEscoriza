# Análise de Dados — Global Food Delivery Restaurant Market 2026

**Projeto:** MVP — Análise de Dados e Boas Práticas  
**Autor:** Rafael de Miras Escoriza  
**Instituição:** PUC-Rio — Pós-graduação em Ciência de Dados

## 1. Sobre o projeto

Este projeto tem como objetivo realizar uma análise exploratória e um pré-processamento de dados relacionados ao mercado de delivery de alimentos, buscando identificar padrões de comportamento dos consumidores, características dos pedidos e fatores relacionados ao tempo de atendimento e entrega.

O estudo parte de um cenário de abertura de um restaurante que pretende trabalhar com diferentes canais de venda e entrega, utilizando estratégias de descontos para atrair novos clientes sem comprometer a rentabilidade e a eficiência operacional.

A análise busca gerar informações que possam apoiar decisões comerciais e operacionais, especialmente na definição de estratégias de descontos e na identificação de fatores associados ao tempo total dos pedidos.

## 2. Objetivos e hipóteses

O trabalho está estruturado em torno de duas questões principais:

**H1 — Estratégia de descontos**

Identificar quais características dos pedidos e dos clientes apresentam relações com os descontos aplicados, buscando compreender quais critérios podem apoiar a definição de estratégias comerciais.

**H2 — Tempo de atendimento e entrega**

Investigar como as características dos pedidos, especialmente as categorias de alimentos e os tempos de preparo, se relacionam com o tempo total de atendimento e entrega.

## 3. Base de dados

Foi utilizado o dataset **Global Food Delivery Restaurant Market 2026**, obtido por meio do Kaggle.

- **Fonte:** Kaggle
- **Versão utilizada:** Version 2
- **Data de obtenção:** 16/11/2026
- **Registros:** 8.000
- **Variáveis:** 26
- **Formato:** CSV

Links para acesso:

- [Dataset original — Kaggle](https://www.kaggle.com/datasets/luthfimuthathohirin/global-food-delivery-restaurant-market-2026)
- [Arquivo CSV utilizado no projeto](https://github.com/rafaelescoriza/MVP_PUCRio_AnaliseDados_RafaelEscoriza/blob/main/global_food_delivery_enriched_market_2026.csv)

## 4. Tecnologias e bibliotecas

O projeto foi desenvolvido em Python, utilizando Google Colab como ambiente de execução.

Principais bibliotecas:

- **Pandas:** manipulação e análise de dados.
- **NumPy:** operações numéricas.
- **Matplotlib:** construção de gráficos.
- **Seaborn:** visualização e análise de relações entre variáveis.
- **Scikit-learn:** técnicas de pré-processamento, incluindo normalização e codificação de variáveis categóricas.
- **Missingno:** apoio à inspeção de valores ausentes.

## 5. Etapas desenvolvidas

O notebook está organizado nas seguintes etapas:

1. **Definição do problema:** contextualização do cenário de negócio, objetivos e hipóteses.
2. **Conhecimento dos dados:** identificação da origem, estrutura e significado das variáveis.
3. **Carregamento e preparação inicial:** importação do dataset, organização das colunas e inspeção da estrutura.
4. **Análise exploratória (EDA):** avaliação das dimensões, tipos de dados, valores ausentes, duplicidades, estatísticas descritivas, distribuições e possíveis valores extremos.
5. **Análise de relações:** investigação das relações entre descontos, características dos clientes, canais de venda, categorias de alimentos e tempos de atendimento.
6. **Pré-processamento:** avaliação de transformações numéricas e categóricas, incluindo Min-Max Scaling e One Hot Encoding.
7. **Conclusões:** interpretação dos resultados em relação às hipóteses e identificação de oportunidades para estudos futuros.

## 6. Principais ferramentas de análise

Foram utilizadas diferentes técnicas de análise exploratória, incluindo:

- Estatísticas descritivas.
- Histogramas e distribuições de frequência.
- Boxplots para identificação de valores extremos.
- Gráficos comparativos entre variáveis numéricas e categóricas.
- Análise de relações entre características dos clientes, descontos e tempos de entrega.

## 7. Resultados esperados e direcionamento

O estudo busca identificar padrões que auxiliem na compreensão de:

- Comportamento dos descontos aplicados aos pedidos.
- Relação entre características dos clientes e estratégias promocionais.
- Comportamento dos canais de venda em diferentes condições operacionais.
- Relação entre tempo de preparo e tempo total dos pedidos.
- Possíveis diferenças de desempenho entre categorias de alimentos.

As análises são exploratórias e não estabelecem relações de causalidade.

## 8. Execução do projeto

O projeto pode ser acessado e executado diretamente pelo Google Colab:

[**Abrir notebook no Google Colab**](https://colab.research.google.com/drive/1_Kr3Qm8ipCkV7fkQ3mzc-cG-qDhMaeJC)

Para reproduzir a análise:

1. Acesse o notebook pelo link acima.
2. Abra o ambiente do Google Colab.
3. Execute as células na sequência apresentada.
4. O dataset é carregado diretamente de um arquivo CSV hospedado no GitHub, não sendo necessário realizar upload manual.

## 9. Próximos passos

Como evolução deste estudo, são considerados:

- Aprofundamento das análises estatísticas.
- Avaliação mais detalhada das relações entre descontos, rentabilidade e comportamento dos clientes.
- Preparação de dados para experimentos futuros de Machine Learning.
- Desenvolvimento de modelos de regressão para apoiar a estimativa de descontos.
- Investigação de fatores associados à eficiência operacional e ao tempo de entrega.

**Observação:** este MVP tem como escopo a análise exploratória e o pré-processamento dos dados. Não contempla treinamento ou comparação de modelos de Machine Learning.

## 10. Referências

- [Kaggle — Global Food Delivery Restaurant Market 2026](https://www.kaggle.com/datasets/luthfimuthathohirin/global-food-delivery-restaurant-market-2026)
- [Documentação Pandas](https://pandas.pydata.org/docs/)
- [Documentação NumPy](https://numpy.org/doc/)
- [Documentação Matplotlib](https://matplotlib.org/stable/index.html)
- [Documentação Seaborn](https://seaborn.pydata.org/)
- [Documentação Scikit-learn](https://scikit-learn.org/stable/)
