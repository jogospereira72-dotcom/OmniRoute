# Gerar o APK Android

O projeto está preparado com o perfil EAS `preview`, que gera um APK instalável para Android. O perfil `production` gera um AAB para publicação na Google Play.

## Opção recomendada: Expo/EAS

Na pasta `mobile`, instale e use o EAS CLI com uma conta Expo:

```bash
npm install
npx eas login
npx eas build:configure
npx eas build --platform android --profile preview
```

No fim da build, o EAS fornece um URL para descarregar o `.apk`. Transfira o ficheiro para o telefone, permita a instalação de aplicações dessa origem quando solicitado e instale-o.

O APK liga-se a uma instância OmniRoute que já esteja a correr. No primeiro arranque, introduza o URL do servidor e a chave da API. Num telefone físico, `localhost` aponta para o próprio telefone; para um OmniRoute noutro computador, use o IP da rede local, como `http://192.168.1.20:20128`, ou um URL HTTPS remoto.

## Limitação deste ambiente

O checkout de desenvolvimento não contém Android SDK nem Gradle, por isso o artefacto binário não é compilado dentro deste sandbox. O código, o identificador Android e o perfil de APK estão prontos; a compilação EAS é o passo que cria o ficheiro instalável.
