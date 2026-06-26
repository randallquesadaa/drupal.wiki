# Vision general del pipeline CI/CD

**[Home](Home) > Vision general del pipeline**

---

## Diagrama del pipeline

```
Push o PR a main/develop
         │
         ▼
┌─────────────────────────────────────────┐
│  ci.yml                                  │
│                                          │
│  [lint]                                  │
│  PHPCS · PHPStan · ESLint · Stylelint   │
│         │                                │
│         ▼                                │
│  [security]                              │
│  composer audit                          │
│         │                                │
│         ▼                                │
│  [build-and-test]                        │
│  drush site-install + config:import      │
│  drush runserver                         │
│  PHPUnit (Unit + Kernel)                 │
│  Codecov (cobertura)                     │
└──────────────────┬──────────────────────┘
                   │
        Solo en Pull Request
           ┌───────┴────────┐
           ▼                ▼
  ┌──────────────┐  ┌───────────────────────┐
  │  e2e.yml     │  │  quality.yml          │
  │              │  │                       │
  │  Playwright  │  │  Lighthouse CI        │
  │  (browser    │  │  pa11y-ci             │
  │   tests)     │  │  BackstopJS           │
  └──────┬───────┘  └──────────┬────────────┘
         └──────────┬──────────┘
                    │
         Solo cuando CI pasa en main
                    ▼
  ┌─────────────────────────────────┐
  │  deploy-*.yml (elegir uno)      │
  │                                 │
  │  SSH / Acquia / Pantheon /      │
  │  Platform.sh / Lagoon           │
  └─────────────────────────────────┘

  En paralelo (independiente de CI):
  ┌─────────────────────────────────┐
  │  Tugboat                        │
  │  Preview vivo del PR            │
  │  (se crea apenas se abre el PR) │
  └─────────────────────────────────┘
```

---

## Los cuatro workflows principales

### `ci.yml` — El workflow central

**Cuando corre:** en cada `push` y `pull_request` a `main` o `develop`.

Este es el workflow principal. Contiene tres jobs que corren en secuencia:

**Job 1: `lint`**
- Instala PHP 8.5 + Composer
- Instala dependencias PHP con `composer install`
- Corre PHPCS (estandares de codigo Drupal)
- Corre PHPStan (analisis estatico nivel 5)
- Instala dependencias JS con `pnpm install`
- Corre ESLint sobre `web/modules/custom/**/*.js` y `web/themes/custom/**/*.js`
- Corre Stylelint sobre `web/themes/custom/**/*.{css,scss}`

**Job 2: `security`** (requiere que `lint` haya pasado)
- Corre `composer audit` para detectar vulnerabilidades conocidas en las dependencias

**Job 3: `build-and-test`** (requiere que `security` haya pasado)
- Levanta un contenedor MySQL 8.0 como servicio
- Instala PHP 8.5 con extension Xdebug para cobertura
- Copia `settings.ci.php` desde el template en `docs/`
- Corre `drush site-install --existing-config` para instalar el sitio desde cero
- Levanta `drush runserver` en el puerto 8080
- Corre PHPUnit en `web/modules/custom/` y `web/themes/custom/` con cobertura
- Sube el reporte de cobertura a Codecov

---

### `e2e.yml` — Tests de extremo a extremo

**Cuando corre:** solo en Pull Requests (para ahorrar minutos).

- Replica el build del sitio (mismos pasos que `build-and-test`)
- Instala Playwright y los navegadores necesarios (Chromium)
- Corre los tests en `tests/playwright/specs/`
- Sube el reporte de Playwright como artifact (disponible 7 dias)

Ver [Tests E2E con Playwright](Tests-E2E-Playwright) para detalles.

---

### `quality.yml` — Calidad visual y performance

**Cuando corre:** solo en Pull Requests, en paralelo con `e2e.yml`.

Contiene dos jobs que corren en paralelo:

**Job 1: `lighthouse-and-a11y`**
- Levanta el sitio
- Corre Lighthouse CI (3 corridas, promedia scores)
- Corre pa11y-ci contra la home y `/user/login`
- Falla si performance < 0.8 o accesibilidad < 0.9

**Job 2: `visual-regression`**
- Levanta el sitio en el puerto 8081
- Corre BackstopJS comparando capturas actuales contra `bitmaps_reference/`
- Sube el reporte visual como artifact

Ver [Quality — Lighthouse, A11y y regresion visual](Quality-Lighthouse-A11y-BackstopJS) para detalles.

---

### `deploy-*.yml` — Deploy a produccion

**Cuando corre:** cuando el workflow `CI` termina exitosamente en la rama `main`.

Solo uno de los cinco archivos de deploy deberia estar activo. Ver [Opciones de deploy](Deploy) para elegir el correcto.

---

## Optimizaciones de performance del pipeline

### Cache de Composer

Todos los jobs que usan Composer guardan la carpeta `vendor/` en cache usando el hash de `composer.lock`:

```yaml
- uses: actions/cache@v4
  with:
    path: vendor
    key: composer-${{ hashFiles('composer.lock') }}
    restore-keys: composer-
```

Si `composer.lock` no cambio, el `composer install` tarda segundos en vez de minutos.

### Concurrencia

Cada workflow tiene configurado `concurrency` para cancelar corridas anteriores del mismo workflow en la misma rama:

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

Si pushas dos commits seguidos, la primera corrida se cancela automaticamente cuando empieza la segunda.

### E2E y quality solo en PR

Los jobs de Playwright, Lighthouse y BackstopJS son los mas costosos en tiempo y minutos de Actions. Corren solo en Pull Requests, no en cada push a una rama de feature.

---

## Variables de entorno globales

Los tres workflows principales comparten las mismas variables al inicio:

```yaml
env:
  DRUPAL_ROOT: web      # Ruta del docroot relativa a la raiz del repo
  PHP_VERSION: "8.5"    # Version de PHP
  NODE_VERSION: "24"    # Version de Node.js
```

Estos son los primeros valores a cambiar al adaptar el pipeline a otro proyecto.

---

## Secrets necesarios en GitHub

Ver la pagina [Secrets de GitHub](Secrets-GitHub) para la lista completa.

El minimo necesario para que `ci.yml` corra es ninguno (funciona sin secrets). Los secrets son necesarios para:
- Codecov (`CODECOV_TOKEN`)
- Lighthouse CI con comentarios en PR (`LHCI_GITHUB_APP_TOKEN`)
- Cada opcion de deploy (ver [Opciones de deploy](Deploy))

---

Siguiente: [Lint y calidad de codigo](Lint-y-calidad-de-codigo)
