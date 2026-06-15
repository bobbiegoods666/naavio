# Portal de Encomiendas Retenidas — Presell Page

Presell page com captcha "No soy un robot" para Google Ads.  
Ao clicar no captcha, redireciona para: https://recetasdepasteles.online/

## Arquivos

| Arquivo | Descrição |
|---|---|
| `index.html` | Página principal com captcha |
| `privacidad.html` | Política de Privacidad |
| `terminos.html` | Términos y Condiciones |
| `aviso-legal.html` | Aviso Legal |
| `cookies.html` | Política de Cookies |
| `contacto.html` | Página de Contacto |
| `vercel.json` | Configuração do Vercel |

---

## Como publicar no Vercel

### Opção 1 — Via GitHub (recomendado)

1. Crie um repositório no GitHub (pode ser privado)
2. Faça upload de todos os arquivos desta pasta
3. Acesse [vercel.com](https://vercel.com) e faça login
4. Clique em **"Add New Project"**
5. Conecte o repositório do GitHub
6. Clique em **"Deploy"** — pronto!

### Opção 2 — Via Vercel CLI

```bash
npm i -g vercel
cd correo-presell
vercel
```

Siga as instruções no terminal. O site ficará online em segundos.

---

## Para alterar o link de redirecionamento

Abra `index.html` e edite a linha:

```js
var REDIRECT_URL = 'https://recetasdepasteles.online/';
```

---

## Estrutura de URLs no Vercel

Com `cleanUrls: true` no `vercel.json`, as páginas ficam disponíveis sem o `.html`:

- `/` → página principal
- `/privacidad`
- `/terminos`
- `/aviso-legal`
- `/cookies`
- `/contacto`
