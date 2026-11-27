# 📚 Catálogo de Livros – AV2 Revisão 2

## Sobre o projeto

Este projeto foi desenvolvido como parte da atividade AV2 – Revisão 2. O objetivo é criar uma aplicação web para consultar e apresentar uma lista de livros utilizando React e uma API desenvolvida em Flask.

A aplicação permite que o usuário clique em um botão para buscar os livros cadastrados na API e visualizar suas informações na tela.

## 🚀 Tecnologias utilizadas

- **React:** desenvolvimento da interface.
- **Vite:** criação e execução do projeto front-end.
- **JavaScript:** lógica da aplicação e requisições.
- **Python:** desenvolvimento do back-end.
- **Flask:** criação da API.
- **CSS:** estilização da página.

## 📂 Estrutura do projeto

```text
REVISÃO 2AV2/
│
├── frontend-livros/
│   ├── src/
│   ├── public/
│   ├── package.json
│   ├── vite.config.js
│   └── index.html
│
└── README.md
```

*Observação: o back-end Flask utiliza o arquivo `app.py`, desenvolvido na primeira revisão.*

## ⚙️ Funcionalidades

- Exibição do título **Catálogo de Livros**.
- Botão **Buscar Livros**.
- Consulta dos livros por meio de uma requisição GET.
- Integração entre React e Flask.
- Exibição dinâmica dos livros.
- Apresentação de ID, título, autor e ano.
- Mensagem de carregamento durante a consulta.
- Mensagem de erro caso a API esteja indisponível.

## 🔧 Como executar o projeto

### 1. Iniciar o back-end (Flask)

Acesse a pasta onde está localizado o arquivo `app.py` e execute:

```bash
python app.py
```

A API ficará disponível em:

```text
http://127.0.0.1:5000
```

### 2. Iniciar o front-end (React)

Abra outro terminal e entre na pasta `frontend-livros`:

```bash
cd frontend-livros
```

Instale as dependências:

```bash
npm install
```

Inicie a aplicação:

```bash
npm run dev
```

Acesse o endereço apresentado pelo Vite, normalmente:

```text
http://localhost:5173
```

### 3. Consultar os livros

Na página inicial, clique no botão **Buscar Livros**.

A aplicação realizará uma requisição para `/api/livros`, que será encaminhada pelo proxy do Vite para:

```text
http://127.0.0.1:5000/livros
```

Os livros recebidos serão apresentados na tela.

## 🧪 Testes realizados

Foram definidos os seguintes testes para verificar o funcionamento da aplicação:

1. Verificar se a API Flask retorna os três livros em formato JSON.
2. Iniciar a aplicação React.
3. Verificar se o botão Buscar Livros está visível.
4. Clicar no botão e confirmar a exibição dos três livros.
5. Interromper o servidor Flask e realizar uma nova consulta.
6. Verificar se a interface apresenta uma mensagem de erro quando a API está indisponível.

## 📦 Gerar versão de produção

Para gerar a versão otimizada do front-end, execute:

```bash
npm run build
```

Os arquivos de produção serão gerados na pasta `dist/`.

Para visualizar essa versão localmente, utilize:

```bash
npm run preview
```

## 🎯 Objetivo da atividade

Praticar os conceitos de desenvolvimento com React, criação de componentes, utilização de estados, eventos de clique, requisições HTTP com Fetch API, consumo de dados JSON e integração entre front-end e back-end.

---

**Projeto acadêmico desenvolvido para a atividade AV2 – Revisão 2.**
