# Estructura del proyecto

**[Home](Home) > Estructura del proyecto**

Esta pagina describe el proposito de cada carpeta y archivo relevante del repositorio. Los archivos generados por Composer (todo `vendor/`, `web/core/`, `web/modules/contrib/`) y por DDEV no se detallan aqui porque no se versionan — los genera `composer install` en cada entorno.

---

## Vista general

```
.
├── .ddev/                      # Configuracion del entorno local DDEV
├── .github/
│   └── workflows/              # Todos los pipelines de GitHub Actions
├── .tugboat/                   # Configuracion de previews por PR (Tugboat)
├── docs/                       # Documentacion de configuracion y deploy
├── recipes/                    # Drupal Recipes (si se usan)
├── tests/
│   ├── backstop/               # Regresion visual (BackstopJS)
│   ├── config/                 # Config de herramientas de calidad
│   └── playwright/             # Tests E2E (Playwright)
├── web/                        # Docroot — aqui vive Drupal
│   ├── modules/custom/         # Tus modulos custom (se versionan)
│   └── themes/custom/          # Tus temas custom (se versionan)
├── .eslintrc.json              # Reglas de ESLint para JS
├── .gitignore                  # Que NO se versiona
├── .stylelintrc.json           # Reglas de Stylelint para CSS/SCSS
├── composer.json               # Dependencias PHP del proyecto
├── composer.lock               # Versiones exactas de dependencias PHP
├── package.json                # Dependencias JS del proyecto raiz
├── pantheon.yml                # Config especifica de Pantheon (si aplica)
└── pnpm-lock.yaml              # Versiones exactas de dependencias JS
```

---

## Carpeta `.ddev/`

Contiene la configuracion del entorno local DDEV. El archivo principal es `config.yaml`.

| Archivo | Proposito |
|---|---|
| `.ddev/config.yaml` | Configuracion principal: version PHP, tipo de BD, docroot, version de Composer |
| `.ddev/nginx_full/nginx-site.conf` | Configuracion del servidor Nginx dentro del contenedor |
| `.ddev/providers/` | Configuraciones para importar datos desde plataformas (Pantheon, Acquia, etc.) |
| `.ddev/traefik/` | Certificados SSL locales generados por DDEV |

Lo que **no** hay que tocar de `.ddev/` a menos que sepas lo que haces: los archivos `.webimageBuild/` y `.dbimageBuild/` — son generados por DDEV.

---

## Carpeta `.github/workflows/`

Aqui estan todos los pipelines de GitHub Actions. Cada archivo es un workflow independiente.

| Archivo | Cuando corre | Que hace |
|---|---|---|
| `ci.yml` | Cada push y PR a `main` o `develop` | Lint, seguridad, tests PHPUnit, build del sitio |
| `e2e.yml` | Solo en PRs | Tests E2E con Playwright |
| `quality.yml` | Solo en PRs | Lighthouse CI, pa11y, BackstopJS |
| `deploy-pantheon.yml` | Cuando `CI` pasa en `main` | Deploy a Pantheon con Terminus |
| `deploy-ssh-generico.yml.example` | (deshabilitado — ejemplo) | Deploy por SSH/rsync |
| `deploy-acquia.yml.example` | (deshabilitado — ejemplo) | Deploy a Acquia Cloud |
| `deploy-platformsh.yml.example` | (deshabilitado — ejemplo) | Deploy a Platform.sh |
| `deploy-lagoon.yml.example` | (deshabilitado — ejemplo) | Deploy a Lagoon |

Los archivos con extension `.yml.example` estan deshabilitados — GitHub Actions solo reconoce `.yml`. Ver [Opciones de deploy](Deploy) para elegir y activar el que corresponda.

---

## Carpeta `.tugboat/`

Configura los previews automaticos de Pull Request via Tugboat.

| Archivo | Proposito |
|---|---|
| `.tugboat/config.yml` | Define los servicios, etapas de build y comandos para crear el preview |
| `.tugboat/settings.tugboat.php` | Settings de Drupal especificos del entorno Tugboat (BD, trusted hosts, hash salt) |

Ver [Previews por PR con Tugboat](Tugboat-Previews) para el paso a paso de activacion.

---

## Carpeta `docs/`

Documentacion en texto plano incluida en el repo.

| Archivo | Proposito |
|---|---|
| `docs/SETUP.md` | Checklist de todo lo que hay que cambiar para adaptar el pipeline a un proyecto real |
| `docs/DEPLOY-OPTIONS.md` | Descripcion de las 5 opciones de deploy y sus secrets |
| `docs/TUGBOAT.md` | Como activar y configurar los previews de Tugboat |
| `docs/settings.ci.php.example` | Template del archivo de settings para el entorno CI |
| `docs/composer-dependencies.txt` | Lista de dependencias Composer con sus propositos |

---

## Carpeta `tests/`

Contiene toda la infraestructura de testing y calidad que no pertenece al codigo del sitio.

### `tests/config/`

| Archivo | Proposito |
|---|---|
| `tests/config/phpcs.xml` | Define que rutas analiza PHPCS y que reglas aplica (Drupal + DrupalPractice) |
| `tests/config/phpstan.neon` | Configuracion de PHPStan: nivel de analisis (5 por defecto), rutas analizadas |
| `tests/config/.lighthouserc.json` | Umbrales de Lighthouse CI (performance >= 0.8, accesibilidad >= 0.9) |
| `tests/config/.pa11yci.json` | Configuracion de pa11y-ci para auditoria de accesibilidad |

### `tests/playwright/`

| Archivo/Carpeta | Proposito |
|---|---|
| `tests/playwright/specs/smoke.spec.ts` | Tests de ejemplo: home, login, formulario |
| `tests/playwright/playwright.config.ts` | Configuracion de Playwright: URL base, navegadores, reintentos |
| `tests/playwright/package.json` | Dependencias de Playwright (separado del package.json raiz) |

### `tests/backstop/`

| Archivo | Proposito |
|---|---|
| `tests/backstop/backstop.json` | Escenarios de regresion visual: URLs, viewports, tolerancia de diferencia |

---

## Carpeta `web/`

El docroot de Drupal. Solo se versionan los archivos propios del proyecto — Drupal core y contrib los aporta Composer.

```
web/
├── modules/
│   ├── contrib/    <- NO se versiona (lo instala Composer)
│   └── custom/     <- SI se versiona (tu codigo)
│       └── drupal_misc/  <- Modulo de ejemplo incluido
└── themes/
    ├── contrib/    <- NO se versiona (lo instala Composer)
    └── custom/     <- SI se versiona (tu codigo)
        └── mi_tema/      <- Tema de ejemplo incluido
```

Ver [Modulo custom drupal-misc](Modulo-custom-drupal-misc) y [Tema custom mi-tema](Tema-custom-mi-tema) para la documentacion de los ejemplos incluidos.

---

## Archivos en la raiz

| Archivo | Proposito |
|---|---|
| `composer.json` | Dependencias PHP del proyecto (Drupal core, Drush, herramientas de dev) |
| `composer.lock` | Version exacta de cada dependencia. Siempre versionar este archivo |
| `package.json` | Dependencias JS del proyecto raiz (ESLint, Stylelint) |
| `pnpm-lock.yaml` | Version exacta de cada dependencia JS |
| `.eslintrc.json` | Reglas globales de ESLint con globals de Drupal (`Drupal`, `drupalSettings`) |
| `.stylelintrc.json` | Reglas de Stylelint usando `stylelint-config-standard` |
| `.gitignore` | Define que NO se versiona: vendor/, web/core/, node_modules/, archivos de usuario |
| `pantheon.yml` | Configuracion especifica para Pantheon (version PHP, solr, etc.) |
| `.editorconfig` | Formato de indentacion y fin de linea para que todos los editores sean consistentes |

---

## Que NO esta versionado (segun `.gitignore`)

Esta lista es importante para entender que se genera automaticamente en cada entorno:

- `/vendor/` — lo instala `composer install`
- `/web/core/` — lo instala `composer install`
- `/web/modules/contrib/` — lo instala `composer install`
- `/web/themes/contrib/` — lo instala `composer install`
- `/node_modules/` y `/tests/playwright/node_modules/` — los instala `pnpm install`
- `/web/sites/default/files/` — archivos subidos por usuarios
- `/web/sites/default/settings.local.php` — settings locales con secretos
- `/web/sites/default/settings.ci.php` — generado por el workflow de CI en cada corrida
- `/coverage.xml` — reporte de cobertura, generado por PHPUnit
- `/tests/playwright/playwright-report/` — generado por Playwright
- `/tests/backstop/bitmaps_test/` — imagenes generadas por BackstopJS en cada corrida

> **Importante:** `tests/backstop/bitmaps_reference/` SI se versiona — son las imagenes "verdad" contra las que se compara BackstopJS. Sin ellas, el test de regresion visual no tiene referencia.

---

Siguiente: [Vision general del pipeline](Pipeline-CI-CD)
