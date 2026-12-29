# ⚽ Copa do Mundo 2026

Tabela interativa da Copa do Mundo FIFA 2026 com os resultados finais dos 104 jogos.

**[→ Ver online](https://copa-mundo-2026.amplify.app)**

## Funcionalidades

- 🏳️ Todos os 12 grupos com as 48 seleções e bandeiras SVG
- 📊 Classificação calculada automaticamente a partir dos placares
- 🏆 Chave do mata-mata completa (32-avos → Final)
- 🎯 Simulador do mata-mata

## Stack

- **React 18 + Vite**: frontend
- **[flag-icons](https://github.com/lipis/flag-icons)**: bandeiras SVG
- **[football-data.org](https://www.football-data.org)**: origem dos resultados, gravados em `public/api/matches.json`
- **AWS Amplify**: hospedagem do site estático

## Configuração

```bash
npm install
npm run build
npm run preview
```

O site não precisa de chave de API. A página lê `/api/matches`, que o Amplify entrega a partir de `public/api/matches.json` (rota definida em `amplify.jsonc`). O servidor local não aplica essa rota, então os placares só aparecem no site publicado.

## Deploy

A publicação é manual, pela AWS CLI:

```bash
aws amplifygen3 deploy                    # ambiente de teste
aws amplifygen3 deploy --env production   # site definitivo
```

---
*Atualizado em: 2026-12-29*
