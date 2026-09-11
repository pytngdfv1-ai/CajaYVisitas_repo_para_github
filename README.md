# Caja y Visitas (App Unificada)

Contiene Prestige Ledger (Caja/Calendario) + Control de Visitas en una sola app,
con menu principal, arrastrar-y-soltar con selector de fecha, y sincronizacion
automatica de clientes hacia Visitas.

## Como subir esto a GitHub

1. Entra a https://github.com/new y crea un repositorio nuevo (puede ser privado).
   No marques "Add a README" (para no chocar con este).
2. En la pagina del repo recien creado, click en **"uploading an existing file"**
   (o el boton "Add file" -> "Upload files").
3. Arrastra estos 3 elementos tal cual estan:
   - `index.html`
   - `icon.png`
   - la carpeta `.github` completa (arrastrala entera; GitHub respeta la
     subcarpeta `.github/workflows/android-compile.yml`)
4. Click en "Commit changes".

Si preferis usar git desde la terminal en vez del navegador:
```
git init
git add .
git commit -m "App unificada Caja y Visitas"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
git push -u origin main
```

## Como generar el APK

1. En GitHub, entra a la pestaña **"Actions"** de tu repositorio.
2. Si te pregunta, habilita los Workflows (boton verde "I understand my workflows, go ahead and enable them").
3. Click en **"Compilar APK en la Nube"** (en la lista de la izquierda).
4. Click en **"Run workflow"** (boton a la derecha) -> **"Run workflow"** de nuevo para confirmar.
5. Esperá unos 5-10 minutos a que termine (circulo verde = listo).
6. Entra al run terminado, bajá hasta **"Artifacts"** y descargá
   `CajaYVisitas-APK-Listo` (es un .zip que adentro tiene el `.apk`).
7. Pasa ese `.apk` a tu celular (por cable, WhatsApp, Drive, etc.) e instalalo.
   Android te va a pedir permiso para "instalar apps de origenes desconocidos"
   la primera vez: aceptalo.

## Notas importantes

- Es un **APK de debug** (sin firmar para Play Store). Sirve perfecto para
  instalar directamente en tu celular o compartirlo, pero si en el futuro
  queres publicarlo en Google Play hay que firmarlo con una clave de release
  (es un paso aparte, avisame cuando llegues a eso).
- El nombre del paquete quedo como `com.miempresa.cajayvisitas`. Si mas
  adelante haces otra app y la instalas con el mismo nombre de paquete,
  Android la va a tratar como una actualizacion de esta (piden desinstalar
  la vieja primero si cambia la firma). Si no queres eso, cambia el paquete
  en la linea `npx cap init` del workflow antes de compilar.
- Dentro de la app Android: el boton "Exportar/Importar todo" del menu
  principal y los de Calendario usan un selector de archivos nativo de
  Android (mas confiable). El boton individual de "Exportar" que tiene
  Visitas por su cuenta guarda directo en la carpeta Descargas del celular.
- Cada vez que edites `index.html` (por ejemplo si pedis un cambio nuevo),
  solo hace falta volver a subir ese archivo actualizado al repo y correr
  el workflow de nuevo para tener un APK actualizado.
