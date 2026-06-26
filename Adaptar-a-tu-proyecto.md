# Adaptar a tu proyecto — Checklist completo

**[Home](Home) > Adaptar a tu proyecto**

Esta pagina es el punto de partida para usar este pipeline en un proyecto Drupal real. Todos los archivos del repo tienen comentarios `# CAMBIAR:` o `// CAMBIAR:` en los puntos exactos — esta pagina los consolida en un solo checklist ordenado.

---

## Paso 1: Copiar los archivos al repo de tu proyecto

```bash
# Desde la raiz de tu proyecto Drupal existente:

# Copiar los workflows
cp -r /ruta/a/esta/plantilla/.github/ .github/

# Copiar la configuracion de DDEV (si no tenes DDEV ya configurado)
cp -r /ruta/a/esta/plantilla/.ddev/ .ddev/

# Copiar la carpeta de tests
cp -r /ruta/a/esta/plantilla/tests/ tests/

# Copiar archivos de configuracion de lint
cp /ruta/a/esta/plantilla/.eslintrc.json .
cp /ruta/a/esta/plantilla/.stylelintrc.json .

# Copiar documentacion
cp -r /ruta/a/esta/plantilla/docs/ docs/

# Copiar configuracion Tugboat (si vas a usarlo)
cp -r /ruta/a/esta/plantilla/.tugboat/ .tugboat/

# Copiar package.json (para ESLint/Stylelint)
cp /ruta/a/esta/plantilla/package.json .
cp /ruta/a/esta/plantilla/pnpm-lock.yaml .
```

---

## Paso 2: Ajustar variables globales

**Archivo:** `.github/workflows/ci.yml`, `e2e.yml`, `quality.yml`

En los tres workflows, cambiar estas variables al inicio:

```yaml
env:
  DRUPAL_ROOT: web      # "web", "docroot", o "" si Drupal vive en la raiz
  PHP_VERSION: "8.5"    # La version de PHP que usa tu sitio
  NODE_VERSION: "24"    # La version de Node.js
```

**Que cambiar segun el hosting:**

| Hosting | `DRUPAL_ROOT` tipico |
|---|---|
| `drupal/recommended-project` (estandar) | `web` |
| Acquia | `docroot` |
| Pantheon | `web` |
| Proyecto legacy | puede ser `/` o cualquier nombre |

---

## Paso 3: Configurar la base de datos de CI

**Archivo:** `.github/workflows/ci.yml` y `e2e.yml` y `quality.yml`

Si necesitas otro motor o nombre de BD distinto al default (usuario `drupal`, BD `drupal`):

```yaml
services:
  mysql:
    image: mysql:8.0
    env:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: mi_drupal     # Cambiar
      MYSQL_USER: mi_usuario        # Cambiar
      MYSQL_PASSWORD: mi_password   # Cambiar
```

Las variables de entorno del job deben coincidir:
```yaml
env:
  SIMPLETEST_DB: "mysql://mi_usuario:mi_password@127.0.0.1:3306/mi_drupal"
```

**Para PostgreSQL:** hay un bloque comentado en `ci.yml` listo para descomentar.

---

## Paso 4: Configurar settings.php para CI

**Archivo:** `web/sites/default/settings.php`

Agregar al final:
```php
if (getenv('CI')) {
  include __DIR__ . '/settings.ci.php';
}
```

El archivo `settings.ci.php` se copia automaticamente desde `docs/settings.ci.php.example` en cada corrida de CI. Si queres personalizarlo, copiarlo al repo:
```bash
cp docs/settings.ci.php.example web/sites/default/settings.ci.php
```

Y ajustar si tu BD en CI tiene credenciales diferentes a las del default.

---

## Paso 5: Ajustar el perfil de instalacion

**Archivo:** `.github/workflows/ci.yml`, `e2e.yml`, `quality.yml` — en el paso `Instalar el sitio`

```yaml
- name: Instalar el sitio
  run: |
    vendor/bin/drush site-install \
      TU_PERFIL \              # Cambiar: "standard", "minimal", o el nombre de tu perfil custom
      --existing-config \
      --db-url="${{ env.SIMPLETEST_DB }}" \
      --account-name=admin \
      --account-pass=admin \
      -y
```

Si usas `--existing-config`, el perfil debe coincidir con el que esta en la configuracion exportada.

---

## Paso 6: Configurar las rutas de lint

**Archivo:** `tests/config/phpcs.xml`

```xml
<file>../../TU_DOCROOT/modules/custom</file>
<file>../../TU_DOCROOT/themes/custom</file>
```

**Archivo:** `tests/config/phpstan.neon`

```yaml
parameters:
  paths:
    - ../../TU_DOCROOT/modules/custom
    - ../../TU_DOCROOT/themes/custom
  drupal:
    drupal_root: ../../TU_DOCROOT
```

En los workflows, el path ya usa la variable `DRUPAL_ROOT`:
```yaml
pnpm exec eslint "${{ env.DRUPAL_ROOT }}/modules/custom/**/*.js"
```

---

## Paso 7: Ajustar las URLs de los tests

**Playwright** — `tests/playwright/playwright.config.ts`:
```typescript
const BASE_URL = process.env.BASE_URL || 'http://127.0.0.1:8080';
```
Si no cambia en el archivo, siempre se puede pasar por variable de entorno en el workflow.

**Lighthouse CI** — `tests/config/.lighthouserc.json`:
```json
{
  "ci": {
    "collect": {
      "url": [
        "http://127.0.0.1:8080/",
        "http://127.0.0.1:8080/about"
      ]
    }
  }
}
```

**pa11y-ci** — en `quality.yml`:
```yaml
run: pnpm dlx pa11y-ci http://127.0.0.1:8080 http://127.0.0.1:8080/user/login
```

**BackstopJS** — `tests/backstop/backstop.json`:
```json
{
  "scenarios": [
    { "label": "Home",    "url": "http://127.0.0.1:8081" },
    { "label": "Contacto", "url": "http://127.0.0.1:8081/contact" }
  ]
}
```

---

## Paso 8: Elegir el workflow de deploy

Ver [Opciones de deploy](Deploy) para detalles. En resumen:

```bash
# Activar el que corresponde a tu hosting
mv .github/workflows/deploy-ssh-generico.yml.example .github/workflows/deploy-ssh-generico.yml

# Borrar los demas
rm .github/workflows/deploy-acquia.yml.example
rm .github/workflows/deploy-platformsh.yml.example
rm .github/workflows/deploy-lagoon.yml.example
```

Luego ajustar las variables en el archivo activado (host, usuario, site name, etc.).

---

## Paso 9: Configurar secrets en GitHub

Ir a **GitHub → Settings → Secrets and variables → Actions → New repository secret**.

Ver la pagina [Secrets de GitHub](Secrets-GitHub) para la lista completa segun que herramientas se usan.

---

## Paso 10: Generar imagenes de referencia de BackstopJS

Este paso es obligatorio para que la regresion visual funcione:

```bash
# Con el sitio corriendo localmente
ddev exec drush runserver 127.0.0.1:8081 &

cd tests/backstop
pnpm dlx backstopjs reference --config=backstop.json

# Commitear las referencias
git add bitmaps_reference/
git commit -m "Agregar imagenes de referencia de BackstopJS"
```

---

## Paso 11: Ajustar las ramas en los triggers

**Archivo:** todos los workflows

Por defecto los workflows corren en `main` y `develop`. Si tu flujo de Git usa otras ramas (ej. `master`, `staging`), cambiar:

```yaml
on:
  push:
    branches: [main, develop]    # Cambiar a tus ramas
  pull_request:
    branches: [main, develop]    # Cambiar a tus ramas
```

---

## Paso 12: Ajustar umbrales (opcional)

Los umbrales vienen configurados con valores exigentes pero realistas. Ajustar si tu sitio los necesita mas permisivos al inicio:

**Lighthouse CI** — `tests/config/.lighthouserc.json`:
```json
"categories:performance":   ["warn",  { "minScore": 0.7 }],  # Bajar si el sitio es lento
"categories:accessibility": ["error", { "minScore": 0.8 }],  # Bajar si hay problemas de a11y
```

**BackstopJS** — `tests/backstop/backstop.json`:
```json
"misMatchThreshold": 1.0  # Subir para ser mas permisivo con diffs visuales
```

**PHPStan** — `tests/config/phpstan.neon`:
```yaml
level: 3  # Bajar al empezar con un codebase existente
```

---

## Primera corrida — que esperar

La primera vez que el pipeline corra en un Drupal real existente:

1. **PHPCS probablemente falle** con decenas de errores de estilo. Correr `phpcbf` primero para que corrija los automaticos, luego arreglar el resto a mano.

2. **PHPStan puede tirar muchos errores** en level 5. Bajar a level 3 y subir gradualmente.

3. **BackstopJS fallara** si no se generaron las imagenes de referencia primero.

4. **Lighthouse puede fallar** si el sitio recien instalado no tiene cache optimizado. Asegurarse de que `settings.ci.php` tenga CSS/JS aggregation activado.

No es necesario que todo pase en verde el primer dia. La idea es subir el piso gradualmente.

---

Siguiente: [Secrets de GitHub](Secrets-GitHub)
