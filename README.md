# Black Barber White — site

Site de uma página da barbearia Black Barber White. HTML, CSS e JavaScript puros, sem build.

## Como editar

Todos os dados ficam no bloco `DADOS` no fim do `index.html`:

- `WHATSAPP` e `MSG`: número e mensagem do botão de agendar
- `servicos`: nome, descrição e preço de cada serviço
- `fotos`: título e caminho de cada foto da galeria (ex.: `fotos/degrade.jpg`)
- `horario`: horário de cada dia (`null` = fechado)

Endereço e link do Instagram estão direto no HTML (seções `#local` e `#cortes`).

Coloque as fotos na pasta `fotos/`, de preferência em WebP ou JPG com até ~300 KB cada.

## Publicar

Cloudflare Pages ou Netlify → conectar este repositório → build command vazio, output directory `/`.
