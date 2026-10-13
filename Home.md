# GM Control Room — Wiki

Painel de controle de RPG de mesa em tempo real: cenas adaptativas, iluminação, áudio, Spotify (por cena), dados, tracker de combate, clocks, recursos de party, bibliotecas de criaturas/encontros, tabelas aleatórias, notas e tela dos jogadores como PWA.

> **Motor agnóstico de sistema**: nada de regras embutidas no servidor; sistemas RPG vêm do monorepo `@lippelt/srd-*` (D&D 5e, Pathfinder, Lancer, GUMSHOE, Daggerheart e mais).

## Telas

![Painel do mestre — campanha Arkham, cards arrastáveis](images/master-dashboard.png)

![Tela dos jogadores — cena typewriter (A carta)](images/scene-typewriter.png)

![Tela dos jogadores — combate, clocks e feed de dados](images/display-combat.png)

## Documentação

### Setup
- [[Quick Start]] — instalação, dev vs produção, `.env`
- [[Spotify]] — OAuth, escopos, shuffle/repeat, playlists
- [[Development]] — workspaces, build:shared, scripts

### Conteúdo (campanhas)
- [[Campaigns]] — schema JSON completo
- [[Scenes and Treatments]] — text (typewriter/scroll/terminal), color, image, CRT + gating de gênero/época
- [[Lighting and Atmosphere]] — washes, alerta pulsante, vinheta
- [[Audio Mixer]] — camadas, loop, autoplay, acessibilidade sensorial
- [[Shortcuts and Assets]] — atalhos, abrir pasta de assets, custom URLs

### Ferramentas do mestre
- [[Combat Tracker]] — combatentes, HP/maxHP, status, campos por sistema
- [[Creature Library|Creature-Library]] — banco de NPCs/monstros (import 5etools), reutilizável entre sessões
- [[Encounter Library|Encounter-Library]] — grupos prontos pra re-jogar
- [[Clocks]] — contadores de progresso estilo Blades/PbtA
- [[Party Resources|Party-Resources]] — pools de party/sessão declarados pelo sistema (ex.: Glory/Ruin)
- [[Random Tables|Random-Tables]] — rolador de tabelas (loot, encontros, rumores)
- [[Dice and Roll History]] — roller, regras de sistema, histórico
- [[GM Notes]] — notas livres persistidas
- [[RPG Systems]] — registry, lista de sistemas suportados, criar sistema novo

### Display (tela dos jogadores)
- [[Display and PWA]] — instalação como PWA, audio toggle, dice feed, tracker
- [[Skins and Themes|Skins-and-Themes]] — 4 skins (CRT/Magick/Noir/Neon) + modo Auto por gênero
- [[Persistence]] — `.session.json`, auto-reload de campanha

### Arquitetura
- [[Architecture]] — monorepo, fluxos, socket.io
- [[Socket Events]] — contrato dos eventos `ServerToClient` e `ClientToServer`

## Repositório

- [Código](https://github.com/flippelt/gm-control-room)
- [Issues](https://github.com/flippelt/gm-control-room/issues)
- [SRD Systems (público)](https://github.com/flippelt/gmcr-srd-systems)
- [session-kit](https://github.com/flippelt/session-kit) — um YAML de sessão emite a campanha deste painel
- [rpg-prop-kit](https://www.npmjs.com/package/rpg-prop-kit) — CRT das cenas
