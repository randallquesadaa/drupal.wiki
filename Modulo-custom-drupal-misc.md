# Modulo custom: drupal_misc

**[Home](Home) > Modulo custom drupal-misc**

`drupal_misc` es el modulo custom de ejemplo incluido en el pipeline. Su proposito es demostrar la estructura correcta de un modulo Drupal compatible con las herramientas de calidad del pipeline (PHPCS, PHPStan, PHPUnit).

En un proyecto real, este modulo se reemplazaria por los modulos propios del proyecto.

---

## Ubicacion

```
web/modules/custom/drupal_misc/
├── drupal_misc.info.yml        # Metadata del modulo
├── drupal_misc.module          # Hook implementations (vacio por ahora)
├── src/
│   └── Helper/
│       └── MiscHelper.php      # Clase de utilidad de ejemplo
└── tests/
    └── src/
        └── Unit/
            └── MiscHelperTest.php  # Test unitario de ejemplo
```

---

## Archivo `drupal_misc.info.yml`

```yaml
name: Drupal Misc
type: module
description: Modulo de prueba para el pipeline CI/CD.
package: Custom
core_version_requirement: ^11
```

La clave `core_version_requirement: ^11` indica que el modulo requiere Drupal 11 o superior.

---

## Clase `MiscHelper`

`web/modules/custom/drupal_misc/src/Helper/MiscHelper.php`:

```php
<?php

declare(strict_types=1);

namespace Drupal\drupal_misc\Helper;

class MiscHelper {

  public function add(int $a, int $b): int {
    return $a + $b;
  }

}
```

Es una clase simple que muestra:
- Declaracion de tipos estrictos (`declare(strict_types=1)`)
- Namespace correcto de Drupal (`Drupal\nombre_del_modulo\...`)
- Type hints en parametros y retorno (requerido por PHPStan nivel 5)

---

## Test unitario `MiscHelperTest`

`web/modules/custom/drupal_misc/tests/src/Unit/MiscHelperTest.php`:

```php
<?php

namespace Drupal\Tests\drupal_misc\Unit;

use Drupal\drupal_misc\Helper\MiscHelper;
use Drupal\Tests\UnitTestCase;

class MiscHelperTest extends UnitTestCase {

  public function testAdd(): void {
    $helper = new MiscHelper();
    $this->assertEquals(5, $helper->add(2, 3));
  }

}
```

Puntos clave de la estructura del test:
- **Namespace**: `Drupal\Tests\{nombre_modulo}\Unit` — requerido por Drupal para que PHPUnit lo encuentre.
- **Extiende**: `UnitTestCase` — la clase base de Drupal para tests unitarios.
- **Metodo de test**: prefijado con `test` o usando la anotacion `@test`.

---

## Como agregar funcionalidad al modulo

### Agregar un servicio de Drupal

1. Crear la clase del servicio en `src/`:

```php
// web/modules/custom/drupal_misc/src/Service/MiServicio.php
<?php

declare(strict_types=1);

namespace Drupal\drupal_misc\Service;

class MiServicio {

  public function hacerAlgo(string $input): string {
    return strtoupper($input);
  }

}
```

2. Registrar el servicio en `drupal_misc.services.yml`:

```yaml
services:
  drupal_misc.mi_servicio:
    class: Drupal\drupal_misc\Service\MiServicio
```

3. Usar el servicio:

```php
\Drupal::service('drupal_misc.mi_servicio')->hacerAlgo('texto');
```

### Agregar un hook

En `drupal_misc.module`:

```php
<?php

/**
 * Implements hook_help().
 */
function drupal_misc_help($route_name, RouteMatchInterface $route_match) {
  if ($route_name === 'help.page.drupal_misc') {
    return '<p>Modulo de utilidades.</p>';
  }
}
```

---

## Como correr el linter y los tests sobre este modulo

```bash
# PHPCS
ddev exec vendor/bin/phpcs --standard=tests/config/phpcs.xml web/modules/custom/drupal_misc/

# PHPStan
ddev exec vendor/bin/phpstan analyse --configuration=tests/config/phpstan.neon web/modules/custom/drupal_misc/

# PHPUnit — solo este modulo
ddev exec env SIMPLETEST_DB="mysql://db:db@db/db" \
  SIMPLETEST_BASE_URL="http://127.0.0.1:8080" \
  vendor/bin/phpunit \
  --bootstrap=web/core/tests/bootstrap.php \
  --configuration=web/core \
  web/modules/custom/drupal_misc
```

---

## Reemplazar este modulo por uno real

En un proyecto real, el proceso seria:

1. Crear el nuevo modulo en `web/modules/custom/nombre_real/`.
2. Opcionalmente borrar `drupal_misc/` si no se usa.
3. Actualizar las rutas en `tests/config/phpcs.xml` y `phpstan.neon` si se agregaron nuevas carpetas (aunque si todo esta dentro de `web/modules/custom/`, no hace falta cambiar nada).
4. Agregar tests en `tests/src/Unit/` o `tests/src/Kernel/` dentro del modulo.

---

Relacionado: [Tema custom mi-tema](Tema-custom-mi-tema)
