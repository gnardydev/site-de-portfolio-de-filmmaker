# CLAUDE.md — Portfólio João Lucas

## Visão geral
Site de portfólio de João Lucas, filmmaker de eventos, festas e artistas da música. É um funil de conversão em uma única página (`index.html`), sem menu, terminando no contato.
Layout baseado no template do Figma "Minimalist 4-Slot Filmmaker Portfolio Template" (arquivo `NFzZDYAMxN55PJMXpYemsg`): hero centralizado, 4 cards grandes de filme com popup de vídeo, "sobre" com foto e números, bloco final "Let's create together".

## Configuração
- **Nome / marca**: João Lucas (título da aba: "João Lucas — Filmmaker")
- **Nicho**: eventos, festas, nightlife e artistas da música (DJs, sessões ao vivo, aftermovies)
- **Estilo / vibe**: minimal e elegante. só Inter (títulos com tracking negativo). Nos títulos, a parte de destaque (`<em>`) fica em bold e no vermelho de destaque, igual ao botão: "contam histórias.", "o João." e "juntos." (antes era Instrument Serif itálico, trocado a pedido do João)
- **Referência**: o template do Figma acima

## Cores da marca
- **Dominante (60%)**: `#0B0B0E`, quase preto (fundo)
- **Secundária (30%)**: `#F4F4F5`, off-white (texto, bordas, estrutura; usada com opacidade em `--fg-70/50/12/06`)
- **Destaque (10%)**: `#8B0000`, vermelho escuro (escolhido pelo João; antes era #E5484D) (botões de contato, ponto REC, número em destaque, partes de destaque dos títulos, separadores do carrossel, linha do popup, hover do play)

## Funil
- **Tipo**: DM (Instagram)
- **Texto do CTA**: "Entre em contato"
- **Link do CTA**: https://ig.me/m/joaomnzes_ (abre a DM direto)

## Estrutura
- **Navegação**: sem menu. Só "JOÃO LUCAS" com ponto REC no topo do hero, sem cabeçalho fixo
- **Texto do hero**: selo "PRODUTOR AUDIOVISUAL • FILMMAKER"; título "Imagens que **contam histórias.**" (segunda linha em bold vermelho); subtítulo "Produção audiovisual, captação e edição para eventos, marcas e artistas. Criando narrativas visuais através de cada projeto."
- **Vídeo no hero**: bastidores em loop. Tríptico com `bts-1/2/3.mp4` no desktop; no celular os 3 tocam em sequência em um único vídeo
- **Projetos**: minimalistas (card com capa, categoria, título e play) e popup com vídeo, descrição e CTA
- **Rolagem nos trabalhos**: dentro de "Trabalhos selecionados", cada rolagem para baixo ou para cima leva automaticamente ao próximo projeto (ou faixa de CTA), centralizado na tela. Uma rolagem longa vai para o mais próximo. Antes do primeiro card e depois da última faixa de CTA, a rolagem é livre. É feito em JS (`settle`, no evento `scrollend`), não com CSS scroll-snap, para não prender o resto da página. Respeita `prefers-reduced-motion`.
- **Faixa de prova social**: carrossel rolando, só com nomes
- **Sobre mim**: integrado ao bloco final do rodapé (fotos, texto curto, "8 clientes atendidos")
- **Retenção / analytics**: não

## Vídeos
| # | Título | Categoria | Vídeo | Capa | Descrição (popup) |
|---|--------|-----------|-------|------|-------------------|
| 1 | Buteco Sessions | Sessão ao vivo | assets/video/buteco-sessions.mp4 | assets/img/buteco-sessions.jpg | Sessão musical gravada ao vivo. Câmera na mão, perto do DJ e da pista, para levar o clima do bar para a tela. |
| 2 | Aura Mitra Oficial | Vídeo oficial (vertical 9:16) | assets/video/aura-mitra.mp4 | assets/img/aura-mitra.jpg | Vídeo oficial em formato vertical, pensado para Reels e Stories, com a presença do artista e a luz da pista no centro. |
| 3 | Festa Karibe | Aftermovie | assets/video/festa-karibe.mp4 | assets/img/festa-karibe.jpg | Aftermovie da festa: palco, telão e pista montados no ritmo da música, para quem esteve lá e para quem quer estar na próxima. |
| 4 | Baile da Sion | Aftermovie | assets/video/baile-da-sion.mp4 | assets/img/baile-da-sion.jpg | Aftermovie com trechos em preto e branco e tons quentes, alternando a intensidade da pista com momentos de detalhe. |

**Carregamento** (função `playIn`): o vídeo toca direto do arquivo, em streaming, e o `play()` é chamado dentro do toque para o iPhone deixar tocar com som. Se der erro, ou se nada carregar em 8 s (como no visualizador do Claude), o JS baixa o arquivo inteiro com `fetch` e toca como `blob:`, mostrando a % de carregamento. No hero, o caminho fica em `data-src`.

**Player no celular** (≤860px): tela cheia, com o vídeo ocupando o espaço de cima (`object-fit: contain`, vertical ou horizontal) e uma faixa compacta embaixo com categoria, título, botão "Entre em contato" e a descrição em 2 linhas. No desktop continua o popup do template, com o vídeo à esquerda e o painel à direita.

**Capas**: tiradas dos vídeos ORIGINAIS (não dos comprimidos). Para cada uma, o frame mais nítido de uma janela de 3 s (pela variância do Laplaciano), JPEG q88 com leve unsharp, até 1920px. Buteco 1920×1080 (no card, `object-position:72%` para enquadrar melhor no celular); Aura 1080×1920; Karibe 900×530 (recortada para tirar o fundo preto da plateia); Sion 1080×566 (frame do grupo na parede de polaroids). As fontes da Karibe e da Sion já são de baixa resolução, então essas capas não ficam mais nítidas que isso.

Os vídeos estão hospedados na própria pasta, em H.264 com faststart e resolução de até 1280px (7 a 11 MB cada). Só carregam quando alguém abre o popup. Para trocar um vídeo, comprima de novo com `ffmpeg -c:v libx264 -crf 29 -maxrate 1.4M -bufsize 2.8M -movflags +faststart`. Card vertical: adicionar a classe `vertical`, `data-vertical` e `style="--poster:url(...)"`.

## Depoimentos
Nenhum ainda. A seção não existe; quando chegarem, adicionar abaixo do card do projeto correspondente.

## Resultados em números
- 8 clientes atendidos (no bloco "Oi, eu sou o João")

## Clientes no carrossel
| Nome | Observação |
|------|------------|
| Buteco Sessions | projeto 1 |
| Aura Mitra | projeto 2 |
| Festa Karibe | projeto 3 |
| Baile da Sion | projeto 4 |

A Drop Studio (@dropstudiomg) não é cliente e foi tirada do carrossel a pedido do João. Ela só aparece no crédito do story de bastidores.
O carrossel repete a lista 4 vezes (2 visíveis + 2 cópias) para o loop não abrir espaço em telas largas.

## Hospedagem
- **GitHub Pages**: publicado direto da branch `main`, pasta raiz (Settings → Pages → Deploy from a branch). Endereço: https://gnardydev.github.io/site-de-portfolio-de-filmmaker/
- **Domínio próprio**: `jlfilmmaker.com.br` (comprado na Hostinger). O arquivo `CNAME` na raiz guarda o domínio; não apagar.
- **DNS na Hostinger**: 4 registros A em `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`; CNAME `www` → `gnardydev.github.io`. Em Settings → Pages: Custom domain `jlfilmmaker.com.br` + Enforce HTTPS.
- `og:image`, `og:url` e `canonical` usam o endereço absoluto `https://jlfilmmaker.com.br/`.
- `.nojekyll` na raiz: o Pages serve os arquivos como estão, sem processar com Jekyll.
- Todos os caminhos do site são relativos (`assets/...`), então funcionam no subcaminho do Pages.
- Atenção: tudo que está no repositório fica acessível pelo endereço do Pages, inclusive este CLAUDE.md e `assets/raw/`.

## Redes / contato
- Instagram: https://www.instagram.com/joaomnzes_/ (@joaomnzes_)
- WhatsApp: https://wa.me/5531973067133 (+55 31 97306-7133)
- E-mail: joaolucasmanepomuceno@gmail.com

## Arquivos
- `assets/video/bts-1.mp4`, `bts-2.mp4`, `bts-3.mp4`: bastidores, mudos, em loop no hero
- `assets/img/bts-*.jpg`: posters dos vídeos do hero
- `assets/video/*.mp4` e `assets/img/*.jpg` dos 4 projetos: vídeo e capa
- `assets/img/foto-joao.jpg`: João filmando sob luz laranja (foto principal do "sobre")
- `assets/img/story-dropstudio.jpg`: story da @dropstudiomg marcando o João (prova social, card inclinado no "sobre")
- `assets/raw/`: originais das duas fotos

---

## Regras de design (não quebrar)

1. **60/30/10**: usar só as três cores acima. Nenhuma cor nova.
2. **Hierarquia**: todo projeto segue capa (gancho) → categoria e título → detalhes no popup.
3. **CTA acima da dobra**: o botão precisa estar visível sem rolar.
4. **Repetição do CTA**: hero, depois dos projetos 2 e 4, dentro do popup e no bloco final. Mesmo texto e mesmo link em todos.
5. **Lei de Hick**: de 4 a 8 vídeos. Para adicionar um, avaliar se é melhor tirar o mais fraco.
6. **Prioridade da prova social**: trabalho primeiro, depoimentos depois, números como bônus. Nunca criar seção vazia ou placeholder.
7. **Anti-clonagem**: manter o layout e o estilo próprios desta página.
8. **Confiança acima de hype**: texto curto e honesto, sem exageros.
9. **Arquivo único**: um `index.html` com CSS e JS inline. Mídia fica em `assets/`.
10. **Responsivo**: toda edição precisa funcionar no celular e no desktop.

## Edições comuns

- **"Trocar um vídeo"**: trocar o `.mp4` e a capa em `assets/`, e no card os `data-video`, `data-title`, `data-cat`, `data-desc`, o `<h3>`, o `.cat` e o `<img>`. Atualizar a tabela de vídeos.
- **"Adicionar depoimento"**: colocar logo abaixo do card do projeto relacionado (print ou citação com @). Atualizar a seção de depoimentos.
- **"Mudar cores"**: alterar `--bg`, `--fg`, `--accent` (e as variantes `--fg-*`/`--bg-70`) no `:root`. Conferir o contraste. Atualizar as cores aqui.
- **"Mudar texto ou link do CTA"**: todos os `.js-cta` (são 5). Atualizar a seção de funil.
- **"Adicionar ou remover vídeo"**: manter entre 4 e 8 e um CTA a cada 2 cards. Atualizar a tabela.
- **"Atualizar números"**: só com números reais informados pelo João.

Depois de qualquer edição, atualizar este CLAUDE.md para ele continuar igual ao site.
