# Automação de Testes E2E e API (Híbridos)

Este projeto contém a suíte de testes automatizados para o fluxo de E-commerce (Carrinho e Checkout), englobando testes visuais (Web), testes de contrato de backend (API) e **testes híbridos** de integridade de dados (Front-end vs Back-end).

O framework foi arquitetado com base em princípios Sêniores de automação, utilizando **BDD (Behavior-Driven Development)**, **Page Object Model (POM)** e **Data-Driven API Routing**.

## Stack Tecnológica

* **[Cypress](https://www.cypress.io/):** Framework principal de testes (Web e rede).
* **[Cucumber / Gherkin](https://github.com/badeball/cypress-cucumber-preprocessor):** Escrita de cenários declarativos e reutilizáveis.
* **JavaScript:** Lógica de automação e orquestração.
* **Lodash / jQuery:** Para manipulação de dados e raspagem (scraping) de DOM.

## Destaques da Arquitetura

* **Testes Híbridos (Web + API):** Validação de ponta a ponta que garante que os dados exibidos na interface (ex: quantidade e preço no carrinho) são matematicamente idênticos aos dados persistidos no banco de dados através da API.
* **Motor Orquestrador de API (`ApiService.js`):** Um serviço centralizado que monta rotas, métodos e payloads dinamicamente com base em um dicionário de APIs (`ApiSchema.js`), eliminando a duplicação de requisições HTTP pelo código.
* **Independência de Estado:** Uso de funções recursivas e hooks (`Before`/`After`) para garantir que o ambiente seja limpo via UI ou API antes e depois de cada cenário, evitando falsos positivos.

---

## Pré-requisitos

Para rodar este projeto na sua máquina, você precisará ter instalado:

1. **[Node.js](https://nodejs.org/en/)** (Versão 14 ou superior)
2. **Gerenciador de pacotes:** `npm` (que já vem com o Node) ou `yarn`.
3. **Aplicação Local Rodando:** Os testes apontam para o servidor local. A aplicação alvo (Front-end e API Mockada) precisa estar em execução em:
   * **URL Base:** `http://localhost:3000`
   * **Endpoint da API:** `http://localhost:3000/api`

---

## Instalação

Clone este repositório e instale as dependências executando os comandos abaixo no seu terminal:

```bash
# 1. Clone o repositório
git clone https://github.com/cBalotelli/qa-cypress-commerce.git

# 2. Acesse a pasta do projeto
cd qa-cypress-commerce

# 3. Instale as dependências do Cypress e do Cucumber
npm install

# 4. Executar uma Feature Específica (Modo Headless) Exemplo:

npx cypress run --spec "cypress/e2e/features/Frontend/Checkout.feature"