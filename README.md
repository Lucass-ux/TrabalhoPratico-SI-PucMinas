# Trabalho Prático - SI PUC Minas

## Sobre o projeto

Este projeto foi desenvolvido como Trabalho Prático do curso de Sistemas de Informação da PUC Minas.

A aplicação consiste em um sistema web para gerenciamento e consulta de cidades turísticas, permitindo visualizar informações, cadastrar novos registros, editar e remover cidades através de uma API simulada utilizando JSON Server.

---

## Funcionalidades

- Listagem de cidades
- Cadastro de novas cidades
- Edição de cidades
- Exclusão de cidades
- Visualização de detalhes
- Sistema de favoritos
- Tela de login
- Persistência dos dados utilizando JSON Server

---

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript
- JSON Server
- Node.js

---

## Estrutura do projeto

```
TrabalhoPratico-SI-PucMinas
│
├── db/
│   └── db.json
│
├── public/
│   ├── index.html
│   ├── cadastro.html
│   ├── detalhes.html
│   ├── favoritos.html
│   ├── login.html
│   └── assets/
│       ├── css/
│       ├── img/
│       └── scripts/
│           ├── app.js
│           └── login.js
│
├── package.json
└── .gitignore
```

---

## Pré-requisitos

Antes de executar o projeto é necessário possuir instalado:

- Node.js
- npm

---

## Como executar

### 1. Clone o repositório

```bash
git clone https://github.com/Lucass-ux/TrabalhoPratico-SI-PucMinas.git
```

### 2. Entre na pasta

```bash
cd TrabalhoPratico-SI-PucMinas
```

### 3. Instale o JSON Server

```bash
npm install
npm install -g json-server
```

ou

```bash
npm install json-server
```

### 4. Execute a API

```bash
npm start
```

O JSON Server será iniciado em:

```
http://localhost:3000
```

---

## Abrindo a aplicação

Abra o arquivo

```
public/index.html
```

em um servidor local, como:

- Live Server (VS Code)
- XAMPP
- Apache
- Outro servidor HTTP

---

## API

A aplicação utiliza o JSON Server.

Base URL:

```
http://localhost:3000
```

Endpoint principal:

```
/dados
```

Operações disponíveis:

- GET
- POST
- PUT
- DELETE

---

## Organização

Os scripts JavaScript utilizam a Fetch API para consumir os endpoints do JSON Server, realizando todas as operações de CRUD.

---

## Autor

**Lucas Loiolla Gomes**

- GitHub: https://github.com/Lucass-ux
- LinkedIn: https://www.linkedin.com/in/lucas-loiolla-gomes-280aa739a
