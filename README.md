# StickerSmash

Aplicación móvil multiplataforma (Android, iOS y Web) construida con **Expo**, **Expo Router** y **TypeScript**, siguiendo el tutorial oficial de Expo (8 capítulos). El usuario elige una foto, le añade un sticker (emoji), lo mueve y lo escala con gestos, y guarda el resultado en la galería (o lo descarga en la web).

## Datos del estudiante

- **Nombres:** Yeilen, Jose y Andy
- **Grupo / Carrera:** Ingenieria Informatica 3er año
- **Asignatura:** Desarrollo Móvil con React Native

## Tecnologías

- Expo SDK 58 · React Native · TypeScript
- Expo Router (rutas basadas en archivos + native tabs)
- Expo UI (botones y bottom sheet nativos en Android/iOS)
- expo-image, expo-image-picker, expo-media-library, expo-symbols
- react-native-gesture-handler y react-native-reanimated (gestos y animaciones)
- react-native-view-shot + html2canvas-pro (captura de la vista)

## Instalación y ejecución

```bash
git clone <URL-DEL-REPOSITORIO>
cd StickerSmash
npm install
npx expo start
```

Después:

- **Móvil:** escanea el QR con **Expo Go** (Android: desde la app; iOS: con la cámara). El móvil y la computadora deben estar en la misma red Wi-Fi.
- **Web:** pulsa `w` en la terminal.
- En un iPhone físico hace falta iniciar sesión con la misma cuenta de Expo en la terminal (`npx expo login`) y en Expo Go.

## Estructura principal

```
src/
├── app/
│   ├── _layout.tsx          # Layout raíz: Stack, GestureHandlerRootView y StatusBar
│   ├── +not-found.tsx       # Pantalla para rutas inexistentes
│   └── (tabs)/
│       ├── _layout.tsx      # Pestañas nativas (Home y About)
│       ├── index.tsx        # Pantalla principal: foto, sticker, guardar
│       └── about.tsx        # Pantalla About
└── components/
    ├── button(.android|.ios).tsx         # Botones principales
    ├── circle-button(.android|.ios).tsx  # Botón circular "+"
    ├── icon-button(.android|.ios).tsx    # Botones Reset y Save
    ├── image-viewer.tsx                  # Muestra la imagen elegida
    ├── emoji-picker.tsx                  # Bottom sheet de stickers
    ├── emoji-list.tsx                    # Cuadrícula de emojis (FlatList)
    └── emoji-sticker.tsx                 # Sticker con gestos (arrastrar y doble toque)
```

## Capítulos del tutorial

| Cap. | Tema | Archivos principales |
|------|------|----------------------|
| 1 | Creación del proyecto | Plantilla `create-expo-app` + `reset-project` |
| 2 | Navegación | `app/_layout.tsx`, `app/(tabs)/_layout.tsx`, `about.tsx`, `+not-found.tsx` |
| 3 | Diseño de pantallas | `button*.tsx`, `image-viewer.tsx`, `(tabs)/index.tsx` |
| 4 | Selector de imágenes | `expo-image-picker` en `(tabs)/index.tsx` |
| 5 | Modal / bottom sheet | `emoji-picker.tsx`, `emoji-list.tsx`, `circle-button*.tsx`, `icon-button*.tsx` |
| 6 | Gestos | `emoji-sticker.tsx`, `GestureHandlerRootView` |
| 7 | Captura y guardado | `react-native-view-shot` + `expo-media-library` en `(tabs)/index.tsx` |
| 8 | Configuración | `StatusBar`, splash screen e icono en `app.json` |

### Durante el desarrollo

- **Archivos por plataforma:** los botones usan componentes nativos de Expo UI en Android (Jetpack Compose) e iOS (SwiftUI), y componentes de React Native en web. Para eso existen `button.android.tsx`, `button.ios.tsx` y `button.tsx`, con las mismas props para que TypeScript los trate igual.
- **Bottom sheet:** `BottomSheet` de Expo UI es una vista nativa, por lo que los componentes de React Native que van dentro se envuelven en `RNHostView`.
- **Gestos:** el sticker usa `usePanGesture` y `useTapGesture` combinados con `useSimultaneousGestures`, y valores compartidos de Reanimated. `clamp()` mantiene el sticker dentro de la imagen, y `pointerEvents: 'none'` evita que el navegador inicie su propio arrastre en web.
- **Captura y guardado:** `captureRef` necesita `collapsable={false}` en la vista capturada. En Android/iOS se guarda con `expo-media-library` (permiso de solo escritura); en web se descarga un archivo JPEG.
- **Producción:** el icono y el splash screen no se ven en Expo Go; solo en una build de preview o producción.

### Problemas de entorno y cómo se resolvieron

- **Instalación de dependencias interrumpida (`ECONNRESET`):** la conexión inestable cortó `npm install` y dejó `node_modules` a medias (avisos `EPERM` al limpiar). Se resolvió borrando `node_modules` y reintentando la instalación hasta completarla; después se configuraron reintentos automáticos de npm (`fetch-retries`, `fetch-retry-mintimeout` y `fetch-retry-maxtimeout`).
- **Error 404 al instalar un paquete:** un comando pegado junto a otro generó un nombre de paquete inválido. Se resolvió ejecutando cada comando por separado y verificando con `npm ls` que las cinco librerías quedaran instaladas.
- **El QR no se podía escanear con Expo Go:** Metro anunciaba `exp://127.0.0.1:8081`, una dirección que el móvil no puede alcanzar. Se resolvió poniendo el móvil en la misma red Wi-Fi que la computadora.
- **Aviso en la versión web:** aparece "A tree hydrated but some attributes…" en modo desarrollo; no afecta al funcionamiento.

## Evidencias

Capturas de la aplicación funcionando en el móvil (Expo Go) y en el navegador:

![Pantalla principal en el móvil](docs/home.jpg)
![Sticker sobre la imagen en el móvil](docs/sticker.jpg)
![Versión web](docs/web.png)
