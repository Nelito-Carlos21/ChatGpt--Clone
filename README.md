# ChatGPT-Clone (Frontend + Backend)

Este repositório contém um projeto completo **clone** do ChatGPT (frontend + backend) que integra com a API oficial da OpenAI. O objetivo é fornecer uma base funcional, pronta para você hospedar ou modificar para estudos e demonstrações.

> **Aviso**: Este projeto NÃO inclui sua chave da OpenAI. Use o arquivo `.env.example` como referência e coloque sua chave em `.env` (ou configure em seu ambiente).

## Estrutura do repositório

```
chatgpt-clone/
├─ backend/
│  ├─ package.json
│  ├─ index.js
│  ├─ routes/chat.js
│  ├─ .env.example
│  └─ README.md
├─ frontend/
│  ├─ package.json
│  ├─ index.html
│  ├─ src/
│  │  ├─ main.jsx
│  │  └─ App.jsx
│  └─ README.md
├─ README.md
└─ LICENSE
```

## Backend (Node + Express)

### Rotas principais
- `POST /api/chat` — recebe um JSON `{ "messages": [{role, content}, ...] }` e encaminha para a API de Chat da OpenAI, retornando a resposta.

### Instalar e rodar
```bash
cd backend
npm install
# coloque sua chave em .env com OPENAI_API_KEY=sk-...
node index.js
# server roda em http://localhost:4000 por padrão
```

## Frontend (React + Vite-like setup)

### Rodar
```bash
cd frontend
npm install
npm run dev
# abre http://localhost:5173 (ou porta padrão do Vite)
```

O frontend oferece uma UI simples (lista de mensagens, input e botão de enviar) que faz requisições para o backend.

## Variáveis de ambiente
Crie um arquivo `.env` no diretório `backend` com:
```
OPENAI_API_KEY=sk-...
PORT=4000
```

## Licença
MIT

