<p align="center"><img src="logo.svg" alt="99toons" height="72"></p>

# 99toons

Leitor de manhwa, mangá e webtoon. Rápido, em **pt-BR · en · es**, com nota de 1 a 99, nota por capítulo, modo de leitura infinito, seguir obras e notificações de capítulo novo.

| Repositório | O que é |
|---|---|
| [`front`](https://github.com/99Toons/front) | Site: Next.js (leitor, catálogo, biblioteca, perfil) |
| [`api`](https://github.com/99Toons/api) | Back-end em Go: catálogo, leitor, contas (com 2FA) e ingestão de obras (Obras v1) com armazenamento em R2 |
| [`admin`](https://github.com/99Toons/admin) | Painel administrativo: usuários, obras, denúncias e avisos |

## No ar

- Site: <https://99toons.dotzn.sbs>
- Painel admin: <https://admin-99toons.dotzn.sbs>
- API: <https://toons-api.dotzn.sbs>

Front e admin são Next.js e falam com a API pelo proxy `/api` e `/media` (`API_ORIGIN`). Cada repo tem seu `Dockerfile`.
