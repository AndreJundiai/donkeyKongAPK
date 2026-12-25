# Tuco & Pipa: Apuros na Selva

Jogo de plataforma 2D **original** para Android, com dois irmãos pandas-vermelhos que
trabalham em dupla. Tudo (personagens, arte, fases e músicas) foi criado do zero:
os gráficos são desenhados em código (canvas) e o som é sintetizado com WebAudio.

## Como jogar
| Ação | Celular | Teclado |
|---|---|---|
| Andar | ◀ ▶ | ← → / A D |
| Pular (segure para pular mais alto) | PULO | Espaço / Z |
| Rolar (ataque; pule durante a rolagem para ir mais longe) | ROLA | X / Shift |
| Trocar de personagem | TROCA | C |
| Pausa | ❚❚ | Esc / P |

* **Tuco** é mais forte: rolando, quebra blocos rachados e derrota ouriços espinhosos.
* **Pipa** é mais ágil: pula mais alto e plana segurando PULO.
* Se levar dano, o parceiro foge. Abra uma **caixa com rosto de panda** ou alcance um
  **ponto salvo** para trazê-lo de volta. Sozinho, mais um dano custa uma vida.
* 100 frutas valem uma vida extra. Cada fase tem **3 bolotas douradas** escondidas.

## Baixar o APK
O APK pronto está em [`apk/TucoPipa.apk`](apk/TucoPipa.apk). Copie para o celular e instale
(ative "instalar apps desconhecidos"). Requer Android 5.0 ou superior.

## Compilar o APK
O GitHub Actions (`.github/workflows/build-apk.yml`) compila o APK a cada push. Baixe-o
na aba **Actions → Build APK → Artifacts**.

Localmente (com o Android SDK instalado e `ANDROID_HOME` configurado):

```bash
./gradlew assembleRelease
```

O APK sai em `app/build/outputs/apk/release/app-release.apk`. Ele vem assinado com a chave
de debug, então dá para instalar direto no celular (ative "instalar apps desconhecidos").
Para publicar na Play Store, configure sua própria keystore.

Para testar no navegador, basta abrir `app/src/main/assets/index.html`.
