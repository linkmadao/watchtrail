# WatchTrail — Privacy Policy / Política de Privacidade

_Last updated / Última atualização: 2026-11-10_

## English

WatchTrail is a browser extension that records what you watch and read in **your own** MyAnimeList and Simkl accounts. It has no servers of its own and does not collect analytics.

**What the extension reads**
- On sites you have turned on (official streaming platforms are on by default; other sites only after you enable them), it reads the page address, the page title/heading and the progress of the video player, only to identify the title and episode you are watching.
- On those sites' listing pages it reads the episode links shown on screen, to mark which ones you have already watched.

**What is stored, and where**
Everything is stored locally in your browser (`chrome.storage.local`): your settings, the sign-in tokens for MyAnimeList/Simkl, a cached copy of your lists, the links between site titles and service entries, your recent activity and any sites you added. Nothing is sent to the developer.

**What is sent, and to whom**
Data is sent only to the services needed for the feature you use, directly from your browser:
- **MyAnimeList** (api.myanimelist.net): searches and updates to your anime/manga list.
- **Simkl** (api.simkl.com): searches and updates to your TV/movie history and lists.
- **AniList** (graphql.anilist.co): public look-ups by MyAnimeList ID (release counts, season order). No account data.
- **TMDB** (api.themoviedb.org): title IDs and search terms, to show titles, synopses and episode names in Portuguese. Used only when the extension language is Portuguese.
- The sites you use: when you click "Continue on site", the extension may request that page to check it exists.

Signing in happens on the official MyAnimeList or Simkl page (OAuth); WatchTrail never sees your password. Each service handles your data under its own privacy policy.

**Not done:** no selling or sharing of data, no advertising, no tracking across sites, no remote code.

**Your control:** turn any site off in Options → Sites; disconnect services in Options; clear your activity and title links in Options → Data; uninstalling the extension removes all stored data.

**Contact:** https://github.com/linkmadao/watchtrail/issues

## Português (Brasil)

O WatchTrail é uma extensão de navegador que registra o que você assiste e lê nas **suas próprias** contas do MyAnimeList e do Simkl. Ela não tem servidores próprios e não coleta estatísticas de uso.

**O que a extensão lê**
- Nos sites que você deixou ligados (as plataformas oficiais vêm ligadas; os demais só depois que você ativar), ela lê o endereço da página, o título/cabeçalho e o progresso do player de vídeo, apenas para identificar a obra e o episódio.
- Nas páginas de lista desses sites, lê os links de episódios na tela para marcar os que você já viu.

**O que fica guardado, e onde**
Tudo fica no seu navegador (`chrome.storage.local`): configurações, os tokens de login do MyAnimeList/Simkl, uma cópia das suas listas, os vínculos entre obras dos sites e dos serviços, a atividade recente e os sites que você adicionou. Nada é enviado ao desenvolvedor.

**O que é enviado, e para quem**
Só para os serviços necessários ao recurso que você usa, direto do seu navegador:
- **MyAnimeList**: buscas e atualizações da sua lista de animes/mangás.
- **Simkl**: buscas e atualizações do seu histórico e listas de séries/filmes.
- **AniList**: consultas públicas pelo ID do MyAnimeList (episódios lançados, ordem das temporadas). Sem dados da conta.
- **TMDB**: IDs e termos de busca, para mostrar títulos, sinopses e nomes de episódios em português. Só quando a extensão está em português.
- Os sites que você usa: ao clicar em "Continuar no site", a extensão pode consultar a página para ver se ela existe.

O login é feito na página oficial do MyAnimeList ou do Simkl (OAuth); o WatchTrail nunca vê sua senha. Cada serviço trata seus dados conforme a própria política de privacidade.

**O que não é feito:** venda ou compartilhamento de dados, anúncios, rastreamento entre sites, código remoto.

**Seu controle:** desligue qualquer site em Opções → Sites; desconecte os serviços nas Opções; apague a atividade e os vínculos de obras em Opções → Dados; desinstalar a extensão remove todos os dados guardados.

**Contato:** https://github.com/linkmadao/watchtrail/issues
