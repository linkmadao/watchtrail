---
title: Changelog
---

# Changelog

Fonte única do histórico de versões. A cada release, `release.bat` usa a seção da versão como notas da release e publica este arquivo no repositório público.
Single source of the version history. On every release, `release.bat` uses the version's section as the release notes and publishes this file to the public repository.

Formato / format: `## <versão> — <data>`, com as seções **English** e **Português**.

## 0.18.4 — 2026-12-07

### English
- **New Discover module:** pick a topic (anime, manga, TV, movies) and swipe suggestion cards: seen, not seen, want to watch or dropped. Clear stamps while you drag, and the card flies off as you confirm.
- **Card details:** tap a card for the synopsis, genres, extra photos and the official trailer. Outside English, the synopsis shows a loading placeholder until the translated text arrives, and falls back to the original when there is no translation.
- **Sequels and related works:** the preview shows the title's sequence and related works with your list status ("Completed", "Watching"…). Tapping one opens its details in the same layout, with a Back button.
- **Review before syncing:** at the end of the batch a review screen shows how many you marked in each status and lists every title, so you can change any choice (or open its details again) before confirming. Nothing is sent to MyAnimeList and Trakt until you confirm.
- **Sync etiquette:** background syncing pauses while you swipe and resumes when the batch ends.
- Store listing, privacy policy and permission justifications updated (new `declarativeNetRequestWithHostAccess` permission and `youtube-nocookie.com` host, used only to play trailers); new store screenshots.

### Português
- **Novo módulo Descobrir:** escolha um tema (anime, mangá, série, filme) e arraste os cards de sugestão: já vi, não vi, quero ver ou abandonei. Carimbos legíveis enquanto você arrasta e o card sai ao confirmar.
- **Detalhes do card:** toque no card para ver sinopse, gêneros, fotos extras e o trailer oficial. Fora do inglês, a sinopse mostra um carregamento até a tradução chegar e volta ao original quando não há tradução.
- **Sequência e relacionados:** a prévia mostra a sequência e as obras relacionadas com o status na sua lista ("Finalizado", "Assistindo"…). Ao tocar em uma, os detalhes dela abrem no mesmo layout, com botão Voltar.
- **Revisão antes de sincronizar:** no fim da leva, uma tela de revisão mostra quantas obras ficaram em cada status e lista todas, para você mudar qualquer escolha (ou abrir os detalhes de novo) antes de confirmar. Nada vai ao MyAnimeList e ao Trakt antes da confirmação.
- **Sincronização educada:** a sincronização em segundo plano pausa enquanto você arrasta e retoma quando a leva termina.
- Textos da loja, política de privacidade e justificativas de permissão atualizados (nova permissão `declarativeNetRequestWithHostAccess` e host `youtube-nocookie.com`, usados só para tocar trailers); novas capturas da loja.

## 0.17.32 — 2026-12-04

### English
- Sync queue with retries and an offline mode, MyAnimeList–Trakt sync per season, live progress and a queue legend.

### Português
- Fila de sincronização com retentativas e modo offline, sincronização MyAnimeList–Trakt por temporada, progresso ao vivo e legenda da fila.

## 0.17.2 — 2026-11-30

### English
- Anime arcs, search in English and Brazilian Portuguese, estimated episodes and an "unnumbered" list.

### Português
- Arcos de anime, busca em inglês e pt-BR, episódios estimados e lista de sem número.

## 0.17.1 — 2026-11-28

### English
- Production Trakt client ID.

### Português
- Client ID de produção do Trakt.

## 0.17.0 — 2026-11-28

### English
- Guided step-by-step setup, Trakt support, sync between services and site detection.

### Português
- Configuração guiada em etapas, Trakt, sincronização entre serviços e detecção de sites.

## 0.13.2 — 2026-11-16

### Português / English
- Melhorada a experiência do usuário. / Improved user experience.

## 0.13.1 — 2026-11-11

### Português / English
- Interface e experiência do usuário melhoradas. / Improved interface and user experience.

## 0.13.0 — 2026-11-10

### Português / English
- Usabilidade melhorada. / Improved usability.
