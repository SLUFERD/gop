# Guerra do Paraguai — Jogo de Estratégia por Turnos

Jogo de estratégia por turnos, de autoria original, ambientado na Guerra do
Paraguai (1864–1870). Dois jogadores revezam o mesmo celular: um controla o
Paraguai, o outro a Tríplice Aliança.

## Gerar o APK

O workflow em `.github/workflows/build-apk.yml` gera o APK com GitHub Actions.
Faça um push para `main` ou execute o workflow manualmente em **Actions**.
Ao terminar, baixe o artefato `guerra-do-paraguai-apk`, que contém o APK.

## Estrutura esperada

- `www/index.html` — jogo completo em HTML/CSS/JavaScript.
- `android/` — projeto Android gerado pelo Capacitor.
- `.github/workflows/build-apk.yml` — automação de compilação.