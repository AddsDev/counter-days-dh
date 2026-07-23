# Contador Retro 80s

Página web **100% frontend** (sin backend, sin build) con un contador en
tiempo real: AÑOS / HORAS / MINUTOS / SEGUNDOS transcurridos desde una fecha
guardada en un JSON estático. Diseño pixelado synthwave (estilo 8-bit / ochentero).

Pensado para desplegarse gratis en **GitHub Pages**.

## Archivos
- `index.html` — la página web y el contador.
- `data.json` — la fecha de inicio y la frase (configurables).
- `.nojekyll` — evita que GitHub Pages procese la carpeta con Jekyll.

## Cómo cambiar la fecha y la frase
Edita `data.json`:

```json
{
  "start_date": "2026-07-22",
  "label": "Tiempo transcurrido desde que Dayana dijo que apareceria",
  "created_at": "2026-07-22T00:00:00-05:00"
}
```

- `start_date`: desde qué fecha cuenta (formato AAAA-MM-DD).
- `label`: la frase que aparece arriba del contador.

## Cómo verlo en local
Por seguridad del navegador, `fetch` no funciona abriendo el archivo
directamente (`file://`). Sirve la carpeta con un servidor local:

```bash
# Python 3
python3 -m http.server 8000
```

Luego abre: http://localhost:8000

## Cómo desplegar en GitHub Pages
1. Sube esta carpeta a un repositorio de GitHub.
2. En el repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
3. Elige la rama (ej. `main`) y la carpeta `/ (root)`. Guarda.
4. Espera unos minutos y entra a `https://<usuario>.github.io/<repo>/`.

No requiere ningún paso de compilación: los archivos se sirven tal cual.

## Cómo funciona
El JS lee `data.json`, parsea `start_date`, calcula los años completos de
calendario transcurridos y el residuo en horas/minutos/segundos desde el
último aniversario, y lo refresca cada segundo.
