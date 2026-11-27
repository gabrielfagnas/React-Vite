# Catálogo de Livros — React

Frontend da Lista de Exercícios 2 da disciplina Programação — Web Coding. A aplicação consulta a API Flask desenvolvida na Lista 1.

## Requisitos

- Node.js e npm instalados.
- API Flask da Lista 1 em execução na porta `5000`.

## Estrutura

```text
frontend-livros/
├── index.html
├── package.json
├── vite.config.js
├── .gitignore
└── src/
    ├── App.jsx
    ├── App.css
    └── main.jsx
```

## 1. Instalar dependências

Na pasta do projeto:

```bash
npm install
```

## 2. Iniciar a API Flask

Em outro terminal, execute o projeto da Lista 1. Por padrão, a API deverá estar disponível em:

`http://127.0.0.1:5000/livros`

## 3. Iniciar o React

```bash
npm run dev
```

Abra no navegador o endereço exibido pelo Vite, normalmente `http://localhost:5173`.

## 4. Utilizar

Clique no botão **Buscar Livros**. A aplicação fará uma requisição GET para `/api/livros`. O proxy configurado no Vite encaminhará essa chamada para `http://127.0.0.1:5000/livros`.

Os livros recebidos serão exibidos na tela. A aplicação também apresenta o estado de carregamento e uma mensagem caso a API não esteja disponível.

## 5. Gerar versão de produção

```bash
npm run build
```

Os arquivos gerados ficarão na pasta `dist/`.

## Observação sobre a integração

O proxy do Vite é utilizado somente durante o desenvolvimento. Com ele, não é necessário habilitar CORS no Flask para executar esta atividade localmente. Mantenha o servidor Flask e o servidor Vite em execução enquanto testa a aplicação.
