# Landroid

Versão independente do Landroid extraída do módulo CinnamonBun do Android Easter Eggs. O jogo abre pelo launcher com o pacote `com.dede.android_eggs`.

- Android mínimo: Android 14 (API 34)
- SDK de compilação: Android 17 (API 37)
- SDK alvo: 34

Com JDK 21, Gradle 9.7.1, Android SDK Platform 37 e Build Tools 36.0.0 instalados, execute na raiz do projeto:

```sh
gradle :app:assembleDebug
```

O APK de depuração é gerado em `app/build/outputs/apk/debug/app-debug.apk`. O Gradle usa Google Maven e Maven Central para resolver as dependências.

Fonte original: https://github.com/hushenghao/AndroidEasterEggs/tree/8cb238369fbaadfa5d585adcd9fcd381d605d6ad/eggs/CinnamonBun

O botão AUTO alterna o piloto automático. O app usa as notificações de voo com permissão do usuário e preserva os requisitos de API das notificações promovidas e de progresso.

O filtro `com.android.internal.category.PLATLOGO` permite que o sistema encontre o jogo após segurar o logo do Easter Egg. A seleção entre atividades disponíveis depende do Android do aparelho.

O serviço `DreamUniverse` é habilitado na instalação e registra o Landroid como protetor de tela com piloto automático.
