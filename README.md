# Site de Dione Barros

Landing page estática, sem etapa de build, publicada pelo GitHub Pages.

## Publicação

1. Envie a branch `main` deste repositório para `origin` no GitHub.
2. Em **Settings → Pages → Build and deployment**, selecione **GitHub Actions** como origem.
3. Configure no provedor DNS do domínio:
   - `A` para `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153` e `185.199.111.153`.
   - `AAAA` para `@`: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153` e `2606:50c0:8003::153`.
   - `CNAME` para `www`: `claudiosecco.github.io`.
4. Em **Settings → Pages → Custom domain**, configure `dionebarros.com.br` e habilite **Enforce HTTPS** quando a emissão do certificado estiver concluída.

O workflow publica automaticamente a cada push para `main`. Como a publicação usa GitHub Actions, configure o domínio também em **Settings → Pages**; nesse modo o Pages ignora o arquivo `CNAME`, que fica no projeto como referência do domínio pretendido.

## Conteúdo

- `index.html` e `styles.css`: página e estilos responsivos.
- `imagens/`: fotografia, capa do EP e logo usados pela página.
- `documentos/`: portfólio e apresentação de projetos disponíveis para download/visualização.

As fontes DM Serif Display e Poppins são carregadas do Google Fonts; se o serviço estiver indisponível, a página usa fontes locais de sistema como alternativa.
