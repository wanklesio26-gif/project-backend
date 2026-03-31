🚀 API Backend - Project Root
Este é o servidor backend da aplicação, construído com Node.js e Express, seguindo o padrão de arquitetura MVC (Model-View-Controller). A API conta com autenticação JWT, documentação interativa e integração com banco de dados relacional.

📋 Funcionalidades
CRUD Completo: Gerenciamento de recursos com persistência em banco de dados.

Autenticação: Sistema de login com geração de tokens JSON Web Token (JWT).

Segurança: Criptografia de senhas utilizando bcryptjs.

Documentação: Interface interativa para testes de endpoints via Swagger.

🛠 Tecnologias
Runtime: Node.js

Framework: Express

Banco de Dados: PostgreSQL (via pg)

ORM: Sequelize

Segurança: JWT e Bcryptjs

⚙️ Configuração e Instalação
1. Pré-requisitos
Certifique-se de ter instalado:

Node.js (v18 ou superior recomendado)

Instância do PostgreSQL ativa 

2. Instalação das Dependências
No terminal, execute:

Bash
npm install
3. Variáveis de Ambiente
O projeto utiliza um arquivo .env para configurações sensíveis. Certifique-se de que os seguintes campos estão preenchidos:


PORT: Porta do servidor (Padrão: 3001) 


JWT_SECRET: Chave para assinatura dos tokens 


DB_HOST, DB_USER, DB_PASSWORD, DB_NAME: Credenciais do banco de dados 

4. Banco de Dados (Migrations)
Para criar as tabelas e a estrutura do banco através do Sequelize CLI:

Bash
npx sequelize-cli db:migrate
🚀 Execução

Bash

npm run dev


📖 Documentação da API
A documentação detalhada dos endpoints (Swagger) pode ser acessada em:
http://localhost:30 01/api-docs (ou a rota definida no seu arquivo de rotas).

📂 Estrutura de Pastas (Padrão MVC)
Plaintext
src/
├── config/         # Configurações de banco e bibliotecas
├── controllers/    # Lógica de controle das requisições
├── models/         # Definição dos schemas e tabelas
├── routes/         # Definição dos endpoints da API
├── migrations/     # Histórico de alterações do banco
└── server.js       # Ponto de entrada da aplicação