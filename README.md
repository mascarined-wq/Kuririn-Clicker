# Cabeça Clicker (Android)

Projeto Android com o jogo dentro de uma WebView (`app/src/main/assets/index.html`).

## Gerar o APK sem Android Studio (GitHub Actions)
1. Crie um repositório no GitHub e envie o conteúdo desta pasta.
2. Abra a aba **Actions**, escolha **Build APK** e clique em **Run workflow**.
3. Quando terminar, baixe **cabeca-clicker-apk** em *Artifacts*. Dentro do zip está o `app-debug.apk`.

## Gerar o APK no Android Studio
1. File > Open e escolha esta pasta.
2. Espere o Gradle sincronizar.
3. Build > Build APK(s). O arquivo fica em `app/build/outputs/apk/debug/app-debug.apk`.

## Instalar no celular
Copie o `.apk` para o celular, abra e permita "instalar apps desconhecidos" quando o Android pedir.
