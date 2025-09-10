# Conciliação de Vendas — Vercel (Static + Python API)

Este projeto roda na **Vercel** com:
- **Frontend estático** (`index.html`) para upload e dashboard.
- **API Python (Flask)** em `api/compare.py` que processa os arquivos, gera o Excel e responde JSON + Excel (base64).

## Como usar (localmente)
1. Instale dependências e rode o Flask (opcional, para testes locais fora da Vercel).
2. Na Vercel, basta importar o repositório. Não há build step; a plataforma serve `index.html` e cria a Function da API.

## Deploy
1. Suba estes arquivos no GitHub.
2. Na Vercel: **New Project → Import Git Repository** → selecione o repo → Deploy.

> Se seu repositório tiver subpastas, ajuste o **Root Directory** para esta pasta.

## API
`POST /api/compare` — multipart/form-data
- campos: `movimento` (file), `minhas` (file), `tol` (float opcional)

Retorno:
- JSON com KPIs, tabelas e `excel_b64` (arquivo Excel em base64).
