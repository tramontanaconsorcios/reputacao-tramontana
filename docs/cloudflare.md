# Ligar a página da reputação na Cloudflare (para a Dani)

Endereço previsto: **https://reputacao.tramontanaconsorcios.com.br**
(se for outro, avisar antes: o endereço está escrito dentro da página, na tag canônica, no cartão do link e nos dados estruturados)

## 1. Criar o Worker a partir do repositório
1. Cloudflare → **Workers & Pages** → **Create** → **Import a repository** (Workers).
2. Conectar o GitHub e escolher o repositório `eduardobeilke/REPUTA-O-TRAMONTANA`
   (se não aparecer, liberar o repositório no app da Cloudflare no GitHub).
3. Configurar:
   - Nome do projeto: `reputacao-tramontana`
   - Branch de produção: `main`
   - Build command: *(vazio)*
   - Deploy command: `npx wrangler deploy`
   - Pasta raiz: `/`
4. Salvar e fazer o primeiro deploy. Não há banco, senha nem variável: é só arquivo.

## 2. Endereço
Worker `reputacao-tramontana` → **Settings** → **Domains & Routes** → **Add** → **Custom domain** → `reputacao.tramontanaconsorcios.com.br`.

## 3. Conferir
| Endereço | Esperado |
|---|---|
| `/` | A página, com a balança na abertura |
| `/og.jpg` | A imagem do cartão do link (a balança com o logo) |
| `/qualquer-coisa` | Página "Esta página não existe." |

No bloco "As cinco", o quadro à esquerda mostra o selo "Verificada por Reclame AQUI". Ele só aparece no endereço final;
no endereço `workers.dev` aparece o link "Conferir no Reclame Aqui".

Daqui para a frente, cada atualização na `main` publica o site sozinho. Push na `main` só com o ok do Eduardo.
