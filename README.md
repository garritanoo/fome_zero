# Projeto: Fome Zero — Inteligência de Mercado & Expansão de Marketplace

[![Acessar Dashboard](https://img.shields.io/badge/DASHBOARD_ONLINE-STREAMLIT-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://garritanoo-fome-zero.streamlit.app/)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-181717?style=for-the-badge&logo=streamlit&logoColor=FF4B4B)

**Fonte dos dados:** [Zomato Restaurants Dataset (Kaggle)](https://www.kaggle.com/datasets/akashram/zomato-restaurants-autoupdated-dataset?resource=download&select=zomato.csv)

---

## 1. Problema de Negócio

A **Fome Zero** é uma empresa de tecnologia que opera um **Marketplace global de restaurantes**, conectando estabelecimentos cadastrados (com informações de localização, tipo de culinária, reservas, entregas e avaliações) a consumidores.

A liderança (CEO Kleiton Guerra) precisava identificar os principais pontos estratégicos da operação para orientar decisões de expansão geográfica e curadoria de parceiros. O objetivo deste projeto foi desenvolver um painel analítico consolidando os indicadores de presença global, precificação média, qualidade (avaliações) e diversidade gastronômica da base.

---

## 2. Premissas e Escopo da Análise

- **Padronização monetária:** Todos os valores de pratos para duas pessoas foram convertidos para **Dólar Americano (USD)** para permitir comparação justa entre diferentes países.
- **Modelo de negócio:** Marketplace (intermediação entre restaurantes e clientes).
- **Tratamento de dados (ETL):** Remoção de duplicidades, tratamento de valores ausentes, decodificação dos códigos de países e categorização das faixas de preço e avaliação.
- **Dimensões de análise:** O painel foi estruturado em quatro visões gerenciais: **Visão Geral**, **Países**, **Cidades** e **Culinárias**.

---

## 3. Estratégia da Solução e Métricas (KPIs)

O dashboard interativo foi construído para responder às perguntas estratégicas de cada nível de granularidade do negócio:

### 🌐 Visão Geral (Macroindicadores da Plataforma)
1. Total de restaurantes únicos registrados.
2. Total de países e cidades únicos atendidos.
3. Volume total de avaliações registradas na plataforma.
4. Quantidade total de tipos de culinária catalogados.

### 🗺️ Visão Países (Expansão Geográfica e Ticket Médio)
1. Quantidade de restaurantes e cidades registrados por país.
2. Média de avaliações feitas por país.
3. Preço médio de um prato para duas pessoas (em USD) por país.

### 🏙️ Visão Cidades (Concentração e Qualidade Local)
1. Top 10 cidades com maior volume de restaurantes cadastrados.
2. Top 7 cidades com maior concentração de restaurantes bem avaliados (nota média acima de 4,0).
3. Top 7 cidades com maior concentração de restaurantes mal avaliados (nota média abaixo de 2,5).
4. Top 10 cidades com maior diversidade de tipos culinários distintos.

### 🍽️ Visão Culinárias (Curadoria e Performance por Categoria)
1. Melhores restaurantes nos principais segmentos culinários (*Americana, Japonesa, Coreana, Latino-Americana e Outros*).
2. Top 10 melhores restaurantes da plataforma.
3. Top 10 categorias culinárias mais bem avaliadas.
4. Top 10 categorias culinárias com piores avaliações.

---

## 4. Principais Insights de Negócio

1. **Disparidade acentuada de ticket médio:** O preço médio de um prato para duas pessoas em **Singapura** é quase **20 vezes superior** ao praticado na **Índia**, evidenciando perfis de consumo e posicionamento de mercado completamente distintos.
2. **Alta concentração geográfica em Singapura:** Todos os **80 restaurantes** cadastrados em Singapura concentram-se em uma única cidade, combinando alta densidade operacional, notas elevadas e ampla variedade culinária.
3. **Volume vs. Qualidade na Índia:** Apesar de concentrar o maior volume de avaliações da base, a **Índia** lidera o ranking de estabelecimentos com notas baixas, sinalizando oportunidade para ações de curadoria e melhoria de experiência dos parceiros locais.

---

## 5. Produto Final

Solução de BI publicada em nuvem, interativa e acessível via navegador:

👉 **[Acessar Dashboard Interativo — Fome Zero](https://garritanoo-fome-zero.streamlit.app/)**

---

## 6. Conclusão e Próximos Passos

O painel consolidou os indicadores globais, regionais e por categoria em uma única ferramenta de consulta executiva, destacando mercados de alta eficiência e qualidade (como Singapura) e regiões com maior necessidade de controle de qualidade (como a Índia).

**Evoluções futuras:**
- Criação de um índice composto (*Score de Atratividade*) cruzando volume de avaliações, nota média e ticket médio para priorização de expansão comercial.
- Implementação de modelo de recomendação ou clusterização de restaurantes (Machine Learning) por perfil de preço e localização.
