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
- **A sync queue that keeps going:** changes made offline are saved right away and sent as soon as the connection is back. When a service asks to slow down, the queue waits and resumes on its own, and you can follow it ("N in the queue", "continues by about 3:40 PM", "Continue now").
- **Season-aware sync between MyAnimeList and Trakt:** anime split into seasons on one side and a single entry on the other are now matched season by season, so the right episodes land on the right season.
- **Live progress and a legend:** while copying between services you see how many works are done, what is processing, waiting, up to date or failed (failures are retried), with a legend that explains each icon.
- **Migrate from Simkl to Trakt:** connect Simkl once and your whole history is copied to Trakt on its own, with progress, retries and resume after a pause. A titles-needing-a-manual-link list shows anything that could not be matched.
- Movies get a clear "Mark as watched" action (and "Not out yet" before release); many small fixes to how seasons and episode counts are read.

### Português
- **Uma fila de sincronização que não desiste:** alterações feitas offline são salvas na hora e enviadas assim que a conexão volta. Quando um serviço pede para ir mais devagar, a fila espera e retoma sozinha, e você acompanha ("N na fila", "continua por volta das 15:40", "Continuar agora").
- **Sincronização MyAnimeList–Trakt por temporada:** animes divididos em temporadas de um lado e numa entrada só do outro agora são casados temporada a temporada, e os episódios certos caem na temporada certa.
- **Progresso ao vivo e legenda:** ao copiar entre serviços você vê quantas obras já foram, o que está processando, aguardando, em dia ou falhou (as falhas são tentadas de novo), com uma legenda que explica cada ícone.
- **Migração do Simkl para o Trakt:** conecte o Simkl uma vez e todo o seu histórico é copiado para o Trakt sozinho, com progresso, retentativas e retomada depois de uma pausa. Uma lista de obras que precisam de vínculo manual mostra o que não deu para casar.
- Filmes ganham a ação clara "Marcar como visto" (e "Ainda não lançado" antes da estreia); vários ajustes pequenos na leitura de temporadas e contagem de episódios.

## 0.17.2 — 2026-11-30

### English
- **Anime arcs:** shows a streaming site splits into arcs or "seasons" (like long-running anime) are mapped to the right season and episode, so your history lands where it belongs.
- **Search in English and Brazilian Portuguese:** find a title by either name, whichever language you remember it in.
- **Estimated episodes:** when a Netflix title's episode names don't match the official list, the number is estimated from the order they were watched, and you can review them ("See the N estimated episodes").
- **Episodes without a number:** episodes the platform sent but that could not be found in the episode list are gathered in their own list, instead of being silently lost.

### Português
- **Arcos de anime:** séries que o site de streaming divide em arcos ou "temporadas" (como animes longos) são ligadas à temporada e ao episódio certos, e seu histórico cai no lugar certo.
- **Busca em inglês e em português do Brasil:** encontre uma obra por qualquer um dos nomes, no idioma que você lembrar.
- **Episódios estimados:** quando os nomes dos episódios da Netflix não batem com a lista oficial, o número é estimado pela ordem em que foram vistos, e você pode revisá-los ("Ver os N episódios estimados").
- **Episódios sem número:** episódios que a plataforma mandou mas que não foram achados na lista de episódios ficam reunidos numa lista própria, em vez de se perderem em silêncio.

## 0.17.1 — 2026-11-28

### English
- Sign-in with Trakt now uses the production client ID, so connecting your Trakt account works for everyone and not only on the developer's setup.

### Português
- O login com o Trakt passou a usar o Client ID de produção, então conectar a sua conta do Trakt funciona para todo mundo, e não só na configuração do desenvolvedor.

## 0.17.0 — 2026-11-28

### English
- **Trakt support:** TV shows and movies can now go to Trakt (alongside MyAnimeList for anime and manga), with full details, scores and seasons.
- **Guided setup in steps:** Connect, Sites, Sync and Finish, each with a short explanation, so a first-time user is never lost.
- **Bring your history:** import what you already watched on Netflix and Prime Video (including Netflix ratings), with a daily automatic sync option.
- **Sync between services:** copy history, ratings and list status from one account to the others, only what is missing.
- **Site detection and catalog:** a catalog of anime and streaming sites you can turn on one by one, with permission asked per site, and an offer to add a site with a video player that WatchTrail doesn't know yet.
- Hundreds of new interface texts in English and Brazilian Portuguese, plus automated tests for matching, Trakt and Netflix.

### Português
- **Suporte ao Trakt:** séries e filmes agora podem ir para o Trakt (junto com o MyAnimeList para animes e mangás), com ficha completa, notas e temporadas.
- **Configuração guiada em etapas:** Conectar, Sites, Sincronizar e Concluir, cada uma com uma explicação curta, para quem usa pela primeira vez nunca ficar perdido.
- **Traga seu histórico:** importe o que você já assistiu na Netflix e no Prime Video (inclusive as notas da Netflix), com opção de sincronização automática diária.
- **Sincronização entre serviços:** copie histórico, notas e status das listas de uma conta para as outras, só o que falta.
- **Detecção e catálogo de sites:** um catálogo de sites de anime e streaming que você liga um a um, com permissão pedida por site, e a oferta de adicionar um site com player de vídeo que o WatchTrail ainda não conhece.
- Centenas de textos novos da interface em inglês e português do Brasil, além de testes automatizados de correspondência, Trakt e Netflix.

## 0.13.2 — 2026-11-16

### English
- **Pick up where you left off:** when you reopen an episode, WatchTrail offers to jump back to the point you stopped ("You stopped at 12:40 in this episode"), or to start over. In manga and long pages it scrolls back to where you were and shows the percentage.
- **Clearer sign-in errors:** if the login page can't open, you are told the exact Redirect URL to register in your app, instead of a generic failure.
- More reliable detection of the title and episode in the page and in embedded players.

### Português
- **Continue de onde parou:** ao reabrir um episódio, o WatchTrail oferece voltar ao ponto em que você parou ("Você parou em 12:40 neste episódio") ou começar do início. Em mangás e páginas longas, ele rola de volta para onde você estava e mostra a porcentagem.
- **Erros de login mais claros:** se a página de login não abrir, você é avisado da Redirect URL exata para cadastrar no seu app, em vez de uma falha genérica.
- Detecção mais confiável do título e do episódio na página e nos players incorporados.

## 0.13.1 — 2026-11-11

### English
- **"Hide caught up":** one tap hides the works where you have already seen everything that is out, so you see only what is left to watch. When nothing is left, you get "You're all caught up!".
- Polished the popup layout and details screen.

### Português
- **"Ocultar em dia":** um toque esconde as obras em que você já viu tudo o que saiu, para você ver só o que falta assistir. Quando não resta nada, aparece "Você está em dia com tudo aqui!".
- Acabamento no layout do popup e da tela de detalhes.

## 0.13.0 — 2026-11-10

### English
- **Sequels and related works:** each title's details now show its sequence (prequel, sequel, side story, spin-off, alternative version…) and related works, plus "People who watched this also liked", so you can jump straight to what comes next.
- A "Support WatchTrail" button for those who want to chip in (the extension stays free and ad-free).
- Details are also available for titles coming from Simkl.

### Português
- **Sequência e relacionados:** a ficha de cada obra agora mostra a sequência (anterior, continuação, história paralela, spin-off, versão alternativa…) e as obras relacionadas, além de "Quem viu também curtiu", para você ir direto ao que vem depois.
- Botão "Apoie o WatchTrail" para quem quiser contribuir (a extensão continua grátis e sem anúncios).
- A ficha também funciona para obras vindas do Simkl.
