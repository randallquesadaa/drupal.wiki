# Configuracion local con DDEV

**[Home](Home) > Configuracion local con DDEV**

Esta pagina explica como levantar el sitio Drupal localmente usando DDEV. Asume que ya tenes instalado Docker y DDEV (ver [Requisitos previos](Requisitos-previos)).

---

## Configuracion del proyecto DDEV

El archivo `.ddev/config.yaml` ya esta configurado en el repo con estos valores:

```yaml
name: drupal
type: drupal11
docroot: web
php_version: "8.5"
webserver_type: nginx-fpm
database:
  type: mariadb
  version: "11.8"
composer_version: "2"
corepack_enable: true
```

Esto significa que DDEV levantara:
- Un contenedor web con PHP 8.5 + Nginx
- Un contenedor de base de datos con MariaDB 11.8
- La URL local sera `https://drupal.ddev.site`

---

## Primer arranque (instalacion desde cero)

### Paso 1: Clonar el repositorio

```bash
git clone https://github.com/TU_USUARIO/TU_REPO.git
cd TU_REPO
```

### Paso 2: Iniciar DDEV

```bash
ddev start
```

Esto descarga las imagenes Docker necesarias (solo la primera vez, puede tardar varios minutos dependiendo de la conexion), levanta los contenedores y configura los certificados HTTPS locales.

Al terminar, va a mostrar algo como:
```
Successfully started drupal
Project can be reached at https://drupal.ddev.site
```

### Paso 3: Instalar dependencias PHP

```bash
ddev composer install
```

Esto instala Drupal core, los modulos de contrib y todas las dependencias de desarrollo (PHPStan, PHPCS, PHPUnit) dentro del contenedor, usando el `composer.lock` del repo.

### Paso 4: Instalar el sitio Drupal

```bash
ddev exec drush site-install standard --account-name=admin --account-pass=admin -y
```

- `standard`: perfil de instalacion. Cambiar por tu perfil real si corresponde.
- `--account-name=admin --account-pass=admin`: usuario y clave del administrador local.
- `-y`: acepta todas las confirmaciones automaticamente.

> **Nota:** Este paso borra y recrea la base de datos. Si ya tenes datos que queres conservar, saltear este paso e ir directo al Paso 5.

### Paso 5: Importar la configuracion

```bash
ddev exec drush config:import -y
```

Esto aplica la configuracion exportada que esta en `web/config/sync/` (o la ruta que tenga tu proyecto).

### Paso 6: Limpiar la cache

```bash
ddev exec drush cache:rebuild
```

### Paso 7: Abrir el sitio

```bash
ddev launch
```

O abrir manualmente `https://drupal.ddev.site` en el navegador.

---

## Comandos de uso diario

### Iniciar y detener

```bash
ddev start       # Levantar los contenedores
ddev stop        # Detener los contenedores (conserva datos)
ddev poweroff    # Detener todos los proyectos DDEV activos
ddev restart     # Reiniciar (equivale a stop + start)
```

### Drush dentro de DDEV

Todos los comandos Drush se ejecutan con el prefijo `ddev exec`:

```bash
ddev exec drush cache:rebuild          # Limpiar cache
ddev exec drush config:import -y       # Importar configuracion
ddev exec drush config:export -y       # Exportar configuracion
ddev exec drush updatedb -y            # Correr actualizaciones de BD
ddev exec drush user:login             # Obtener link de login sin contrasena
ddev exec drush pm:enable MODULO -y    # Activar modulo
ddev exec drush pm:uninstall MODULO -y # Desactivar modulo
```

### Composer dentro de DDEV

```bash
ddev composer require drupal/MODULE    # Agregar modulo
ddev composer update                   # Actualizar dependencias
ddev composer install                  # Instalar del lock file
```

### SSH al contenedor

```bash
ddev ssh          # Entrar al contenedor web como usuario www-data
ddev ssh -s db    # Entrar al contenedor de base de datos
```

### Base de datos

```bash
ddev import-db --file=db.sql.gz   # Importar dump de base de datos
ddev export-db --file=backup.sql  # Exportar la base de datos actual
ddev mysql                         # Abrir cliente MySQL interactivo
```

### Ver logs

```bash
ddev logs             # Logs del servidor web
ddev logs -s db       # Logs de la base de datos
ddev logs -f          # Seguir logs en tiempo real
```

---

## Servidor de desarrollo de PHP (para correr tests locales)

Los tests de PHPUnit necesitan que el sitio este corriendo. Ademas del servidor Nginx de DDEV, podes levantar un servidor de desarrollo de Drush dentro del contenedor:

```bash
ddev exec drush runserver 127.0.0.1:8080
```

Esto levanta un servidor PHP en el puerto 8080 (accesible desde dentro del contenedor). Util para correr los tests E2E y de PHPUnit que necesitan una URL base.

---

## Acceso a herramientas web de DDEV

DDEV incluye algunas herramientas accesibles por el navegador:

| Herramienta | URL |
|---|---|
| Sitio Drupal | `https://drupal.ddev.site` |
| phpMyAdmin | `https://drupal.ddev.site:8036` |
| Mailpit (emails capturados) | `https://drupal.ddev.site:8025` |

---

## Xdebug (depuracion paso a paso)

El archivo `.ddev/config.yaml` tiene Xdebug desactivado por defecto (para no ralentizar el sitio):

```yaml
xdebug_enabled: false
```

Para activarlo temporalmente:
```bash
ddev xdebug on
# ... hacer debugging ...
ddev xdebug off
```

Configurar tu IDE para escuchar en el puerto 9003 (puerto por defecto de Xdebug).

---

## Problemas comunes al iniciar

**Error: "port 80/443 already in use"**

Otro proceso esta usando esos puertos. Revisar con:
```bash
sudo lsof -i :80
sudo lsof -i :443
```
Detener el proceso conflictivo (puede ser Apache o Nginx local) y volver a correr `ddev start`.

**Error: "Docker is not running"**

Docker Desktop no esta iniciado. Abrirlo desde las aplicaciones antes de correr `ddev start`.

**El sitio da error 500 despues de `site-install`**

Probablemente falta un `cache:rebuild`:
```bash
ddev exec drush cache:rebuild
```

---

Siguiente: [Estructura del proyecto](Estructura-del-proyecto)
