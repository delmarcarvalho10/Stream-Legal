# Stream Legal Android

Player Android para reproduzir URLs HTTPS autorizadas em HLS (`.m3u8`), DASH (`.mpd`) e MP4.

## Uso permitido

Use somente transmissões e arquivos para os quais você tenha autorização. O projeto não contém listas de canais, credenciais, desbloqueio de DRM, captura de conteúdo ou mecanismos para acessar serviços pagos sem permissão.

## Gerar o APK no Android Studio

1. Instale o Android Studio.
2. Abra a pasta `StreamLegalAndroid`.
3. Aguarde a sincronização do Gradle.
4. Vá em **Build > Build APK(s)**.
5. O arquivo será criado normalmente em `app/build/outputs/apk/debug/app-debug.apk`.

## Instalar no celular

Transfira o APK ao aparelho, permita instalação de apps desconhecidos para o gerenciador de arquivos e abra o APK. Para testes por USB, também é possível usar `adb install app-debug.apk`.

## Segurança

O app aceita apenas URLs HTTPS. Serviços protegidos por DRM, autenticação própria ou cookies podem exigir integração oficial com a API/SDK do provedor.

## Gerar o APK pelo GitHub Actions

1. Crie um repositório no GitHub.
2. Envie todos os arquivos desta pasta para a raiz do repositório.
3. Abra a aba **Actions**.
4. Escolha **Gerar APK Android** e toque em **Run workflow**.
5. Quando terminar, abra a execução e baixe o artefato **StreamLegal-APK**.
6. Extraia o ZIP baixado e instale `app-debug.apk` no Android.
