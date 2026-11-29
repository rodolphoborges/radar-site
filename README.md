# Radar de Integridade Assistencial · site público

Site do projeto publicado pelo GitHub Pages (branch `main`, pasta raiz) no domínio próprio.

## Endereços

| Endereço | O que é |
|---|---|
| https://radarintegridade.com/ | Site do pitch (Projeto Transforma · Lean Six Sigma · Inovação). É o destino do QR code "Conheça o projeto" da apresentação. |
| https://radarintegridade.com/dashboard/ | Protótipo do Radar, aberto com a base de demonstração fictícia. |
| https://apresentacao.radarintegridade.com/ | Apresentação à banca, protegida por senha (repositório [`transforma`](https://github.com/rodolphoborges/transforma)). |

`www.radarintegridade.com` e o endereço antigo `rodolphoborges.github.io/radar-site/` redirecionam para `https://radarintegridade.com/`.

## Domínio

- O arquivo `CNAME` (com `radarintegridade.com`) liga este repositório ao domínio. **Não apague**: sem ele o site volta para o endereço do GitHub.
- O domínio está registrado na GoDaddy. DNS em uso:

| Tipo | Nome | Valor |
|---|---|---|
| A | @ | 185.199.108.153 · 185.199.109.153 · 185.199.110.153 · 185.199.111.153 |
| AAAA | @ | 2606:50c0:8000::153 · 2606:50c0:8001::153 · 2606:50c0:8002::153 · 2606:50c0:8003::153 |
| CNAME | www | rodolphoborges.github.io |
| CNAME | apresentacao | rodolphoborges.github.io |
| TXT | _github-pages-challenge-rodolphoborges | verificação do domínio na conta do GitHub |

- HTTPS é forçado em Settings → Pages ("Enforce HTTPS"). O certificado é renovado pelo GitHub automaticamente.

## Atualização

Este repositório é a versão em produção do site: edite aqui e faça commit; o Pages publica em cerca de 1 minuto.

A pasta `site-pitch/` do projeto `transproject` é a origem histórica do site, mas está **desatualizada** em relação a este repositório (textos, imagens e o nome "Lean Six Sigma" foram corrigidos aqui). Não copie aquela pasta por cima desta sem comparar antes.

## Material de entrega (`/download/`)

https://radarintegridade.com/download/ entrega a apresentação para arquivo, protegida pela mesma senha da apresentação:

- `download/files/*.bin`: arquivos cifrados (AES-256-GCM, PBKDF2-SHA-256 com 600.000 iterações, formato `RDR1`, o mesmo do `payload.bin`). São abertos no navegador; a senha não sai do computador. `check.bin` valida a senha antes de baixar.
- Formatos: HTML offline completo (arquivo oficial, sem a chave do Radar Live), PPTX (slides em imagem, vídeos embutidos, notas), PDF (slides, páginas dos vídeos com a narração, notas) e os três vídeos em MP4.
- `download/files/manifest.json` lista nome, tipo e tamanho de cada arquivo.

Para atualizar, gere os arquivos de novo, cifre com a mesma senha e substitua os `.bin` e o `manifest.json`. Nunca envie as versões abertas para este repositório público.
