# Tests PHPUnit (Unit y Kernel)

**[Home](Home) > Tests PHPUnit**

---

## Que se testea con PHPUnit

PHPUnit en Drupal tiene tres tipos de tests. Este pipeline configura y corre dos de ellos:

| Tipo | Que es | Base de datos | Drupal bootstrapped |
|---|---|---|---|
| **Unit** | Testea clases PHP puras en aislamiento | No | No |
| **Kernel** | Testea integracion con servicios de Drupal | Si (SQLite o MySQL) | Parcialmente |
| Functional | Testea el sitio completo via HTTP | Si | Si (completo) |

Los tests Functional no estan configurados en este pipeline por su alto costo en tiempo. Se recomienda cubrirlos con Playwright (E2E) en cambio.

---

## Donde viven los tests

Los tests van dentro del modulo o tema que testean, bajo `tests/src/`:

```
web/modules/custom/drupal_misc/
└── tests/
    └── src/
        └── Unit/
            └── MiscHelperTest.php
```

Drupal requiere esta estructura para que el autoloader de PHPUnit los encuentre.

---

## Ejemplo de test incluido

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

Este test verifica la clase `MiscHelper::add()`. Es un test unitario puro: no necesita Drupal ni base de datos.

---

## Correr tests localmente

### Requisitos

Los tests necesitan:
1. El sitio instalado (para que el bootstrap de Drupal funcione)
2. Las variables de entorno `SIMPLETEST_DB` y `SIMPLETEST_BASE_URL`

### Con DDEV (recomendado)

```bash
# Levantar el servidor de desarrollo de Drush
ddev exec drush runserver 127.0.0.1:8080 &

# Correr todos los tests en modulos y temas custom
ddev exec env SIMPLETEST_DB="mysql://db:db@db/db" \
  SIMPLETEST_BASE_URL="http://127.0.0.1:8080" \
  vendor/bin/phpunit \
  --bootstrap=web/core/tests/bootstrap.php \
  --configuration=web/core \
  web/modules/custom web/themes/custom
```

> Dentro de DDEV, las credenciales de BD son `db:db@db/db` (usuario:pass@host/nombre).

### Solo tests unitarios (sin BD)

Los tests de tipo `Unit` no necesitan base de datos ni `SIMPLETEST_DB`:

```bash
ddev exec vendor/bin/phpunit \
  --bootstrap=web/core/tests/bootstrap.php \
  --configuration=web/core \
  --testsuite=unit \
  web/modules/custom
```

### Correr un test especifico

```bash
ddev exec env SIMPLETEST_DB="mysql://db:db@db/db" \
  SIMPLETEST_BASE_URL="http://127.0.0.1:8080" \
  vendor/bin/phpunit \
  --bootstrap=web/core/tests/bootstrap.php \
  --configuration=web/core \
  --filter=MiscHelperTest
```

### Correr tests de un modulo especifico

```bash
ddev exec env SIMPLETEST_DB="mysql://db:db@db/db" \
  SIMPLETEST_BASE_URL="http://127.0.0.1:8080" \
  vendor/bin/phpunit \
  --bootstrap=web/core/tests/bootstrap.php \
  --configuration=web/core \
  web/modules/custom/drupal_misc
```

---

## Como funciona en CI

En `ci.yml`, el job `build-and-test` corre PHPUnit con estas configuraciones:

```yaml
env:
  SIMPLETEST_DB: "mysql://drupal:drupal@127.0.0.1:3306/drupal"
  SIMPLETEST_BASE_URL: "http://127.0.0.1:8080"

steps:
  - name: PHPUnit (custom modules)
    run: |
      vendor/bin/phpunit \
        --bootstrap="${{ env.DRUPAL_ROOT }}/core/tests/bootstrap.php" \
        --configuration="${{ env.DRUPAL_ROOT }}/core" \
        --coverage-clover=coverage.xml \
        "${{ env.DRUPAL_ROOT }}/modules/custom" \
        "${{ env.DRUPAL_ROOT }}/themes/custom"
```

La flag `--coverage-clover=coverage.xml` genera el reporte de cobertura que luego se sube a Codecov. Requiere la extension Xdebug, que se instala en ese job con `coverage: xdebug`.

---

## Cobertura de codigo con Codecov

### Que es

Codecov es un servicio que recibe el reporte de cobertura (`coverage.xml`) y muestra metricas de que porcentaje del codigo esta cubierto por tests. Es gratuito para repos publicos.

### Como configurarlo

1. Ir a `codecov.io` e iniciar sesion con GitHub.
2. Agregar el repositorio.
3. Copiar el token y guardarlo como secret `CODECOV_TOKEN` en GitHub.

En `ci.yml` ya esta el paso configurado:

```yaml
- name: Subir cobertura a Codecov
  uses: codecov/codecov-action@v4
  with:
    token: ${{ secrets.CODECOV_TOKEN }}
    files: coverage.xml
    fail_ci_if_error: false  # Cambiar a true para que bloquee el merge
```

Con `fail_ci_if_error: false`, si Codecov falla (por ejemplo, por un problema de red), el pipeline no falla. Cambiarlo a `true` si se quiere que sea obligatorio.

### Umbral minimo de cobertura

Para agregar un umbral minimo (por ejemplo, 80% de cobertura), crear un archivo `codecov.yml` en la raiz del repo:

```yaml
coverage:
  status:
    project:
      default:
        target: 80%
        threshold: 2%
```

---

## Agregar tests a un modulo custom

### Estructura de archivos

Para un modulo `mi_modulo`:

```
web/modules/custom/mi_modulo/
├── mi_modulo.info.yml
├── mi_modulo.module
├── src/
│   └── MiClase.php
└── tests/
    └── src/
        ├── Unit/
        │   └── MiClaseTest.php      # Tests unitarios
        └── Kernel/
            └── MiClaseKernelTest.php  # Tests de kernel
```

### Template de test unitario

```php
<?php

namespace Drupal\Tests\mi_modulo\Unit;

use Drupal\mi_modulo\MiClase;
use Drupal\Tests\UnitTestCase;

/**
 * @coversDefaultClass \Drupal\mi_modulo\MiClase
 * @group mi_modulo
 */
class MiClaseTest extends UnitTestCase {

  /**
   * @covers ::miMetodo
   */
  public function testMiMetodo(): void {
    $objeto = new MiClase();
    $this->assertEquals('resultado esperado', $objeto->miMetodo());
  }

}
```

### Template de test de kernel

```php
<?php

namespace Drupal\Tests\mi_modulo\Kernel;

use Drupal\KernelTests\KernelTestBase;

/**
 * @group mi_modulo
 */
class MiClaseKernelTest extends KernelTestBase {

  protected static $modules = ['mi_modulo', 'system'];

  protected function setUp(): void {
    parent::setUp();
    $this->installEntitySchema('user');
  }

  public function testAlgo(): void {
    $servicio = $this->container->get('mi_modulo.mi_servicio');
    $this->assertNotNull($servicio);
  }

}
```

---

## El `settings.ci.php` — configuracion para CI

El archivo `docs/settings.ci.php.example` es el template de settings que usa CI para conectarse a la base de datos del servicio MySQL del workflow.

En el workflow, se copia automaticamente si no existe:
```yaml
- name: Copiar settings.ci.php
  run: |
    if [ ! -f "${{ env.DRUPAL_ROOT }}/sites/default/settings.ci.php" ]; then
      cp docs/settings.ci.php.example "${{ env.DRUPAL_ROOT }}/sites/default/settings.ci.php"
    fi
```

Para que esto funcione en tu proyecto, agregar al final de `web/sites/default/settings.php`:

```php
if (getenv('CI')) {
  include __DIR__ . '/settings.ci.php';
}
```

Ver el archivo completo en `docs/settings.ci.php.example`.

---

Siguiente: [Tests E2E con Playwright](Tests-E2E-Playwright)
