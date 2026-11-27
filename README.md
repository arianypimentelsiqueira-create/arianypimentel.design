# Portfólio · Ariany Pimentel

Site 100% estático (HTML, CSS e JavaScript). Não precisa de servidor, banco de dados nem etapa de build, e funciona direto no GitHub Pages gratuito.

## O que tem na pasta

```
index.html            página principal (precisa ficar na raiz)
404.html              página de erro (leva de volta ao início)
.nojekyll             avisa ao GitHub Pages para publicar os arquivos como estão
css/styles.css        estilos
js/main.js            conteúdo (projetos, textos, categorias) e navegação
js/edits.js           ajustes visuais opcionais
images/               capas, mockups, logos e fotos de todos os projetos
assets/               currículo em PDF e favicon
```

Todos os caminhos são **relativos** (por exemplo `images/capa-feira-2025.jpg`), então o site funciona tanto em `usuario.github.io` quanto em `usuario.github.io/nome-do-repositorio/`. A navegação usa endereços com `#` (`#/projetos`, `#/p/nome-do-projeto`), por isso atualizar a página ou compartilhar o link de um projeto funciona sem configuração extra.

## Como publicar no GitHub Pages (passo a passo)

1. Crie uma conta em https://github.com, se ainda não tiver.
2. Clique em **New repository**. Dê um nome (por exemplo `portfolio`), deixe **Public** e crie.
   - Para o endereço mais curto `https://SEU-USUARIO.github.io/`, nomeie o repositório exatamente `SEU-USUARIO.github.io`.
3. Extraia este ZIP no computador. Dentro da pasta extraída, o `index.html` deve aparecer logo na primeira tela.
4. No repositório, clique em **Add file → Upload files**. Selecione **todo o conteúdo** da pasta extraída (inclusive as pastas `css`, `js`, `images`, `assets` e o arquivo oculto `.nojekyll`) e arraste para a página. Aguarde o envio e clique em **Commit changes**.
   - Se o navegador não deixar enviar tudo de uma vez, envie em partes (por exemplo, `images` separadamente). O limite é de 100 arquivos por envio pelo navegador, e esta pasta tem cerca de 80.
   - Alternativa com Git: `git init`, `git add .`, `git commit -m "Portfólio"`, `git branch -M main`, `git remote add origin URL-DO-REPOSITORIO`, `git push -u origin main`.
5. Vá em **Settings → Pages**. Em **Build and deployment**, escolha **Deploy from a branch**, selecione a branch **main** e a pasta **/ (root)**, e clique em **Save**.
6. Aguarde de 1 a 3 minutos. O endereço aparece no topo da página de Pages:
   - `https://SEU-USUARIO.github.io/` (repositório com o nome especial), ou
   - `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Testar no seu computador antes de publicar

Dê dois cliques em `index.html`, ou, para simular a hospedagem, abra um terminal nesta pasta e rode `python3 -m http.server 8000`, depois acesse http://localhost:8000.

## Como editar depois

- **Textos, projetos, categorias, links e logos:** bloco `CONTEÚDO EDITÁVEL` no início de `js/main.js`.
- **Trocar uma imagem:** substitua o arquivo em `images/` mantendo o mesmo nome.
- **Novo projeto:** adicione a imagem em `images/` e um novo item na lista `P` de `js/main.js`, copiando um projeto existente como modelo.
- **Estilo (cores, espaçamentos, botões):** os tokens de cor e raio ficam no bloco `REDESIGN MINIMALISTA` no fim de `css/styles.css`.
- Depois de editar, envie os arquivos alterados ao repositório (Add file → Upload files, sobrescrevendo). A atualização leva alguns minutos.

## Fontes e conexão

As fontes **Syne** (títulos) e **Inter** (textos) são carregadas do Google Fonts pelo `index.html`. É gratuito e funciona no GitHub Pages; sem internet o site usa uma fonte do sistema no lugar, sem quebrar o layout. O restante (imagens, estilos, scripts, PDF) vem do próprio repositório.

## Domínio próprio (opcional)

Em **Settings → Pages → Custom domain**, informe o domínio e configure o DNS conforme as instruções do GitHub.

## Contato e links do site

E-mail, LinkedIn, Instagram e WhatsApp estão em `js/main.js` e no rodapé do `index.html`.
