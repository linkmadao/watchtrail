# WatchTrail — Privacy Policy / Política de Privacidade

_Last updated / Última atualização: 2026-11-28_

## English

WatchTrail is a browser extension that records what you watch and read in **your own** MyAnimeList, Simkl and Trakt accounts. It has no servers of its own and does not collect analytics.

WatchTrail uses Trakt but is not endorsed or certified by Trakt. This product uses the TMDB API but is not endorsed or certified by TMDB.

**What the extension reads**
- On sites you have turned on (official streaming platforms are on by default; other sites only after you enable them), it reads the page address, the page title/heading and the progress of the video player, only to identify the title and episode you are watching.
- On those sites' listing pages it reads the episode links shown on screen, to mark which ones you have already watched.
- When you ask it to import your history, it reads your own viewing history and ratings pages on Netflix or Prime Video (in a background tab, using the session you are already signed in with) or the CSV file you export from Netflix. It reads titles, dates and ratings, only to record them in your lists.
- If you turn on "Suggest adding unknown sites", it checks whether the page you are on contains a video player. Nothing is sent anywhere for this check; the only thing kept is the list of sites you told it never to ask about again.

**What is stored, and where**
Everything is stored locally in your browser (`chrome.storage.local`): your settings, the sign-in tokens for MyAnimeList, Simkl and Trakt, a cached copy of your lists, the links between site titles and service entries (including their TMDB, MyAnimeList, Simkl and Trakt IDs), your recent activity, the state of your syncs (including writes waiting for a service to accept requests again) and any sites you added. Nothing is sent to the developer.

**What is sent, and to whom**
Data is sent only to the services needed for the feature you use, directly from your browser:
- **MyAnimeList** (api.myanimelist.net): searches and updates to your anime/manga list.
- **Simkl** (api.simkl.com): searches and updates to your TV/movie/anime history, ratings and lists.
- **Trakt** (api.trakt.tv, auth.trakt.tv): searches and updates to your TV/movie history, ratings and lists.
- **TMDB** (api.themoviedb.org): titles and search terms, to identify each work and to show titles, synopses and episode names in your language.
- **AniList** (graphql.anilist.co): public look-ups by MyAnimeList ID (release counts, season order). No account data.
- The sites you use: when you click "Continue on site" or "Search this title on the site", the extension may request that page to check it exists or how it wants the search written.

When you copy data between your services, the extension reads it from one of your accounts and writes it to the others; it never passes through any other server.

Signing in happens on the official MyAnimeList, Simkl or Trakt page (OAuth); WatchTrail never sees your password. Each service handles your data under its own privacy policy.

**Not done:** no selling or sharing of data, no advertising, no tracking across sites, no remote code.

**Your control:** turn any site off in Options → Sites; disconnect services in Options; clear your activity and title links in Options → Concluir → More options; uninstalling the extension removes all stored data.

**Contact:** https://github.com/linkmadao/watchtrail/issues

## Português (Brasil)

O WatchTrail é uma extensão de navegador que registra o que você assiste e lê nas **suas próprias** contas do MyAnimeList, do Simkl e do Trakt. Ela não tem servidores próprios e não coleta estatísticas de uso.

O WatchTrail usa o Trakt, mas não é endossado nem certificado pelo Trakt. Este produto usa a API do TMDB, mas não é endossado nem certificado pelo TMDB.

**O que a extensão lê**
- Nos sites que você deixou ligados (as plataformas oficiais vêm ligadas; os demais só depois que você ativar), ela lê o endereço da página, o título/cabeçalho e o progresso do player de vídeo, apenas para identificar a obra e o episódio.
- Nas páginas de lista desses sites, lê os links de episódios na tela para marcar os que você já viu.
- Quando você pede para importar seu histórico, ela lê as páginas do seu próprio histórico de visualização e das suas avaliações na Netflix ou no Prime Video (em uma aba em segundo plano, usando a sessão em que você já está logado) ou o arquivo CSV que você exporta da Netflix. Lê títulos, datas e avaliações, só para registrá-los nas suas listas.
- Se você ligar "Sugerir cadastrar sites desconhecidos", ela confere se a página em que você está tem um player de vídeo. Nada é enviado para lugar nenhum nessa conferência; o único registro guardado é a lista de sites sobre os quais você pediu para nunca perguntar de novo.

**O que fica guardado, e onde**
Tudo fica no seu navegador (`chrome.storage.local`): configurações, os tokens de login do MyAnimeList, do Simkl e do Trakt, uma cópia das suas listas, os vínculos entre obras dos sites e dos serviços (incluindo os IDs do TMDB, MyAnimeList, Simkl e Trakt), a atividade recente, o estado das sincronizações (inclusive o que está esperando um serviço voltar a aceitar requisições) e os sites que você adicionou. Nada é enviado ao desenvolvedor.

**O que é enviado, e para quem**
Só para os serviços necessários ao recurso que você usa, direto do seu navegador:
- **MyAnimeList** (api.myanimelist.net): buscas e atualizações da sua lista de animes/mangás.
- **Simkl** (api.simkl.com): buscas e atualizações do seu histórico, notas e listas de séries/filmes/animes.
- **Trakt** (api.trakt.tv, auth.trakt.tv): buscas e atualizações do seu histórico, notas e listas de séries/filmes.
- **TMDB** (api.themoviedb.org): títulos e termos de busca, para identificar cada obra e mostrar títulos, sinopses e nomes de episódios no seu idioma.
- **AniList** (graphql.anilist.co): consultas públicas pelo ID do MyAnimeList (episódios lançados, ordem das temporadas). Sem dados da conta.
- Os sites que você usa: ao clicar em "Continuar no site" ou "Buscar este título no site", a extensão pode consultar a página para ver se ela existe ou como o site quer a busca escrita.

Ao copiar dados entre seus serviços, a extensão lê de uma das suas contas e grava nas outras; nada passa por outro servidor.

O login é feito na página oficial do MyAnimeList, do Simkl ou do Trakt (OAuth); o WatchTrail nunca vê sua senha. Cada serviço trata seus dados conforme a própria política de privacidade.

**O que não é feito:** venda ou compartilhamento de dados, anúncios, rastreamento entre sites, código remoto.

**Seu controle:** desligue qualquer site em Opções → Sites; desconecte os serviços nas Opções; apague a atividade e os vínculos de obras em Opções → Concluir → Mais opções; desinstalar a extensão remove todos os dados guardados.

**Contato:** https://github.com/linkmadao/watchtrail/issues
