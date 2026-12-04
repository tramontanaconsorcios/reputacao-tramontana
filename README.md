# Reputação — Tramontana Consórcios

Página "A conta da reputação": 5 reclamações no Reclame Aqui diante de 6 mil clientes, mais de 500 avaliações no Google
e mais de 100 depoimentos em vídeo. Feita para o consultor enviar ao cliente; sai com `noindex` (uso por link).

- `site/`: o que vai ao ar. A página é um arquivo só (`site/index.html`), com imagens, fontes (Poppins, licença em
  `site/fontes/OFL.txt`), o cartão do link (`capa.jpg`; `og.jpg` é a capa antiga, mantida para links já enviados), ícones, a página 404 e os cabeçalhos do servidor (`_headers`).
- `wrangler.jsonc`: site estático na Cloudflare (Workers, só arquivos).
- `docs/cloudflare.md`: como o site está ligado na Cloudflare e o que conferir depois de publicar.
- `CLAUDE.md`: regras para quem for mexer.

Endereço previsto: https://reputacao.tramontanaconsorcios.com.br (está escrito dentro de `site/index.html`: tag canônica,
cartão do link e dados estruturados; se mudar, trocar lá).
