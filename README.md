# Siega    

O Siega é uma aplicação web, projetada para otimizar a administração de instituições de ensino. O projeto foca na criação de uma interface de usuário (frontend) intuitiva e funcional, que se adapta perfeitamente a desktops e dispositivos móveis. Ele atende a três perfis de usuários distintos administrador, Professor e Aluno.

## Tecnologias Utilizadas

- Node.js
- Express
- MySQL


## Estrutura do Projeto
.
├── backend/
│   ├── node_modules/
│   ├── src/
│   ├── package-lock.json
│   └── package.json
├── frontend/
│   ├── admin/
│   ├── fonts/
│   ├── login/
│   ├── professors/
│   └── students/
└── README.md

## Instalação
Clone o repositório e instale as dependências:

git clone https://github.com/LucasPouey19/SIEGA.git

cd backend
npm install

## Como Executar

Rodar em produção:

cd backend
npm start

## Endpoints da API
Exemplo de endpoints disponíveis:

- GET /turma/listar → Lista todas as turmas.
- GET /professor/listar → Lista todos os professores.
- POST /usuario/login → Loga um usuário existente.
- POST /turma/cadastrar →  Cadastra uma nova turma.
- POST /professor/cadastrar →  Cadastra um novo pofessor.
- PUT /turma/editar → Editar o nome de uma turma.
- DELETE /turma/deletar → Deletar uma turma existente.
****
