# Troubleshooting

**[Home](Home) > Troubleshooting**

Problemas comunes y como resolverlos, organizados por herramienta o etapa del pipeline.

---

## DDEV local

### "Port 80/443 is already in use"

Otro proceso esta usando esos puertos. Identificarlo y detenerlo:

```bash
sudo lsof -i :80
sudo lsof -i :443
```

Detener el proceso conflictivo (suele ser Apache o Nginx local instalado fuera de Docker):
```bash
sudo systemctl stop apache2  # o nginx
ddev start
```

### "Docker is not running"

Abrir Docker Desktop desde las aplicaciones antes de ejecutar `ddev start`.

En Linux, verificar que el servicio Docker este activo:
```bash
sudo systemctl status docker
sudo systemctl start docker
```

### El sitio da error 500 despues de `site-install`

1. Verificar que Drush termino sin errores.
2. Correr cache rebuild:
   ```bash
   ddev exec drush cache:rebuild
   ```
3. Ver los logs de PHP:
   ```bash
   ddev logs
   ```

### `ddev composer install` falla con error de memoria

```bash
ddev exec env COMPOSER_MEMORY_LIMIT=-1 composer install
```

### Error "Class not found" en Drush despues de agregar un modulo

El autoloader de Composer necesita regenerarse:
```bash
ddev composer dump-autoload
ddev exec drush cache:rebuild
```

---

## PHPCS

### "PHP CodeSniffer installed paths are empty"

La instalacion de Coder no registro los estandares de Drupal:
```bash
ddev exec vendor/bin/phpcs --config-set installed_paths vendor/drupal/coder/coder_sniffer
```

### Demasiados errores en la primera corrida

Usar phpcbf para corregir los errores automatizables:
```bash
ddev exec vendor/bin/phpcbf --standard=tests/config/phpcs.xml
```

Luego revisar el resumen para ver cuantos quedan manuales:
```bash
ddev exec vendor/bin/phpcs --standard=tests/config/phpcs.xml --report=summary
```

### PHPCS no escanea un archivo especifico

Verificar que la extension del archivo este en la lista de `phpcs.xml`:
```xml
<arg name="extensions" value="php,module,inc,install,test,profile,theme,info,txt,yml"/>
```

---

## PHPStan

### "Autoload files include path does not exist"

PHPStan no puede encontrar el autoloader de Composer. Verificar que `composer install` se haya corrido y que la ruta en `phpstan.neon` sea correcta:

```yaml
parameters:
  drupal:
    drupal_root: ../../web  # Relativo a tests/config/
```

### Muchos errores en nivel 5 con codigo existente

Bajar el nivel temporalmente:
```yaml
parameters:
  level: 3
```

Subir gradualmente segun se van resolviendo los errores.

### Error: "Reflection error — Class not found"

PHPStan no puede cargar alguna clase. Verificar que los modulos dependientes esten instalados y que `composer install` este completo.

---

## PHPUnit

### "SIMPLETEST_DB not set"

La variable de entorno no esta configurada. Correr PHPUnit con las variables:
```bash
ddev exec env SIMPLETEST_DB="mysql://db:db@db/db" \
  SIMPLETEST_BASE_URL="http://127.0.0.1:8080" \
  vendor/bin/phpunit --bootstrap=web/core/tests/bootstrap.php \
  --configuration=web/core web/modules/custom
```

### "Connection refused" al correr tests de kernel

El servidor Drush no esta corriendo. Antes de los tests:
```bash
ddev exec drush runserver 127.0.0.1:8080 &
sleep 3
```

### Tests fallan con "Table not found" en Kernel tests

Los tests de kernel necesitan instalar el esquema de BD en cada test. Agregar en el test:
```php
protected function setUp(): void {
  parent::setUp();
  $this->installEntitySchema('node');
  $this->installSchema('system', ['sequences']);
}
```

### Xdebug no genera cobertura

En CI, Xdebug se instala con `coverage: xdebug` en `setup-php`. Localmente:
```bash
ddev exec php -m | grep xdebug  # Verificar que esta instalado
ddev xdebug on  # Activarlo en DDEV
```

---

## Playwright

### "Browser not found" al correr tests localmente

Los navegadores de Playwright no estan instalados:
```bash
cd tests/playwright
pnpm exec playwright install --with-deps chromium
```

### Tests fallan con "net::ERR_CONNECTION_REFUSED"

El servidor Drupal no esta corriendo. Verificar:
```bash
# Que el servidor este activo
curl http://127.0.0.1:8080
```

Si no responde, levantar el servidor:
```bash
ddev exec drush runserver 127.0.0.1:8080 &
```

O usar la URL de DDEV:
```bash
BASE_URL=https://drupal.ddev.site pnpm exec playwright test
```

### Tests timeout en CI pero pasan localmente

En CI, el sitio puede tardar mas en responder. Aumentar el timeout en `playwright.config.ts`:
```typescript
use: {
  actionTimeout: 30000,   // 30 segundos por accion
  navigationTimeout: 60000,  // 60 segundos para navegacion
},
```

---

## Lighthouse CI

### Scores bajos en un sitio recien instalado

El sitio recien instalado sin cache optimizado tiene peor performance. Verificar en `settings.ci.php`:
```php
$config['system.performance']['css']['preprocess'] = TRUE;
$config['system.performance']['js']['preprocess'] = TRUE;
```

Si los scores siguen bajos, bajar los umbrales minimos temporalmente en `.lighthouserc.json`.

### "No URL patterns matched"

El servidor no esta respondiendo cuando Lighthouse intenta conectarse. Verificar que `drush runserver` haya arrancado correctamente antes de que Lighthouse corra.

---

## BackstopJS

### "Reference not found" — no hay imagenes de referencia

Es el error mas comun la primera vez. Solucion:
```bash
cd tests/backstop
pnpm dlx backstopjs reference --config=backstop.json
git add bitmaps_reference/
git commit -m "Agregar referencias de BackstopJS"
```

### Demasiados diffs visuales en renders diferentes

Las fuentes del sistema pueden ser diferentes entre la maquina local y CI, causando diffs por renderizado de texto. Subir el umbral de tolerancia:
```json
"misMatchThreshold": 2.0
```

O usar fuentes web embedidas en lugar de fuentes del sistema.

### "Puppeteer browser not found"

```bash
pnpm dlx backstopjs install
```

---

## GitHub Actions

### El workflow no se dispara

Verificar:
1. El archivo `.yml` del workflow esta en `.github/workflows/`.
2. La rama que se pusho esta en el `on.push.branches` del workflow.
3. El YAML es valido (sin errores de indentacion). Validar en `yaml-validator.com`.

### Secret no disponible en el workflow

Los secrets no estan disponibles en workflows disparados desde forks por razones de seguridad. Si el repo es publico y el PR viene de un fork, los secrets estaran vacios. Configurar usando Environments con aprobacion manual para casos de deploy.

### "Resource not accessible by integration" en acciones de Codecov o LHCI

El token esta mal configurado o vencio. Regenerar el token en el servicio correspondiente y actualizar el secret en GitHub.

### Cache de Composer no se usa

El hash de `composer.lock` cambio (se actualizo alguna dependencia), lo que invalida el cache. Esto es correcto — el cache se regenera automaticamente.

---

## Tugboat

### El preview no se crea

Verificar:
1. `.tugboat/config.yml` estaba en el repo antes de abrir el PR.
2. La GitHub App de Tugboat tiene acceso al repositorio.
3. No se alcanzo el limite de previews simultaneos del plan gratuito.

Si el archivo se agrego despues de abrir el PR, cerrar y reabrir el PR.

### Error 500 en el preview de Tugboat

1. Revisar que `trusted_host_patterns` en `.tugboat/settings.tugboat.php` incluya `.tugboatqa.com`.
2. Verificar que `settings.php` incluye el archivo de settings de Tugboat.
3. Ver los logs del build en el dashboard de Tugboat para el error especifico.

### El build de Tugboat falla en `composer install` por memoria

```yaml
# En .tugboat/config.yml
- composer install --no-dev --optimize-autoloader
  COMPOSER_MEMORY_LIMIT=-1
```

O subir el plan de Tugboat para obtener mas RAM por contenedor.

---

## Pantheon deploy

### "Host key verification failed"

El host de Pantheon no esta en `known_hosts`. El workflow ya tiene un paso para resolver esto:
```yaml
- run: ssh-keyscan -p 2222 -H codeserver.dev.UUID.drush.in >> ~/.ssh/known_hosts
```

Verificar que el `PANTHEON_SITE_UUID` en el secret sea correcto.

### "Permission denied (publickey)"

La llave SSH no esta correctamente registrada en Pantheon o el secret `PANTHEON_SSH_KEY` tiene el contenido incorrecto. Verificar:
1. La llave publica esta en Pantheon → Account → SSH Keys.
2. El secret `PANTHEON_SSH_KEY` contiene la llave **privada** completa (incluyendo las lineas `-----BEGIN...-----` y `-----END...-----`).

---

Volver al: [Home](Home)
