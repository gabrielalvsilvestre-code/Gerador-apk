# Gerador de APK (Android)

Cada vez que você salva o `www/index.html` aqui no GitHub, ele compila sozinho um APK.

## Configuração (uma vez só)
1. Crie conta grátis em github.com e um repositório novo (ex.: `gerador-apk`).
2. Suba todos os arquivos desta pasta, **incluindo** `.github/workflows/build-apk.yml`
   (no computador: Add file > Upload files. No celular: Add file > Create new file,
   digite `.github/workflows/build-apk.yml` como nome e cole o conteúdo).
3. Pronto. O primeiro build já começa sozinho.

## Gerar o APK de um app novo
1. No GitHub, abra `www/index.html` > lápis (editar) > apague tudo e cole o código HTML do app.
2. (Opcional) Em `capacitor.config.json`, troque `appName` (nome embaixo do ícone)
   e `appId` (um id único por app, ex.: `com.meusapps.jogoslime`).
   Apps com `appId` diferentes se instalam lado a lado; com o mesmo `appId` um substitui o outro.
3. Clique em **Commit changes**.
4. Aba **Actions** > clique na execução mais recente (leva uns 3 a 5 minutos) >
   no fim da página, em **Artifacts**, baixe `app-apk` (vem num .zip).
5. Extraia o .zip, abra o `app-debug.apk` no celular e instale
   (o Android vai pedir para permitir instalar de fontes desconhecidas).

## Observações
- O app funciona offline; os dados ficam salvos só no aparelho.
- Dá para usar um app por repositório, ou trocar o `index.html` quando quiser outro APK.
- O APK é de teste (debug): serve para instalar no seu celular, não para a Play Store.
