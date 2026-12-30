# Janela

Site de passagens em promoção. Não tem build: o Cloudflare Pages publica os arquivos como estão.

- `index.html`: a página
- `ofertas.json`: as ofertas e a configuração. É o único arquivo que muda no dia a dia.
- `_headers`: faz o navegador sempre conferir se há ofertas novas

## Configuração (em `ofertas.json`)

- `marker`: ID de parceiro da Travelpayouts
- `sub`: nome que aparece nas estatísticas quando o clique não traz a rede de origem
- `whatsapp`: link do canal

## Links por oferta

`#salvador` abre com Salvador em destaque. Para saber de onde veio o clique, acrescente
`-tt` (TikTok), `-ig` (Instagram) ou `-zap` (WhatsApp), por exemplo `#salvador-tt`.
