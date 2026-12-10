# Infinity Store - Instalador PS4 (mirror não oficial)

Página para **baixar e instalar o PKG pelo próprio PS4**, usando o navegador do console com o **GoldHEN** carregado.

**Créditos totais à Infinity Store.**
Site oficial: https://home.orbis37.shop

- Pacote: `Infinitykkj-STORE-0_0_13-PS4-Beta-PKG.pkg` (versão 0.0.13 Beta, ~83 MB)
- SHA-256: `253152b3cf9020e2e04d276663eb0b3bfb664a989211c2a247adbdeb32559d54`

## Como publicar no GitHub

1. Crie um repositório público (ex.: `infinity-ps4`).
2. Envie para a raiz do repositório:
   - `index.html`
   - `README.md`
   - `Infinitykkj-STORE-0_0_13-PS4-Beta-PKG.pkg` (83 MB, abaixo do limite de 100 MB do GitHub. Não use Git LFS, o Pages não serve arquivos LFS).
3. Vá em **Settings > Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Aguarde 1 a 2 minutos. O site ficará em `https://SEU_USUARIO.github.io/NOME_DO_REPO/`.

O `index.html` detecta sozinho o usuário e o repositório e monta dois links do PKG (Pages e `raw.githubusercontent.com`). Se usar outra branch ou domínio próprio, edite as variáveis no topo do script (`BRANCH`, `GITHUB_USER`, `GITHUB_REPO`).

## Como usar no PS4

1. Carregue o GoldHEN.
2. Abra o navegador e acesse a URL do seu GitHub Pages.
3. Toque em **Instalar** e acompanhe em Notificações / Downloads.

Se não funcionar, use o botão **Tentar outro método** (alterna entre links e endereços `127.0.0.1` / `localhost`).

## Se o GitHub Pages não funcionar no seu firmware

O GitHub Pages só serve HTTPS. Alguns firmwares/navegadores antigos do PS4 bloqueiam o pedido de uma página HTTPS para `http://127.0.0.1:12800`, ou o instalador do PS4 falha ao baixar por HTTPS. Alternativas:

- Servir a página e o PKG por **HTTP** na rede local: `python -m http.server 8000` na pasta e abrir `http://IP_DO_PC:8000` no PS4.
- Usar o link direto exibido na página em outro instalador (por exemplo, enviando do PC para o Remote Package Installer).
