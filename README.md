# Shams Energia · UFV 75 kW · Apresentação

Apresentação interativa de investimento em usina fotovoltaica de 75 kW — Shams Energia.

## 🚀 Deploy no Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/SEU_USUARIO/SEU_REPOSITORIO)

## 📁 Estrutura

```
.
├── index.html      # Apresentação completa (React embutido)
├── vercel.json     # Configuração de deploy estático
├── .gitignore
└── README.md
```

## 🖥️ Executar localmente

Basta abrir o `index.html` diretamente no navegador — não requer servidor ou dependências.

Para servir localmente com hot-reload:

```bash
# Python 3
python3 -m http.server 3000

# Node.js (npx)
npx serve .
```

Acesse: `http://localhost:3000`

## ⌨️ Atalhos de teclado

| Tecla | Ação |
|-------|------|
| `←` / `→` | Slide anterior / próximo |
| `Space` / `PageDown` | Próximo slide |
| `PageUp` | Slide anterior |
| `Home` / `End` | Primeiro / último slide |
| `F` | Tela cheia |
| `1`–`8` | Ir direto para o slide |

## 📦 Deploy manual no Vercel

1. Instale a CLI do Vercel: `npm i -g vercel`
2. Execute `vercel` na raiz do projeto
3. Siga as instruções — o site estará online em segundos

---

> Desenvolvido com React 18 (UMD) + Babel Standalone — zero dependências de build.
