# SolarTech — Landing Page

Landing page de conversão para captação de leads de energia solar, focada em direcionar o visitante para o WhatsApp. Single-file (HTML + CSS + JS inline), mobile-first, sem dependência de build.

## Stack

- **Bootstrap 5.3** (CDN) — grid e componentes (carousel)
- **Bootstrap Icons 1.10.5** (CDN) — ícones de interface
- **Google Fonts** — Montserrat (títulos) e Open Sans (corpo)
- **Meta Pixel** — rastreamento de conversões
- Sem framework JS, sem build step — é um único arquivo `.html` que roda em qualquer lugar

## Estrutura da página

| Seção | Descrição |
|---|---|
| Header | Logo + botão de WhatsApp, fixo no topo (`sticky-top`) |
| Hero | Título de impacto, subtítulo e CTA principal sobre imagem de fundo |
| Vantagens | 3 cards (Sustentabilidade, Valorização do Imóvel, Energia Limpa) com ícones SVG custom em duas cores |
| Depoimentos | Carrossel funcional (Bootstrap `carousel`) com 4 depoimentos, setas e dots customizados |
| CTA final | Banner de fechamento, clicável, levando ao WhatsApp |
| WhatsApp flutuante | Botão fixo no canto inferior direito, visível em toda a navegação |

## ⚙️ Configuração antes de publicar

Existem 3 coisas que **precisam** ser trocadas antes de colocar no ar — buscar por elas no arquivo:

### 1. Número de WhatsApp
Atualmente usa um número de exemplo (`5511999999999`) em **4 lugares**: botão do header, CTA do hero, banner final e botão flutuante. Procure por `wa.me/5511999999999` e substitua pelo número real no formato `55DDDNÚMERO` (sem espaços, sem `+`).

### 2. ID do Meta Pixel
No `<head>`, procure por `SEU_PIXEL_ID_AQUI` (aparece 2x: no script e no `<noscript>`) e substitua pelo ID do seu Pixel, encontrado no Gerenciador de Eventos do Meta.

```js
fbq('init', 'SEU_PIXEL_ID_AQUI'); // <-- trocar aqui
```

### 3. Imagens
Hero e avatares dos depoimentos usam imagens de banco gratuito (Unsplash) como placeholder. Recomendado trocar por:
- Uma foto real de instalação/imóvel no hero (`.hero-section` no CSS, propriedade `background`)
- Fotos reais dos clientes nos depoimentos (ou remover a seção se não houver fotos autorizadas)

## Rastreamento (Meta Pixel)

| Evento | Onde dispara | Parâmetro |
|---|---|---|
| `PageView` | Ao carregar a página | — |
| `Contact` | Clique no botão do header | `content_name: 'header'` |
| `Contact` | Clique no CTA do hero | `content_name: 'hero_cta'` |
| `Contact` | Clique no banner final | `content_name: 'bottom_cta'` |
| `Contact` | Clique no botão flutuante | `content_name: 'floating_button'` |

O evento `Contact` foi escolhido por ser o evento padrão da Meta para contato via chat/telefone/WhatsApp. Isso permite comparar, no Gerenciador de Eventos, qual CTA está gerando mais cliques.

Todos os links de WhatsApp abrem em nova aba (`target="_blank"`), então a página atual não é descartada no clique — o evento tem tempo de disparar normalmente, sem necessidade de delay ou `preventDefault`.

> **Próximo passo recomendado:** implementar a Conversions API (server-side) como complemento ao Pixel, para não depender só do navegador do visitante (bloqueadores de anúncio, Safari com ITP, etc.).

## Personalização visual

Cores, tipografia e espaçamentos centralizados em variáveis CSS no topo do `<style>`:

```css
:root {
    --solar-yellow: #FFC107;
    --solar-yellow-hover: #e0a800;
    --solar-blue: #0A192F;
    --solar-blue-light: #0d2344;
    --text-dark: #212529;
}
```

Trocar essas variáveis já atualiza botões, ícones, títulos e o banner final de forma consistente.

## Como testar localmente

Não precisa de servidor nem instalação — é um HTML estático:

1. Abra o arquivo `.html` direto no navegador, **ou**
2. Sirva localmente para evitar bloqueios de CORS em alguns navegadores:
   ```bash
   python3 -m http.server 8000
   ```
   e acesse `http://localhost:8000`

Para conferir se o Pixel está disparando corretamente, instale a extensão **Meta Pixel Helper** no Chrome e observe os eventos ao navegar e clicar nos CTAs.

## Deploy

Por ser um único arquivo estático, pode ser hospedado em qualquer lugar sem configuração extra: Netlify, Vercel, GitHub Pages, Cloudflare Pages, ou até um bucket S3/CDN simples.

## Checklist antes de publicar

- [ ] Trocar número de WhatsApp nos 4 pontos
- [ ] Trocar ID do Meta Pixel (2 ocorrências)
- [ ] Trocar imagem de fundo do hero
- [ ] Trocar/validar fotos e textos dos depoimentos (usar depoimentos reais sempre que possível)
- [ ] Conferir `<title>` e `meta description` para SEO
- [ ] Testar os 4 CTAs de WhatsApp em um celular real
- [ ] Validar disparo dos eventos no Meta Pixel Helper
