# Campaigns

Uma campanha é um arquivo `.json` em `campaigns/`. O id da campanha é o nome do arquivo sem extensão.

## Editar pelo painel

Não precisa abrir o JSON: **Editar campanha** e **Nova campanha**, no topo do painel do mestre, abrem o editor. À esquerda fica o menu: **⚙ Geral** e uma linha por cena, com o que ela mostra (`texto · auto`, `imagem · arkham-map.svg`…). À direita, só o item escolhido.

![Editor da campanha no ⚙ Geral, com o bloco Campanha aberto](images/campaign-editor-geral.png)

- **⚙ Geral** reúne o que vale para a campanha inteira, em blocos que começam fechados e dizem o que há dentro: **Campanha** (título, id, gênero, época, sistema), **Dados** (presets próprios), **Áudio** (camadas) e **Atalhos**.
- **Cada cena** abre com a miniatura da tela dos jogadores, a mesma que o `/display` vai mostrar. Clique nela para abrir o bloco **Tela** (tipo, texto, cor, imagem ou linhas do CRT). Se o gênero e a época bloqueiam CRT, a legenda avisa.
- **← / →** passam de um item ao outro; **↑ ↓ ✕** no topo da cena mudam a ordem ou removem; **+ Nova cena** cria e já abre.
- **Salvar** grava o `.json` em `campaigns/` e recarrega a campanha.

![Cena com a prévia da tela dos jogadores](images/campaign-editor-cena.png)

## Schema completo

```jsonc
{
  "id": "arkham-1923",
  "title": "O Chamado em Arkham",
  "genre": "cosmic-horror",
  "era": {
    "startYear": 1923,
    "label": "Anos 1920"
  },
  "system": "dnd5e-2014",
  "scenes": [ /* ... */ ],
  "audio": [ /* ... */ ],
  "shortcuts": [ /* ... */ ]
}
```

### `genre`

Controla o gating de tratamentos visuais ([[Scenes and Treatments|Scenes-and-Treatments]]). Valores:

- `fantasy` — bloqueia CRT (anacrônico)
- `cosmic-horror` — bloqueia CRT entre 1900-1950
- `sci-fi`, `modern`, `post-apocalyptic`, `generic` — permitem tudo

### `era.startYear`

Ano em que se passa. Influencia o derivado de variante de texto (`scroll` pré-1500, `terminal` pós-2100, etc) e o gating de CRT.

### `system`

ID de um sistema RPG registrado. Quando ausente, a UI usa defaults genéricos. Sistemas atuais:

| ID | Sistema |
|---|---|
| `dnd-3.5` | D&D 3.5 |
| `dnd5e-2014` | D&D 5e (2014) |
| `dnd5e-2024` | D&D 5e (2024) |
| `pathfinder-1e` | Pathfinder 1e |
| `pathfinder-2e` | Pathfinder 2e |
| `starfinder-1e` | Starfinder 1e |
| `starfinder-2e` | Starfinder 2e |
| `lancer` | Lancer |
| `gumshoe` | GUMSHOE |
| `daggerheart` | Daggerheart |
| `candela-obscura` | Candela Obscura |

Veja [[RPG Systems|RPG-Systems]] pra contrato e adicionar novos.

### `scenes`

Lista de cenas (mín 1). Cada cena tem `id`, `name` e um `treatment` (kind: `text`, `color`, `image`, `crt`). Detalhes em [[Scenes and Treatments|Scenes-and-Treatments]].

### `audio`

Catálogo de camadas de áudio disponíveis nesta campanha. Cada layer:

```jsonc
{
  "id": "drone",
  "label": "Drone grave",
  "src": "/assets/audio/drone.wav",
  "loop": true,
  "volume": 0.5,
  "playing": false
}
```

Detalhes (autoplay, sensorial) em [[Audio Mixer|Audio-Mixer]].

### `shortcuts`

Atalhos exibidos no painel. Schemes (`spotify:`) abrem o app nativo no iPad/Android.

```jsonc
{ "id": "spotify", "label": "Spotify", "url": "spotify:", "emoji": "🎵" }
```

URLs especiais reconhecidos: `open-assets://` aciona o endpoint local-only ([[Shortcuts and Assets|Shortcuts-and-Assets]]).

## Selecionar campanha em runtime

Pelo painel: dropdown no header. Por API: `socket.emit('selectCampaign', 'arkham-1923')`. O server recarrega o JSON, reseta a sessão (ou retoma do `.session.json` se for a mesma campanha), e broadcasta.

## Auto-reload

Edite o JSON da campanha **ativa** com o servidor rodando → ele detecta via `fs.watch()` e re-broadcasta. Útil pra ajustar texto de cena ao vivo sem restart.

## Exemplo mínimo

```jsonc
{
  "id": "test",
  "title": "Teste",
  "genre": "generic",
  "era": { "startYear": 2026 },
  "scenes": [
    {
      "id": "abertura",
      "name": "Abertura",
      "treatment": { "kind": "text", "text": "Olá, mundo." }
    }
  ],
  "audio": [],
  "shortcuts": []
}
```
