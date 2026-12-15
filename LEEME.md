# Mi Mascota Virtual – cómo obtener el APK

## Opción A (gratis, sin instalar nada): GitHub
1. Crea una cuenta en github.com y un repositorio nuevo.
2. Sube TODO el contenido de esta carpeta (incluida la carpeta oculta `.github`).
3. Ve a la pestaña **Actions** → "Construir APK" → **Run workflow**.
4. En ~5 minutos descarga `MiMascotaVirtual-APK` (contiene `app-debug.apk`).
5. Pásalo al teléfono, ábrelo y permite "instalar apps desconocidas".

## Opción B: PWABuilder (la más rápida)
Sube `www/` a un hosting gratuito (Netlify Drop, GitHub Pages), pega la URL en pwabuilder.com → Android → descarga el APK.

## Opción C: en tu PC (Node 20 + Android Studio)
npm install · npx cap add android · npx cap sync · npx cap open android → Build > Build APK.
