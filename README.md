# Yourself API

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase_Admin-FFCA28?logo=firebase&logoColor=black) ![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)

API REST do [Yourself](https://github.com/matheusslena/yourself-front), app de tarefas e estudos com pomodoro e gamificação. Projeto de conclusão do curso Técnico em Desenvolvimento de Sistemas (SENAI, 2024), feito em equipe de quatro pessoas.

> Este repositório é uma cópia do projeto original da equipe, que reenviei aqui depois de perder o acesso ao computador onde estava o repositório local.

## O que ela faz

- Autentica cada requisição com o token do Firebase Authentication (`Authorization: Bearer`).
- Guarda usuários, atividades e itens no Firestore, via Firebase Admin.
- Valida a entrada de cada rota com middlewares próprios.
- Está pronta para deploy na Vercel (`vercel.json`).

## Rotas

| Recurso | Rotas |
|---|---|
| `/usuario` | `cadastrar`, `autenticar`, `reautenticar`, `mostrar`, `mostrar-estatisticas`, `mostrar-preferencias`, `atualizar`, `atualizar-preferencias`, `deletar`, `autenticar-jwt` |
| `/atividade` | `cadastrar`, `mostrar`, `atualizar`, `deletar` |
| `/item` | `cadastrar`, `comprar`, `mostrar`, `mostrar-todos`, `atualizar`, `deletar` |

## Estrutura

```
server.js            app Express e registro das rotas
src/routes/          rotas por recurso
src/middlewares/     autenticação e validações
src/controllers/     entrada e saída HTTP
src/services/        regras de negócio
src/repositories/    acesso ao Firestore
src/models/          modelos de dados
```

## Como rodar

```bash
git clone https://github.com/matheusslena/yourself-back.git
cd yourself-back
npm install
```

Crie um `.env` com a conta de serviço de um projeto Firebase seu (`FIREBASE_PROJECT_ID`, `FIREBASE_PRIVATE_KEY_ID`, `FIREBASE_PRIVATE_KEY`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_CLIENT_ID`, `FIREBASE_AUTH_URI`, `FIREBASE_TOKEN_URI`, `FIREBASE_AUTH_PROVIDER_X509_CERT_URL`, `FIREBASE_CLIENT_X509_CERT_URL`) e, se quiser, `PORT`. Depois rode `npm start`.
