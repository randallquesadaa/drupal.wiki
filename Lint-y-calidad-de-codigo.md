# Lint y calidad de codigo

**[Home](Home) > Lint y calidad de codigo**

El primer job del pipeline (`lint`) corre cuatro herramientas de analisis estatico y estilo. Son las mas baratas de correr (segundos) y detectan la mayoria de los errores comunes antes de que lleguen a CI pesado.

---

## PHP CodeSniffer (PHPCS)

### Que hace

Verifica que el codigo PHP siga los estandares de codificacion de Drupal. Dos estandares activos:
- `Drupal`: indentacion, espaciado, formato de docblocks, nombres de variables.
- `DrupalPractice`: mejores practicas especificas de Drupal (hooks, use statements, etc.).

### Archivo de configuracion

`tests/config/phpcs.xml`:

```xml
<?xml version="1.0"?>
<ruleset name="Drupal site custom standard">
  <file>../../web/modules/custom</file>
  <file>../../web/themes/custom</file>

  <arg name="extensions" value="php,module,inc,install,test,profile,theme,info,txt,yml"/>
  <arg name="colors"/>
  <arg value="sp"/>

  <rule ref="Drupal"/>
  <rule ref="DrupalPractice"/>

  <exclude-pattern>*/node_modules/*</exclude-pattern>
  <exclude-pattern>*/vendor/*</exclude-pattern>
  <exclude-pattern>*.min.js</exclude-pattern>
  <exclude-pattern>*.min.css</exclude-pattern>
</ruleset>
```

### Correr localmente

```bash
# Verificar errores
vendor/bin/phpcs --standard=tests/config/phpcs.xml

# Ver resumen (sin detalle de cada linea)
vendor/bin/phpcs --standard=tests/config/phpcs.xml --report=summary

# Corregir automaticamente los errores que PHPCS puede arreglar solo
vendor/bin/phpcbf --standard=tests/config/phpcs.xml

# Ver solo errores en un archivo especifico
vendor/bin/phpcs --standard=tests/config/phpcs.xml web/modules/custom/mi_modulo/
```

Dentro de DDEV:
```bash
ddev exec vendor/bin/phpcs --standard=tests/config/phpcs.xml
ddev exec vendor/bin/phpcbf --standard=tests/config/phpcs.xml
```

### Que cambiar para tu proyecto

En `tests/config/phpcs.xml`, ajustar las rutas `<file>` si tu docroot no es `web/`:
```xml
<file>../../TU_DOCROOT/modules/custom</file>
<file>../../TU_DOCROOT/themes/custom</file>
```

Para agregar excepciones a reglas especificas:
```xml
<rule ref="Drupal.Commenting.FunctionComment.Missing">
  <severity>0</severity>
</rule>
```

---

## PHPStan

### Que hace

Analisis estatico de PHP: detecta errores de tipos, metodos inexistentes, variables sin definir y otras inconsistencias sin ejecutar el codigo. Usa el plugin `mglaman/phpstan-drupal` que conoce la API de Drupal.

### Archivo de configuracion

`tests/config/phpstan.neon`:

```yaml
parameters:
  level: 5            # 0 (minimo) a 9 (maximo estricto)
  paths:
    - ../../web/modules/custom
    - ../../web/themes/custom
  drupal:
    drupal_root: ../../web
  excludePaths:
    - */tests/fixtures/*
    - */node_modules/*
```

### Correr localmente

```bash
vendor/bin/phpstan analyse --configuration=tests/config/phpstan.neon

# Ver mas detalle de cada error
vendor/bin/phpstan analyse --configuration=tests/config/phpstan.neon --error-format=table

# Solo analizar un archivo
vendor/bin/phpstan analyse --configuration=tests/config/phpstan.neon web/modules/custom/mi_modulo/src/
```

Dentro de DDEV:
```bash
ddev exec vendor/bin/phpstan analyse --configuration=tests/config/phpstan.neon
```

### Ignorar errores puntuales

Si PHPStan reporta un falso positivo que no podes resolver:

En el codigo PHP:
```php
/** @phpstan-ignore-next-line */
$variable = algo_que_phpstan_no_entiende();
```

En `phpstan.neon` para errores generales:
```yaml
parameters:
  ignoreErrors:
    - '#Call to an undefined method Drupal\\Core\\Entity\\EntityInterface::#'
```

### Que cambiar para tu proyecto

En `phpstan.neon`:
- `level`: empezar en 4 o 5 para un proyecto Drupal existente. Subir gradualmente.
- `paths`: ajustar si tus modulos no estan en `web/modules/custom`.
- `drupal.drupal_root`: ajustar si tu docroot no es `web/`.

---

## ESLint

### Que hace

Analisis estatico de JavaScript. Detecta errores de sintaxis, variables sin usar y otros problemas comunes.

### Archivo de configuracion

`.eslintrc.json`:

```json
{
  "root": true,
  "env": {
    "browser": true,
    "es2021": true,
    "jquery": true
  },
  "globals": {
    "Drupal": "readonly",
    "drupalSettings": "readonly",
    "drupalTranslations": "readonly",
    "_": "readonly"
  },
  "extends": ["eslint:recommended"],
  "rules": {
    "no-unused-vars": "warn",
    "no-console": "warn"
  }
}
```

Los `globals` declarados (`Drupal`, `drupalSettings`, etc.) son variables globales que Drupal inyecta — sin declararlas, ESLint las reportaria como variables no definidas.

### Correr localmente

Primero instalar dependencias JS:
```bash
pnpm install
```

Luego:
```bash
# Analizar JS de modulos y temas custom
pnpm exec eslint "web/modules/custom/**/*.js" "web/themes/custom/**/*.js"

# Con autofix
pnpm exec eslint --fix "web/modules/custom/**/*.js"

# Analizar un archivo especifico
pnpm exec eslint web/themes/custom/mi_tema/js/mi_tema.js
```

### Que cambiar para tu proyecto

Si tu tema usa TypeScript o tiene una config propia, podrias necesitar un `.eslintrc.json` especifico dentro del tema. El archivo raiz aplica a todos los JS en `web/modules/custom/` y `web/themes/custom/`.

---

## Stylelint

### Que hace

Analisis de CSS y SCSS. Detecta errores de sintaxis, propiedades invalidas, duplicados y aplica convenciones de estilo.

### Archivo de configuracion

`.stylelintrc.json`:

```json
{
  "extends": "stylelint-config-standard",
  "rules": {
    "selector-class-pattern": null,
    "custom-property-pattern": null,
    "no-descending-specificity": null
  }
}
```

Las reglas desactivadas (`null`) son las que causarian mas falsos positivos en un tema Drupal tipico con nombres de clases propios.

### Correr localmente

```bash
pnpm exec stylelint "web/themes/custom/**/*.{css,scss}"

# Con autofix
pnpm exec stylelint --fix "web/themes/custom/**/*.{css,scss}"

# Archivo especifico
pnpm exec stylelint web/themes/custom/mi_tema/css/style.css
```

### Que cambiar para tu proyecto

Si tu tema usa SASS con imports y variables avanzadas, puede necesitar el plugin `stylelint-scss`:
```bash
pnpm add -D stylelint-scss
```

Y en `.stylelintrc.json`:
```json
{
  "extends": ["stylelint-config-standard-scss"],
  "plugins": ["stylelint-scss"]
}
```

---

## Flujo recomendado antes de cada commit

Correr estas herramientas antes de pushear evita que el pipeline falle en CI:

```bash
# 1. Corregir errores de estilo PHP automaticamente
ddev exec vendor/bin/phpcbf --standard=tests/config/phpcs.xml

# 2. Verificar que no queden errores manuales de PHPCS
ddev exec vendor/bin/phpcs --standard=tests/config/phpcs.xml

# 3. Verificar PHPStan
ddev exec vendor/bin/phpstan analyse --configuration=tests/config/phpstan.neon

# 4. Corregir y verificar JS
pnpm exec eslint --fix "web/modules/custom/**/*.js" "web/themes/custom/**/*.js"

# 5. Corregir y verificar CSS
pnpm exec stylelint --fix "web/themes/custom/**/*.{css,scss}"
```

---

Siguiente: [Tests PHPUnit](Tests-PHPUnit)
