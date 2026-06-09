# SEO Básico com HTML — Código Prático

Código de demonstração do vídeo **"Como Fazer seu Site Aparecer no Google em 2026 (SEO Básico com HTML)"** do canal [Código Prático](https://www.youtube.com/@CodigoPratico).

---

## O que está neste repositório

```
/
├── index.html                     ← Arquivo principal de demonstração
├── google_indexing_process.png    ← Diagrama Crawling → Indexing → Ranking
├── seo_principles.png             ← Checklist de Otimização SEO On-Page
└── README.md
```

### `index.html`

Arquivo HTML comentado bloco a bloco, cobrindo os 7 pontos de SEO explicados no vídeo:

| Bloco | O que demonstra |
|-------|----------------|
| 1 | `<title>` — título único e com palavra-chave |
| 2 | `<meta name="description">` — texto de prévia no Google |
| 3 | `<meta charset>` e `<meta viewport>` — tags obrigatórias |
| 4 | Open Graph — preview no WhatsApp e redes sociais |
| 5 | `<link rel="canonical">` — evita conteúdo duplicado |
| 6 | Favicon — ícone na aba do navegador |
| 7 | Links internos com anchor text descritivo |
| 8 | Hierarquia de headings — H1 único, H2/H3 lógicos |
| 9 | Alt text em imagens — descritivo vs. genérico vs. decorativo |
| 10 | Comparativo visual anchor text ruim × bom |

### `diagrama-seo.svg`

Diagrama vetorial das três etapas que o Google usa para processar seu site:

```
Rastreamento → Indexação → Classificação
```

Pode ser aberto diretamente no navegador ou incorporado em qualquer página com `<img src="diagrama-seo.svg">`.

---

## Como usar

Não há dependências ou instalação. Basta clonar e abrir o arquivo no navegador:

```bash
git clone https://github.com/Nickolasbini/seo-basico-html
cd seo-basico-html
```

Abra o `index.html` no VS Code e use a extensão **Live Server** para visualizar com recarregamento automático, ou arraste o arquivo direto para o navegador.

O Tailwind CSS é carregado via CDN — não é necessário instalar nada localmente.

---

## Tecnologias

- HTML5 semântico
- [Tailwind CSS](https://tailwindcss.com/) via CDN
- SVG puro

---

## Conceitos cobertos

- **Title tag** — campo mais importante para o Google; único por página; palavra-chave no início; até 60 caracteres
- **Meta description** — texto de convite ao clique; até 160 caracteres; não afeta ranking diretamente
- **URL amigável** — palavras separadas por hífen; minúsculas; sem parâmetros desnecessários
- **Headings** — uma única `<h1>` por página; hierarquia lógica de `<h2>` e `<h3>`; não use heading para estilizar texto
- **Alt text** — descreva imagens relevantes; use `alt=""` para imagens decorativas
- **Links internos** — anchor text descritivo; evite "clique aqui" e "saiba mais"
- **Open Graph** — `og:title`, `og:description`, `og:image` (1200×630 px), `og:url`
- **Canonical** — aponta a URL oficial da página para evitar duplicidade

---

## Referência oficial

Todo o conteúdo é baseado na documentação do Google Search Central:

> [developers.google.com/search/docs/fundamentals/seo-starter-guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)

---

## Vídeos relacionados

- [Como Criar um Site do Zero em 2026](https://youtu.be/rfZOHkdd90g)
- [Como Criar um Site do Zero em 2025](https://youtu.be/kIImolG-C1M)
- [Por Que Seu Site Não Parece Profissional (6 Passos)](https://youtu.be/HKAX_eWmCQE)

---

## Agência

Precisa de um site profissional para sua empresa?
**[Cervo Digital](https://cervodigital.com.br)** - desenvolvimento web e automação.

---

## Licença

MIT — use, modifique e distribua à vontade.