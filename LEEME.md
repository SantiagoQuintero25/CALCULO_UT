# UT Calculadora (Android + iOS)

App nativa hecha con Capacitor. El código de la calculadora está en `www/index.html`.
Antes de compilar, cambia `appId` en `capacitor.config.json` por el tuyo (ej. `com.miempresa.utcalculadora`).

## Android (APK) sin instalar nada: GitHub Actions
1. Crea un repositorio en github.com y sube el contenido de esta carpeta.
2. Entra a la pestaña **Actions** → **Compilar APK** → **Run workflow**.
3. Al terminar (3-5 min), descarga **UT-Calculadora-APK** y descomprime: dentro está `app-debug.apk`.
4. Pásalo al teléfono e instálalo (permite "instalar apps de orígenes desconocidos").

## Android en tu computadora
Requisitos: Node 20, JDK 17, Android Studio.
    npm install
    npx cap add android
    npx cap sync android
    npx cap open android      # en Android Studio: Build > Build APK(s)

## iPhone (IPA)
Apple solo permite compilar en una Mac con Xcode.
    npm install
    npx cap add ios
    npx cap sync ios
    npx cap open ios          # en Xcode: elige tu Team y pulsa Run
- Para probar en tu iPhone: Apple ID gratuito (la app caduca a los 7 días).
- Para distribuirla (TestFlight / App Store): cuenta Apple Developer (99 USD/año).

## Actualizar la calculadora
Edita `www/index.html` y ejecuta `npx cap sync`.
