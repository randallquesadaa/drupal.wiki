# Tema custom: mi_tema

**[Home](Home) > Tema custom mi-tema**

`mi_tema` es el tema custom de ejemplo incluido en el pipeline. Su proposito es demostrar la estructura minima de un tema Drupal compatible con ESLint y Stylelint.

En un proyecto real, este tema se reemplazaria por el tema propio del proyecto.

---

## Ubicacion

```
web/themes/custom/mi_tema/
├── mi_tema.info.yml         # Metadata del tema
├── mi_tema.libraries.yml    # Definicion de libraries CSS/JS
├── css/
│   └── style.css            # Estilos del tema
└── js/
    └── mi_tema.js           # JavaScript del tema
```

---

## Archivo `mi_tema.info.yml`

```yaml
name: Mi Tema
type: theme
description: Tema de prueba para el pipeline CI/CD.
core_version_requirement: ^11
base theme: stable9
libraries:
  - mi_tema/global
```

- `base theme: stable9`: hereda de `stable9`, el tema base recomendado para Drupal 11.
- `libraries: - mi_tema/global`: carga la library definida en `mi_tema.libraries.yml` en todas las paginas.

---

## Archivo `mi_tema.libraries.yml`

Define que archivos CSS y JS se cargan y como:

```yaml
global:
  css:
    theme:
      css/style.css: {}
  js:
    js/mi_tema.js: {}
  dependencies:
    - core/drupal
    - core/jquery
```

- `css/theme/`: peso de CSS. Drupal usa pesos para controlar el orden de carga (base → layout → component → state → theme).
- `dependencies: core/drupal`: hace que el objeto `Drupal` este disponible en JS.

---

## JavaScript en Drupal 11 — patrones correctos

El JS de Drupal debe seguir el patron de **Behaviors** para ser compatible con AJAX:

```javascript
// web/themes/custom/mi_tema/js/mi_tema.js
(function ($, Drupal) {
  'use strict';

  Drupal.behaviors.miTema = {
    attach: function (context, settings) {
      // Este codigo se ejecuta al cargar la pagina Y despues de cada request AJAX
      // "context" es el elemento DOM que se inserto (document en carga inicial)
      // "settings" tiene los drupalSettings del backend
    },
    detach: function (context, settings, trigger) {
      // Limpiar event listeners cuando Drupal remueve el contexto
    }
  };

})(jQuery, Drupal);
```

Por que usar Behaviors:
- Se ejecutan automaticamente en carga inicial Y despues de cada update via AJAX.
- Sin Behaviors, el JS que escucha eventos en elementos que se insertan via AJAX no funciona.

---

## CSS en el tema

Drupal no impone ninguna convencion de nombres CSS especifica, pero el pipeline corre Stylelint con `stylelint-config-standard`. Algunas reglas activas:

- **No propiedades duplicadas** en el mismo selector.
- **Unidades validas** para cada propiedad.
- **Comentarios bien formados**.

Las siguientes reglas estan desactivadas en `.stylelintrc.json` porque causan muchos falsos positivos en temas Drupal:
- `selector-class-pattern`: permite clases con cualquier formato (no fuerza BEM ni kebab-case).
- `custom-property-pattern`: permite custom properties con cualquier nombre.
- `no-descending-specificity`: Drupal core tiene muchos casos donde esto seria un falso positivo.

---

## Activar el tema en Drupal

```bash
# Via Drush
ddev exec drush theme:enable mi_tema
ddev exec drush config:set system.theme default mi_tema -y
ddev exec drush cache:rebuild
```

O desde la interfaz: Aparencias → Mi Tema → "Establecer como predeterminado".

---

## Correr linters localmente sobre el tema

```bash
# ESLint
pnpm exec eslint "web/themes/custom/mi_tema/**/*.js"

# Stylelint
pnpm exec stylelint "web/themes/custom/mi_tema/**/*.css"

# Con autofix
pnpm exec eslint --fix "web/themes/custom/mi_tema/**/*.js"
pnpm exec stylelint --fix "web/themes/custom/mi_tema/**/*.css"
```

---

## Reemplazar este tema por uno real

En un proyecto real:

1. Crear el nuevo tema en `web/themes/custom/nombre_real/`.
2. Si el tema tiene su propio `package.json` (para compilar SASS, por ejemplo), los workflows necesitaran un paso adicional para instalarlo y compilarlo.
3. Borrar `mi_tema/` si no se usa.
4. Actualizar la variable `base theme` en el `.info.yml` si se usa un tema base diferente a `stable9` (por ejemplo, `olivero` o un subtheme propio).

### Ejemplo: tema con compilacion SASS

Si el tema usa SASS/SCSS, agregar al workflow `ci.yml` antes del paso de Stylelint:

```yaml
- name: Compilar assets del tema
  working-directory: web/themes/custom/mi_tema
  run: |
    pnpm install --frozen-lockfile
    pnpm run build
```

Y en el `package.json` del tema:
```json
{
  "scripts": {
    "build": "sass src/scss:css --style=compressed"
  }
}
```

---

Relacionado: [Modulo custom drupal-misc](Modulo-custom-drupal-misc)
