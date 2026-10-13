# Skins and Themes

O painel do mestre e a tela dos jogadores aceitam **4 skins (temas visuais)** + um modo **Auto** que deriva do gênero da campanha. Selecionável no toggle pill no header do Control.

![Skin **Magick** — campanha fantasy (A Torre de Vaelhar)](images/skin-magick.png)

![Skin **Neon** — campanha sci-fi (Contrato em Cradle)](images/skin-neon.png)

A campanha de horror cósmico (Arkham) deriva **Noir** no modo Auto — ver o painel em [[Home]].

## Skins disponíveis

| Skin | Look | Fontes | Recomendado pra |
|---|---|---|---|
| **CRT** (default histórico) | dark vermelho retro | Special Elite | sci-fi, post-apoc, modern |
| **Magick** | pergaminho/fantasia | Spectral + IM Fell English | medieval, fantasia |
| **Noir** | mono P&B alto contraste | Courier Prime | horror cósmico, detetive |
| **Neon** | cyberpunk magenta/cyan | JetBrains Mono | cyberpunk vibrante |

## Modo Auto

`Auto` é o **default pra novos usuários**. Quando ativo, o skin concreto vem do `campaign.genre`:

| genre | skin derivado |
|---|---|
| `fantasy` | **Magick** |
| `cosmic-horror` | **Noir** |
| `sci-fi` | **Neon** |
| `modern` | **CRT** |
| `post-apocalyptic` | **CRT** |
| `generic` | **CRT** |

Trocar de campanha já reflete o visual sem mexer no toggle.

Quando `Auto` está selecionado, o botão do skin atualmente derivado fica com um **ponto sutil (·)** ao lado do label — feedback visual de qual concreto está em uso.

## Escolha manual

Clicar em CRT / Magick / Noir / Neon **sobrescreve** o Auto indefinidamente — independente do gênero da campanha. Pra voltar à derivação automática, clique em `Auto` de novo.

## Persistência

A preferência salva em `localStorage.gmcr.skin` no browser. Cada dispositivo lê a própria preferência:

- **Mesmo browser** (PC, com Control e Display em abas separadas): sincroniza via `storage` event.
- **Browsers/dispositivos diferentes** (mestre no PC, TV no celular): cada um mantém sua escolha. (Sincronizar via socket está no roadmap.)

## O que muda visualmente

Cada skin troca o **chrome do painel**:
- Cores de fundo, bordas, texto
- Fontes (heading e body)
- Botões, inputs, selects
- Modais e tooltips
- Badges (sistema, status)

O que **não muda**:
- **Conteúdo das cenas** — typewriter mantém papel datilografado, CRT scene mantém phosphor verde/âmbar/azul, scroll mantém pergaminho. Cenas têm identidade própria (parte do conteúdo da campanha, não do skin).
- **Lighting overlays** — washes de cor, alerta, vinheta seguem inalterados.
- **Dice Feed** na borda inferior do display — tipografia e cores próprias por design.

## Como adicionar uma skin nova

1. **CSS**: em `client/src/index.css`, adicione um bloco `.skin--<nome> body, body.skin--<nome> { ... }` no final do arquivo, sobrescrevendo as variáveis de chrome (backgrounds, borders, fonts, etc).
2. **Tipo**: adicione o id em `ResolvedSkin` em `client/src/features/skin/useSkin.ts`.
3. **Toggle**: adicione entrada em `SKIN_OPTIONS`.
4. **(opcional) Auto-derivação**: mapeie em `deriveSkinFromGenre()` se quiser que algum gênero o use automaticamente.
5. **Fontes**: se a skin usa fontes novas, instale via `@fontsource/<font>` e importe em `main.tsx`.

Veja [[Display and PWA]] pra detalhes da tela dos jogadores e [[Campaigns]] pra como o `genre` é definido por campanha.
