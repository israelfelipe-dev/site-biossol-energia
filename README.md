# Site Biossol Energia

Site estático (HTML, CSS e JS num único `index.html`), sem etapa de build, publicado pelo GitHub na Vercel.

## Estrutura

```
index.html      página inteira, com CSS e JS embutidos
img/            fotos (versões 800 e 1600px) e logo
fonts/          Bricolage Grotesque e IBM Plex Sans (woff2, só latin)
vendor/         GSAP 3.12.5 + ScrollTrigger (versões fixas, servidas pelo próprio site)
favicon.svg     o sol no horizonte, nas cores da marca
vercel.json     cleanUrls e cache longo para img, fonts e vendor
```

## Rodar localmente (Windows, sem instalar nada)

```
powershell -ExecutionPolicy Bypass -File .\serve.ps1
```

Abra `http://localhost:5173`.

- `?lento=4` mostra a abertura 4x mais devagar (só para revisão).
- `teste-celular.html` mostra o site em 360x740 e 390x844 lado a lado.

Os dois arquivos de teste (`serve.ps1` e `teste-celular.html`) não vão para o repositório.

## Publicar

Cada push na branch `main` publica sozinho na Vercel (Framework Preset: Other, Build Command vazio, Output Directory `./`).

## Trocar as fotos

As fotos tratadas entram em `fotos-escolhidas/` com o mesmo nome da tabela do `BRIEFING.md`. Depois é só gerar as versões de 800 e 1600px em `img/` com o mesmo prefixo (ex.: `04-residencias-800.webp`).

## WhatsApp e medição

- O plano da Vercel é Hobby, que não tem eventos personalizados. Por isso cada botão leva a uma página curta em `wa/` (`/wa/hero`, `/wa/final` etc.). Ela registra a visita no Web Analytics e abre o WhatsApp com a mensagem pronta.
- Para ver os cliques: Vercel > projeto > Analytics > Pages, filtrando por `/wa/`. Cada caminho é uma origem: hero, cabecalho, menu, flutuante, manutencao, investimento, duvidas, final, rodape.
- Número e mensagens ficam nas próprias páginas `wa/*.html`.
