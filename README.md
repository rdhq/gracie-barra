# Gracie Barra Braga — Website

Site institucional estático da Gracie Barra Braga (Jiu-Jitsu para Todos®).

## Estrutura
- `index.html` — página inicial (hero com carrossel, programas, método, contactos)
- `loja.html` — loja (kimonos, faixas, etc.) com integração Shopify Buy Button
- `assets/` — `styles.css`, logótipo, fotografias otimizadas

## Desenvolvimento local
```bash
python3 -m http.server 8000
# abrir http://localhost:8000
```

## Deploy
Site estático, sem build. Configurado para a Vercel (`vercel.json`).
