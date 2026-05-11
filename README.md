# Hub INGRO — App de tablet

Pequena app HTML estatica que sirve de pantalla de inicio para la tablet de planta de INGRO. Tres botones grandes que abren:

1. **Control de Calidad** — formulario Microsoft Forms
2. **Auditoria 5S** — `https://rafaelrsalinas.github.io/auditoria-5s-almafrut/`
3. **Autoauditoria 5S** — `https://rafaelrsalinas.github.io/autoauditoria-5s-almafrut/`

No tiene backend, no envia datos, no requiere login. Solo enlaces.

## Archivos

| Archivo | Para que sirve |
|---|---|
| `index.html` | App. Todo el HTML, CSS y JS en un solo fichero. |
| `manifest.webmanifest` | PWA: convierte la pagina en "app" cuando se anade a la pantalla de inicio de Android. |
| `icon.svg` | Icono cuadrado (logo INGRO). Sirve como favicon, apple-touch-icon e icono PWA. |

## Publicar en GitHub Pages

1. Crear un repo publico nuevo en GitHub con nombre `ingro-hub` (cuenta `rafaelrsalinas`).
2. Subir los 3 archivos al `main` del repo:
   - `index.html`
   - `manifest.webmanifest`
   - `icon.svg`
3. En el repo: `Settings` → `Pages` → `Source: Deploy from a branch` → `Branch: main` → `/ (root)` → `Save`.
4. Esperar 1-2 minutos. La URL sera:
   `https://rafaelrsalinas.github.io/ingro-hub/`

Comandos por consola (desde esta carpeta `proyectos/05-ingro/app-tablet-hub/`) en caso de hacerlo manual:

```bash
git init
git add index.html manifest.webmanifest icon.svg
git commit -m "Hub INGRO — version inicial"
git branch -M main
git remote add origin https://github.com/rafaelrsalinas/ingro-hub.git
git push -u origin main
```

## Anadir al escritorio en la tablet Android

1. Abrir Chrome en la tablet.
2. Ir a `https://rafaelrsalinas.github.io/ingro-hub/`.
3. Menu (los tres puntos arriba a la derecha) → **"Instalar app"** o **"Anadir a pantalla de inicio"**.
4. Confirmar el nombre (`Hub INGRO`) y aceptar.
5. Aparece como icono en el escritorio. Al pulsarlo se abre a pantalla completa, sin barra de URL — como una app nativa.

Si no aparece la opcion "Instalar app" en el menu, Chrome a veces la oculta tras varias visitas. La opcion **"Anadir a pantalla de inicio"** funciona igual.

## Bloquearla como app principal (opcional)

Si se quiere que la tablet arranque siempre en este hub:

- **Bloqueo simple:** dejar el icono en la pantalla principal y formar al usuario para abrirlo siempre.
- **Bloqueo fuerte:** activar el modo **App fijada** (Pinned app / Screen pinning) de Android. Ajustes → Seguridad → Anclar pantalla. Una vez fijada, la tablet no deja salir sin PIN.
- **Modo kiosko real:** apps tipo **Fully Kiosk Browser** (de pago) o **SureLock** permiten arrancar directamente en una URL y bloquear todo lo demas. Solo si se necesita un nivel mas estricto.

## Modificar los enlaces

Los tres enlaces estan en `index.html` dentro de la etiqueta `<a class="card" href="...">`. Editar la URL, hacer commit y push — GitHub Pages publica el cambio en menos de 1 minuto.

## Anadir un cuarto boton

Copiar uno de los bloques `<a class="card">...</a>` debajo del ultimo, cambiar `href`, titulo, descripcion e icono (SVG dentro de `.icono`). En vertical se apila; en horizontal el grid pasa a 4 columnas automaticamente.

## Anadir el logo real PNG (opcional)

El icono actual es un SVG generado (cuadrado azul `#1B6088` con texto INGRO). Si se quiere usar el logo corporativo real:

1. Conseguir el PNG cuadrado del logo (idealmente 512x512 o mayor).
2. Guardarlo como `icon-512.png` en esta carpeta.
3. En `manifest.webmanifest` cambiar el bloque `icons` por:
   ```json
   "icons": [
     { "src": "icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "any maskable" }
   ]
   ```
4. En `index.html` cambiar el `href` del `<link rel="icon">` y `<link rel="apple-touch-icon">`.
