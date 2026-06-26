# Previews automaticos por PR con Tugboat

**[Home](Home) > Previews por PR con Tugboat**

---

## Que es Tugboat y por que importa

Todo el pipeline de CI (lint, tests, Lighthouse, BackstopJS) corre **contra codigo**, en un runner efimero de GitHub Actions. Nadie del equipo ve el sitio funcionando.

Tugboat resuelve ese hueco: por cada Pull Request, levanta una **copia completa y funcional del sitio Drupal** (con su propia base de datos) en una URL publica temporal, y la destruye cuando el PR se cierra.

Esto permite que un disenador, un editor de contenido o un Product Manager puedan **ver y tocar** el cambio antes de aprobarlo, sin tener que levantar nada en su maquina.

**Tugboat no es un deploy a produccion.** Es un ambiente efimero de revision. Ver [Opciones de deploy](Deploy) para el deploy real.

---

## Como se diferencia de los workflows de GitHub Actions

| | GitHub Actions | Tugboat |
|---|---|---|
| Cuando corre | Cada push | Cuando se abre o actualiza un PR |
| Que produce | Resultados de tests (pass/fail) | Una URL publica con el sitio funcionando |
| Quien lo usa | Sistemas automatizados | Personas del equipo (disenadores, PMs, QA) |
| Quanto dura | Minutos | Hasta que se cierra el PR |
| Depende de CI | No — corre en paralelo | No — es independiente |

---

## Activar Tugboat paso a paso

### Paso 1: Crear una cuenta en Tugboat

Ir a `dashboard.tugboatqa.com` y crear una cuenta. Tugboat tiene un tier gratuito con limite de previews simultaneos — revisar pricing actual porque cambia con el tiempo.

### Paso 2: Conectar el repositorio

En el dashboard de Tugboat:
1. "Add Project"
2. Elegir GitHub
3. Autorizar la GitHub App de Tugboat
4. Seleccionar el repositorio de Drupal

### Paso 3: Confirmar que `.tugboat/config.yml` esta en la raiz

El archivo debe estar en la **raiz del repositorio** (no dentro de `web/` ni de ninguna subcarpeta). El repo ya lo incluye en la ubicacion correcta: `.tugboat/config.yml`.

### Paso 4: Incluir el settings file de Tugboat

Al final de `web/sites/default/settings.php`, agregar:

```php
if (getenv('TUGBOAT_PREVIEW_ID')) {
  include __DIR__ . '/settings.tugboat.php';
}
```

El propio `config.yml` de este paquete intenta agregar esta linea automaticamente si no la encuentra, pero es mas prolijo tenerla ya en el repo.

### Paso 5: Hacer un PR de prueba

Tugboat va a:
1. Detectar el PR automaticamente via webhook.
2. Construir el preview siguiendo las etapas: `init → update → build → online`.
3. Comentar el link del preview directamente en el Pull Request de GitHub.

---

## Las etapas del build de Tugboat

| Etapa | Cuando corre | Que hace |
|---|---|---|
| `init` | Solo la primera vez | Instala extensiones PHP, configura Apache, linkea el docroot |
| `update` | Cada vez que hay un nuevo commit en el PR | `composer install` |
| `build` | Despues de `update` | Copia settings, instala o actualiza el sitio, arregla permisos de `files/` |
| `online` | Cuando el preview ya esta publico | Smoke test de la home, PHPUnit, Playwright opcional |

Esta separacion es importante para el performance: `init` solo corre una vez (es caro), `update` y `build` corren en cada commit (deben ser rapidos).

---

## El archivo `.tugboat/settings.tugboat.php`

Contiene los settings de Drupal especificos del entorno Tugboat:
- Credenciales de base de datos (apuntan al contenedor MySQL de Tugboat)
- `trusted_host_patterns` configurado para dominios `*.tugboatqa.com`
- Hash salt generado automaticamente por Tugboat
- CSS/JS aggregation activado para que los previews sean representativos

Este archivo NO debe commitearse con secretos reales — Tugboat inyecta sus propias variables de entorno durante el build.

---

## Que cambiar en `.tugboat/config.yml` para tu proyecto

| Que cambiar | Donde |
|---|---|
| Version de PHP | `image: tugboatqa/php:8.5-apache-bookworm` → cambiar `8.5` si tu sitio usa otra version |
| Nombre del docroot | `ln -snf "${TUGBOAT_ROOT}/web" "${DOCROOT}"` → cambiar `web` si tu docroot tiene otro nombre |
| Perfil de instalacion | `drush site-install standard` → cambiar `standard` por tu perfil |
| Version de MariaDB | `image: tugboatqa/mariadb:10.11` → ajustar a la version de tu stack |

---

## Integraciones extra (opcionales, gratis dentro del tier)

En el dashboard de Tugboat → tu proyecto → Settings:

- **Visual Diffs**: compara capturas de pantalla entre el preview y la rama base, marca diferencias visuales automaticamente (similar a BackstopJS pero integrado en Tugboat).
- **Google Lighthouse Integration**: corre Lighthouse contra el preview y reporta el score directo en el PR.

---

## Troubleshooting comun de Tugboat

**El build falla en `composer install` por memoria:**
`COMPOSER_MEMORY_LIMIT=-1` ya esta seteado en el config, pero el contenedor tiene un limite de RAM segun el plan. Reducir dependencias o subir el plan de Tugboat.

**El sitio se instala pero da error 500 en la URL publica:**
Revisar que `trusted_host_patterns` en `settings.tugboat.php` incluya el dominio de Tugboat (`.tugboatqa.com`) y que el include desde `settings.php` este bien configurado.

**El preview no se crea en absoluto:**
Confirmar que `.tugboat/config.yml` estaba en el repo ANTES de abrir el Pull Request. Si se agrego despues, cerrar y reabrir el PR para que Tugboat lo detecte.

**Los cambios en el PR no se reflejan en el preview:**
Tugboat corre `update` y `build` automaticamente con cada nuevo commit al PR. Si el preview muestra codigo viejo, revisar los logs del build en el dashboard de Tugboat.

---

Siguiente: [Adaptar a tu proyecto](Adaptar-a-tu-proyecto)
