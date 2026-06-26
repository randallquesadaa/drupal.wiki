# Quality — Lighthouse, Accesibilidad y Regresion visual

**[Home](Home) > Quality — Lighthouse, A11y y regresion visual**

El workflow `quality.yml` corre en paralelo con los tests E2E cuando se abre un Pull Request. Contiene dos jobs independientes: uno para performance y accesibilidad, otro para regresion visual.

---

## Job 1: Lighthouse CI + pa11y-ci

### Lighthouse CI

#### Que hace

Google Lighthouse es una herramienta de auditoria que mide:
- **Performance**: tiempo de carga, First Contentful Paint, Largest Contentful Paint, etc.
- **Accesibilidad**: contraste de colores, etiquetas ARIA, foco de teclado, etc.
- **Best Practices**: HTTPS, errores en consola, images con aspect ratio correcto, etc.
- **SEO**: meta tags, robots.txt, estructura de headings, etc.

Lighthouse CI corre Lighthouse tres veces y promedia los resultados para reducir variabilidad.

#### Archivo de configuracion

`tests/config/.lighthouserc.json`:

```json
{
  "ci": {
    "collect": {
      "url": ["http://127.0.0.1:8080/"],
      "numberOfRuns": 3
    },
    "assert": {
      "assertions": {
        "categories:performance":      ["warn",  { "minScore": 0.8 }],
        "categories:accessibility":    ["error", { "minScore": 0.9 }],
        "categories:best-practices":   ["warn",  { "minScore": 0.85 }],
        "categories:seo":              ["warn",  { "minScore": 0.85 }]
      }
    },
    "upload": {
      "target": "temporary-public-storage"
    }
  }
}
```

Los niveles de severidad:
- `"error"`: el job falla si el score no alcanza el minimo.
- `"warn"`: solo emite una advertencia, el job no falla.

Por defecto, **solo la accesibilidad falla el job** (error). El resto son advertencias.

#### Correr localmente

```bash
# Instalar lhci globalmente
npm install -g @lhci/cli

# El sitio debe estar corriendo
pnpm dlx @lhci/cli@0.13.x autorun --config=tests/config/.lighthouserc.json
```

#### Que cambiar para tu proyecto

En `.lighthouserc.json`:

- `url`: agregar las URLs principales de tu sitio que quieras auditar.
  ```json
  "url": [
    "http://127.0.0.1:8080/",
    "http://127.0.0.1:8080/about",
    "http://127.0.0.1:8080/contact"
  ]
  ```

- Scores minimos: 0.8 es exigente para un sitio recien instalado sin cache optimizado. Empezar con 0.6-0.7 y subir.

- `"upload": { "target": "temporary-public-storage" }`: sube los reportes a un almacenamiento temporal publico de Google. Para tenerlos en un servidor propio, ver la documentacion de LHCI Server.

#### Token de GitHub para comentarios en PR

Si se configura el secret `LHCI_GITHUB_APP_TOKEN`, Lighthouse CI agrega un comentario en cada PR con los scores. Para obtener el token:
1. Instalar la GitHub App de Lighthouse CI en el repositorio.
2. Copiar el token y guardarlo como secret `LHCI_GITHUB_APP_TOKEN`.

---

### pa11y-ci

#### Que hace

pa11y-ci es un auditor de accesibilidad que verifica el cumplimiento con las pautas WCAG 2.1. Complementa a Lighthouse CI porque usa un motor diferente y puede ser mas estricto en ciertos aspectos.

#### Archivo de configuracion

`tests/config/.pa11yci.json` — los defaults de pa11y-ci son suficientes para empezar. El archivo puede estar vacio o con una configuracion minima:

```json
{
  "standard": "WCAG2AA",
  "timeout": 30000
}
```

#### Como se usa en CI

En `quality.yml`:
```yaml
- name: Accesibilidad con pa11y-ci
  run: |
    pnpm dlx pa11y-ci --config=tests/config/.pa11yci.json \
      http://127.0.0.1:8080 \
      http://127.0.0.1:8080/user/login
```

Agregar tantas URLs como paginas clave se quieran auditar.

---

## Job 2: Regresion visual con BackstopJS

### Que hace

BackstopJS captura screenshots del sitio y los compara pixel a pixel contra imagenes de referencia guardadas en el repositorio. Si hay diferencias que superen el umbral configurado, el test falla.

Esto detecta cambios visuales involuntarios — cuando un cambio de CSS afecta partes del sitio que no se estaban tocando.

### Como funciona el flujo

1. **Primera vez**: generar imagenes de referencia localmente con `backstop reference` y commitearlas en `tests/backstop/bitmaps_reference/`.
2. **En cada PR**: `backstop test` captura el estado actual y lo compara contra las referencias. Si hay diferencias, genera un reporte HTML.
3. **Cuando el diseño cambia intencionalmente**: correr `backstop approve` para actualizar las referencias, commitear los cambios.

### Archivo de configuracion

`tests/backstop/backstop.json`:

```json
{
  "id": "drupal_site",
  "viewports": [
    { "label": "desktop", "width": 1280, "height": 800 },
    { "label": "mobile",  "width": 375,  "height": 667 }
  ],
  "scenarios": [
    {
      "label": "Home",
      "url": "http://127.0.0.1:8081",
      "delay": 500,
      "misMatchThreshold": 0.1
    },
    {
      "label": "Login",
      "url": "http://127.0.0.1:8081/user/login",
      "delay": 500,
      "misMatchThreshold": 0.1
    }
  ],
  "paths": {
    "bitmaps_reference": "bitmaps_reference",
    "bitmaps_test":      "bitmaps_test",
    "html_report":       "html_report",
    "ci_report":         "ci_report"
  },
  "engine": "puppeteer",
  "engineOptions": {
    "args": ["--no-sandbox", "--disable-setuid-sandbox"]
  }
}
```

`misMatchThreshold: 0.1` significa que se tolera hasta un 0.1% de diferencia entre la referencia y la captura actual. Valores mas altos son mas permisivos.

### Comandos de BackstopJS

```bash
cd tests/backstop

# Generar las imagenes de referencia (correr la primera vez)
pnpm dlx backstopjs reference --config=backstop.json

# Comparar contra las referencias (lo que corre en CI)
pnpm dlx backstopjs test --config=backstop.json

# Aprobar los cambios visuales actuales como nueva referencia
pnpm dlx backstopjs approve --config=backstop.json

# Abrir el reporte HTML en el navegador
pnpm dlx backstopjs openReport --config=backstop.json
```

### Primer uso — pasos obligatorios

Antes de que BackstopJS funcione en CI, hay que generar las imagenes de referencia y commitearlas:

```bash
# 1. Levantar el sitio localmente
ddev start
ddev exec drush runserver 127.0.0.1:8081 &

# 2. Generar las referencias
cd tests/backstop
pnpm dlx backstopjs reference --config=backstop.json

# 3. Verificar que se crearon las imagenes
ls bitmaps_reference/

# 4. Commitear las referencias (son las "imagenes verdad")
cd ../..
git add tests/backstop/bitmaps_reference/
git commit -m "Agregar imagenes de referencia para BackstopJS"
```

Sin este paso, BackstopJS en CI no tiene referencias con que comparar y falla.

### Que cambiar para tu proyecto

En `backstop.json`:

- `scenarios`: agregar las paginas mas importantes del sitio.
  ```json
  {
    "label": "Pagina de contacto",
    "url": "http://127.0.0.1:8081/contact",
    "delay": 1000,
    "misMatchThreshold": 0.5
  }
  ```

- `viewports`: agregar los viewports relevantes para el sitio (tablet, etc.).

- `misMatchThreshold`: 0.1 es muy estricto. Para sitios con animaciones o contenido dinamico, empezar con 1.0 o mas.

### Como se comporta en CI cuando hay diffs visuales

En `quality.yml`, el paso de BackstopJS usa `|| echo` para que el job no falle aunque haya diffs:
```yaml
run: pnpm dlx backstopjs test --config=backstop.json || echo "Hay diffs visuales - revisa el reporte en el artifact"
```

Esto es intencional para el periodo inicial: primero familiarizarse con los reportes, luego quitar el `|| echo` cuando se quiera que bloquee el merge.

### Artifact del reporte visual

El reporte se sube como artifact en cada corrida:
```yaml
- name: Subir reporte visual
  if: always()
  uses: actions/upload-artifact@v4
  with:
    name: backstop-report
    path: tests/backstop/bitmaps_test/
    retention-days: 7
```

Descargar desde la corrida del workflow → Artifacts → `backstop-report`.

---

Siguiente: [Opciones de deploy](Deploy)
