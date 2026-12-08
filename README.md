# Controle Financeiro

Aplicação full stack para organizar receitas e despesas, controlar o saldo mensal e visualizar um resumo financeiro por meio de gráficos. Meu primeiro projeto full stack colocado em produção.

## Funcionalidades

- Cadastro e login de usuários, com autenticação por token (JWT) e senhas protegidas por hash (bcryptjs)
- Registro, edição, consulta e exclusão de lançamentos financeiros
- Registros vinculados ao usuário autenticado
- Dashboard com totais do período e comparação com o mês anterior
- Gráficos de proventos, subsídios e despesas por categoria

## Tecnologias

- **Front-end:** React, Vite, TailwindCSS, React Router, Axios, Recharts, Lucide React
- **Back-end:** Node.js, Express
- **Banco de dados:** MySQL
- **Autenticação:** JWT, bcryptjs

## Como executar

1. Clone o repositório: `git clone https://github.com/RobsonDouglasF/controle-financeiro.git`
2. No back-end: instale as dependências (`npm install`), configure o acesso ao seu MySQL e inicie o servidor (`npm start`)
3. No front-end: instale as dependências (`npm install`) e rode `npm run dev`

> Observação: ajuste os nomes das pastas e os comandos conforme a estrutura do repositório, e crie o banco de dados MySQL antes de subir o servidor.

## Autor

**Robson Douglas Freitas Junior**

- Portfólio: https://portifolio-delta-three-74.vercel.app/
- LinkedIn: https://www.linkedin.com/in/robsondouglas/
- GitHub: https://github.com/RobsonDouglasF
