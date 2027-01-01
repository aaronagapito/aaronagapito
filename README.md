<h1 align="center">Aaron Araújo Agapito Guedes</h1>

<p align="center">
  Estudante de Sistemas de Informação na UFVJM &nbsp;|&nbsp; Desenvolvimento back-end com Java e Spring Boot &nbsp;|&nbsp; Análise de dados
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/aaronagapito"><img src="https://img.shields.io/badge/LinkedIn-aaronagapito-0A66C2?style=flat-square" alt="LinkedIn"></a>
  <a href="mailto:aaronagapito10@gmail.com"><img src="https://img.shields.io/badge/E--mail-aaronagapito10%40gmail.com-555555?style=flat-square&logo=gmail&logoColor=white" alt="E-mail"></a>
  <img src="https://img.shields.io/badge/Diamantina_e_Montes_Claros-MG-555555?style=flat-square" alt="Diamantina e Montes Claros, MG">
</p>

---

## Sobre

Sou estudante de Sistemas de Informação na Universidade Federal dos Vales do Jequitinhonha e Mucuri (UFVJM). De outubro de 2025 a dezembro de 2026, atuei como analista de suporte de TI na Rota 88 Delivery, rede de delivery de Belo Horizonte, trabalhando com dados, sistemas de gestão e integração de plataformas. Meu interesse está na interseção entre **desenvolvimento back-end** e **dados**: construir sistemas que registram as operações de um negócio de forma confiável e transformar esses registros em informação para a tomada de decisão.

Busco uma oportunidade de **estágio em desenvolvimento back-end ou em dados** a partir de 2027.

## Experiência

**Analista de Suporte de TI** &nbsp;|&nbsp; Rota 88 Delivery, Belo Horizonte - MG &nbsp;|&nbsp; out. 2025 – dez. 2026<br>
Dados, sistemas de gestão e integração de plataformas em uma rede de delivery com várias unidades.

- Administração da plataforma de gestão **Saipos**, sistema central que consolida pedidos, estoque, caixa e vendas de todas as unidades.
- Configuração e mapeamento dos **códigos PDV** que vinculam os produtos do cardápio do iFood aos itens cadastrados na Saipos, garantindo que cada pedido chegue corretamente ao sistema e à produção.
- **Integração completa com o iFood**: cadastro e manutenção do cardápio, recebimento de pedidos, conferência de caixa e relatórios de vendas.
- Desenvolvimento de **dashboards em Power BI** com os dados exportados da Saipos, consolidando o desempenho financeiro e operacional das unidades para apoiar as decisões da direção.
- Construção de planilhas financeiras e controles de receitas, despesas e vendas.

## Projetos em destaque

### [academia-api](https://github.com/aaronagapito/academia-api)

API REST para o gerenciamento completo de uma academia: clientes, grade de aulas, agendamentos com regras de reembolso, lanchonete e loja com controle de estoque, financeiro com balanço mensal e relatórios gerenciais.

| Aspecto | Implementação |
|---|---|
| Arquitetura | Camadas (controller, service, repository), DTOs e regras de negócio nas entidades |
| Segurança | Spring Security com HTTP Basic, BCrypt e perfis de funcionário e administrador |
| Banco de dados | PostgreSQL em produção e H2 em desenvolvimento, com migrations versionadas pelo Flyway |
| Qualidade | 75 testes automatizados (JUnit 5 e MockMvc) |
| Integração contínua | GitHub Actions executando os testes com H2, com PostgreSQL e um teste de fumaça da imagem Docker |
| Implantação | Dockerfile multi-stage e Docker Compose (API e banco com um único comando) |
| Documentação | Swagger/OpenAPI e README com mais de 40 regras de negócio documentadas |

<p>
  <img src="https://img.shields.io/badge/Java-17-555555?style=flat-square&logo=openjdk&logoColor=white" alt="Java 17">
  <img src="https://img.shields.io/badge/Spring_Boot-4-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/PostgreSQL-17-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <a href="https://github.com/aaronagapito/academia-api/actions/workflows/ci.yml"><img src="https://github.com/aaronagapito/academia-api/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
</p>

### [organizador-gastos](https://github.com/aaronagapito/organizador-gastos)

Pipeline de dados (ETL) em Python que reúne extratos bancários e faturas de cartão em formatos diferentes, padroniza e categoriza as transações, grava o histórico em banco de dados com importação incremental e apresenta os resultados em um dashboard interativo.

**Demonstração online:** [organizador-gastos-aaron.streamlit.app](https://organizador-gastos-aaron.streamlit.app)

| Aspecto | Implementação |
|---|---|
| Extração | Leitura de arquivos no padrão brasileiro e internacional, com detecção automática do formato |
| Transformação | Remoção de duplicidades, categorização por regras editáveis e tratamento de transferências e estornos |
| Carga | SQLAlchemy com SQLite e PostgreSQL; importação incremental sem duplicar registros |
| Dashboard | Streamlit e Plotly, com indicadores, gráficos por mês e categoria e filtros |
| Qualidade | 60 testes automatizados com pytest, incluindo o dashboard |
| Integração contínua | GitHub Actions testando em quatro versões do Python, com PostgreSQL e com Docker Compose |

<p>
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <a href="https://github.com/aaronagapito/organizador-gastos/actions/workflows/ci.yml"><img src="https://github.com/aaronagapito/organizador-gastos/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
</p>

## Tecnologias

**Back-end**

<p>
  <img src="https://img.shields.io/badge/Java-555555?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white" alt="Spring Security">
  <img src="https://img.shields.io/badge/Hibernate%2FJPA-59666C?style=flat-square&logo=hibernate&logoColor=white" alt="Hibernate/JPA">
  <img src="https://img.shields.io/badge/JUnit_5-25A162?style=flat-square&logo=junit5&logoColor=white" alt="JUnit 5">
  <img src="https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white" alt="Maven">
  <img src="https://img.shields.io/badge/Flask-555555?style=flat-square&logo=flask&logoColor=white" alt="Flask">
</p>

**Dados**

<p>
  <img src="https://img.shields.io/badge/SQL-555555?style=flat-square" alt="SQL">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/Excel-217346?style=flat-square" alt="Excel">
  <img src="https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white" alt="R">
</p>

**Infraestrutura e ferramentas**

<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black" alt="Swagger">
  <img src="https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white" alt="LaTeX">
</p>

**Também utilizo:** JavaScript, HTML, CSS e C++.

## Formação

**Bacharelado em Sistemas de Informação** — Universidade Federal dos Vales do Jequitinhonha e Mucuri (UFVJM), Campus JK, Diamantina-MG.

Disciplinas relacionadas: Programação Orientada a Objetos, Algoritmos e Estruturas de Dados, Banco de Dados I e II, Redes de Computadores, Inteligência Artificial, Estatística, Pesquisa Operacional e Sistemas de Apoio à Decisão.

## Contato

Estou aberto a conversar sobre oportunidades de estágio, projetos e trabalhos com dados.

- LinkedIn: [linkedin.com/in/aaronagapito](https://www.linkedin.com/in/aaronagapito)
- E-mail: [aaronagapito10@gmail.com](mailto:aaronagapito10@gmail.com)
