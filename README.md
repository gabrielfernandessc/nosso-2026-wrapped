# Nosso 2026 — Retrospectiva no estilo Spotify Wrapped

Uma retrospectiva interativa do nosso ano de casal, feita de presente pra Bruna no formato dos stories do Spotify Wrapped: uma tela por vez, números gigantes, fotos nossas e a nossa playlist tocando de fundo do começo ao fim.

**No ar:** https://nosso-2026-wrapped.vercel.app

---

## A ideia

O ponto de partida foi a "retrospectiva literária" que circula no Instagram, que imita o Wrapped do Spotify: fundo preto granulado, arcos de luz neon desfocados nas bordas, números enormes numa fonte larga e textos curtos. Usei a mesma linguagem, mas com os números do nosso ano: as ligações de toda noite, os "eu te amo", as provas da faculdade dela e os preparativos do casamento.

O site foi pensado pra ser aberto **no celular**, a partir de um link mandado por mensagem.

## As telas

São 13 telas, que avançam sozinhas (cerca de 7,5 s cada) ou com toque:

| # | Tela | O que mostra |
|---|------|--------------|
| 1 | **Capa** | "Retrospectiva Nossa", o botão *Vamos lá* e um aviso pra dar play na playlist |
| 2 | **7 anos** | O número 7 gigante entre duas fotos inclinadas e os dias juntos desde 02/11/2019, contados ao vivo |
| 3 | **Noites de ligação** | Quantas noites seguidas de ligação antes de dormir tivemos em 2026 |
| 4 | **Minutos no telefone** | Total de minutos, a conversão em horas e dias, e um gráfico de barras "mês a mês" |
| 5 | **2h da manhã** | A ligação que foi mais longe |
| 6 | **Quiz** | "Quantos *eu te amo* eu falei em 2026?", com 4 opções e a resposta revelada ao tocar |
| 7 | **Frases mais tocadas** | Ranking: eu te amo, bom dia meu bem, bom dia meu amor, ora por mim? |
| 8 | **100%** | Todas as provas da Medicina na UNIRIO tiveram pedido de oração antes |
| 9 | **Conquista desbloqueada** | "Sobrevivente do metrô lotado", com a foto dela no metrô |
| 10 | **A nossa música** | *Stand By Me*, do Ben E. King, com a capa e um disco girando, e botões pra tocar a música ou voltar pra playlist |
| 11 | **Casamento** | Checklist animado do que fechamos em 2026: lugar, doces, fotógrafo |
| 12 | **Contagem regressiva** | Dias, horas, minutos e segundos até 17/07/2027, ao vivo |
| 13 | **Final** | Foto nossa, mensagem de agradecimento e o botão *Eu também te amo*, que solta uma chuva de corações |

## Os números

Os números não ficam fixos no código: são calculados na hora em que a página abre, a partir de poucos dados de entrada, e param de crescer em 31/12/2026.

| Dado de entrada | Valor |
|-----------------|-------|
| Início do namoro | 02/11/2019 |
| Ligações | todas as noites de 2026, em média 20 min |
| "Eu te amo" | pelo menos 5 por dia |
| "Bom dia, meu bem" e "Bom dia, meu amor" | 1 de cada por dia |
| Casamento | 17/07/2027 |

A partir disso a página calcula:
- **Noites de ligação**: dias corridos de 01/01/2026 até hoje (337 em 03/12/2026)
- **Minutos**: noites × 20 (6.740), além de horas (≈112) e dias inteiros (≈5)
- **Gráfico mês a mês**: horas de ligação em cada mês, de acordo com os dias de cada um; o mês atual aparece em verde-limão, ainda em andamento
- **Eu te amo**: noites × 5 (1.685), usado no ranking e na resposta do quiz
- **Dias juntos** e **contagem regressiva** do casamento, atualizados ao vivo

São estimativas a partir dos nossos hábitos, não um registro exato de chamadas.

## A playlist de fundo

A nossa playlist do Spotify fica num mini player fixo na parte de baixo da tela, por cima de todas as telas, e continua tocando enquanto os stories passam.

- Os navegadores **bloqueiam som automático** até a pessoa tocar na página, e o player do Spotify só começa a tocar com um toque no próprio play. Por isso, na capa, o player fica com um brilho verde pulsando e o aviso "Primeiro, aperta o play aqui" com uma seta.
- O player é controlado pela [Spotify iFrame API](https://developer.spotify.com/documentation/embeds/references/iframe-api). Quando ela avisa que a música começou (`playback_update`), o aviso some e a retrospectiva **avança sozinha**.
- Na tela de *Stand By Me*, o botão *Tocar agora* troca o player pra essa música (`loadUri`) e *Voltar pra playlist* retoma a playlist.
- Sem login no Spotify no navegador, o player toca **prévias de 30 segundos** de cada faixa. Logado, toca as músicas inteiras.

## Design

- **Fundo:** preto `#0d0d0d` com uma camada de granulado gerada por SVG (`feTurbulence`) em `mix-blend-mode: overlay`
- **Luzes neon:** gradientes radiais desfocados em três formatos (arcos em cima e embaixo, cantos opostos e uma faixa colorida), cada tela com uma combinação de cores e uma leve "respiração" animada
- **Cores do texto:** lavanda `#a99bf0`, verde-limão `#d9f27e`, salmão `#f19a8c`, lilás `#e8dcff` e rosa `#f789c4`, uma por tela, como na referência
- **Tipografia:** [Archivo](https://fonts.google.com/specimen/Archivo) expandida (`font-stretch: 125%`, peso 900) nos títulos e números, e [Inter](https://fonts.google.com/specimen/Inter) nos textos
- **Formato:** cartão vertical 9:16 que ocupa a tela inteira no celular e aparece centralizado, com cantos arredondados, no computador
- **Animações:** textos sobem em cascata ao entrar, números contam do zero até o valor, barras do gráfico crescem, checks do casamento "pulam", o disco gira e os corações sobem
- **Acessibilidade:** fotos com texto alternativo, botões com foco visível e animações desligadas para quem ativou `prefers-reduced-motion`

## Navegação

- **Toque na direita** (70% da tela): avança · **toque na esquerda** (30%): volta
- **Segurar o dedo** pausa o story, como no Instagram
- **Setas do teclado** e barra de espaço no computador
- Barras de progresso no topo mostram em qual tela você está
- O quiz, a tela da música e a tela final esperam um toque, sem avançar sozinhos

## Estrutura

```
.
├── index.html     # a página inteira: HTML, CSS e JavaScript, sem build
├── bruna.jpg      # capa
├── nos.jpg        # tela dos 7 anos e tela final
├── espelho.jpg    # tela dos 7 anos
├── careta.jpg     # frases mais tocadas
├── metro.jpg      # conquista do metrô
└── README.md
```

As fotos foram tiradas de prints do celular: um script em Python (Pillow) cortou as faixas pretas de cima e de baixo, reduziu as imagens pra no máximo 720 px de largura e salvou em JPEG com qualidade 72, ficando entre 55 e 75 KB cada.

Não há framework nem dependências. Recursos externos: Google Fonts, a Spotify iFrame API e a capa do álbum vinda do CDN do Spotify.

## Rodar localmente

```bash
python3 -m http.server 4173
```

Depois é só abrir http://localhost:4173.

## Publicar

O site está na Vercel como site estático, no projeto `nosso-2026-wrapped`:

```bash
npx vercel deploy --prod --yes
```

## Como mudar alguma coisa

- **Dados do ano** (minutos por noite, "eu te amo" por dia, datas): bloco `// números do ano` no `<script>` do `index.html`
- **Playlist ou música:** constantes `PLAYLIST` e `SBM` (URIs do Spotify)
- **Textos e fotos:** cada tela é uma `<section class="slide">` no HTML, na ordem em que aparece
- **Cores de uma tela:** variáveis `--c1`, `--c2` e `--c3` no `<div class="glow">` de cada seção

---

Feito com carinho pra Bruna, por Gabriel. Desenvolvido com a ajuda do [Claude Code](https://claude.com/claude-code).
