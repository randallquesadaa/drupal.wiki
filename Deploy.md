# Opciones de deploy

**[Home](Home) > Opciones de deploy**

El repositorio incluye cinco workflows de deploy, uno por cada plataforma de hosting comun. Solo debe activarse uno — los demas se borran o deshabilitan.

---

## Como elegir

| Archivo | Para que hosting | Estado en el repo |
|---|---|---|
| `deploy-pantheon.yml` | Pantheon | **Activo** (sin `.example`) |
| `deploy-ssh-generico.yml.example` | VPS propio, hosting tradicional | Deshabilitado |
| `deploy-acquia.yml.example` | Acquia Cloud | Deshabilitado |
| `deploy-platformsh.yml.example` | Platform.sh / Upsun | Deshabilitado |
| `deploy-lagoon.yml.example` | Lagoon (amazee.io) | Deshabilitado |

Los archivos `.example` estan deshabilitados porque GitHub Actions solo reconoce archivos con extension `.yml`. Para activar uno:
```bash
mv .github/workflows/deploy-acquia.yml.example .github/workflows/deploy-acquia.yml
```

Para borrar los que no se usan (recomendado):
```bash
rm .github/workflows/deploy-ssh-generico.yml.example
rm .github/workflows/deploy-acquia.yml.example
rm .github/workflows/deploy-platformsh.yml.example
rm .github/workflows/deploy-lagoon.yml.example
```

---

## Cuando dispara el deploy

Todos los workflows de deploy estan configurados para dispararse cuando:
1. El workflow `CI` termina exitosamente en la rama `main`.
2. Se dispara manualmente desde GitHub UI (via `workflow_dispatch`).

```yaml
on:
  workflow_run:
    workflows: ["CI"]
    types: [completed]
    branches: [main]
  workflow_dispatch:
```

Esto garantiza que nada se deploya si los tests fallaron.

---

## Opcion 1: Pantheon (`deploy-pantheon.yml`)

### Que hace

1. Corre `composer install --no-dev` para produccion.
2. Configura la clave SSH para conectarse a Pantheon.
3. Crea una rama temporal `pantheon-deploy` que incluye `vendor/`, `web/core/` y todo lo que normalmente esta en `.gitignore` — Pantheon no corre `composer install`, necesita el codigo completo.
4. Hace `git push` al repositorio de Pantheon (ambiente `dev`).
5. Instala Terminus (la CLI de Pantheon).
6. Corre las tareas post-deploy: `updatedb`, `config-import`, `cache-rebuild`.
7. Promueve `dev → test → live` automaticamente.
8. Crea un backup de la BD en `live` antes de promover.

### Secrets necesarios

Configurar en **GitHub → Settings → Secrets and variables → Actions**:

| Secret | Como obtenerlo |
|---|---|
| `PANTHEON_SSH_KEY` | Generar una llave SSH, registrar la publica en Pantheon → Account → SSH Keys, poner la privada aqui |
| `PANTHEON_SITE_UUID` | Pantheon Dashboard → tu sitio → Connection Info |
| `TERMINUS_TOKEN` | Pantheon → Account → Machine Tokens → "Create Machine Token" |

### Variable en el workflow

En `deploy-pantheon.yml`, cambiar:
```yaml
env:
  TERMINUS_SITE: drupal-placeholder  # Cambiar por el machine name real del sitio
```

El machine name se ve con: `terminus site:list`

### Requisitos previos en Pantheon

1. El sitio debe estar en **modo Git**: Dashboard → Dev → Connection Mode → Git.
2. La SSH key debe estar registrada: Account → SSH Keys.
3. El Machine Token debe estar creado: Account → Machine Tokens.

### Promover manualmente vs. automaticamente

El workflow actual promueve automaticamente `dev → test → live`. Si se prefiere control manual, borrar o comentar los pasos:
- "Promover dev -> test"
- "Backup de base de datos en live"
- "Promover test -> live"

---

## Opcion 2: SSH Generico (`deploy-ssh-generico.yml.example`)

Para servidores VPS o hosting tradicional con acceso SSH.

### Que hace

Usa `rsync` para sincronizar el codigo al servidor remoto, luego ejecuta comandos post-deploy via SSH.

### Activar

```bash
mv .github/workflows/deploy-ssh-generico.yml.example .github/workflows/deploy-ssh-generico.yml
```

### Secrets necesarios

| Secret | Descripcion |
|---|---|
| `DEPLOY_SSH_KEY` | Contenido completo de la llave privada SSH (sin passphrase) |
| `DEPLOY_HOST` | IP o dominio del servidor |
| `DEPLOY_USER` | Usuario SSH |
| `DEPLOY_PATH` | Ruta absoluta del directorio del sitio en el servidor |

### Generar la llave SSH

```bash
# Generar llave sin passphrase
ssh-keygen -t ed25519 -C "github-actions-deploy" -f deploy_key -N ""

# La llave publica va al servidor:
ssh-copy-id -i deploy_key.pub usuario@servidor

# La llave privada va como secret DEPLOY_SSH_KEY en GitHub:
cat deploy_key
```

---

## Opcion 3: Acquia (`deploy-acquia.yml.example`)

### Que hace

Similar a Pantheon: crea una rama con `vendor/` y `web/core/` incluidos, hace push al repositorio de Acquia.

### Activar

```bash
mv .github/workflows/deploy-acquia.yml.example .github/workflows/deploy-acquia.yml
```

### Secrets necesarios

| Secret | Como obtenerlo |
|---|---|
| `ACQUIA_SSH_KEY` | Generar SSH key, registrar la publica en Acquia → Account → SSH Keys |
| `ACQUIA_GIT_URL` | Acquia Dashboard → Environments → View git information |

---

## Opcion 4: Platform.sh (`deploy-platformsh.yml.example`)

### Que hace

Usa la CLI de Platform.sh para hacer push al ambiente de produccion.

### Activar

```bash
mv .github/workflows/deploy-platformsh.yml.example .github/workflows/deploy-platformsh.yml
```

### Secrets necesarios

| Secret | Como obtenerlo |
|---|---|
| `PLATFORMSH_CLI_TOKEN` | Platform.sh Console → Account → API Tokens |
| `PLATFORMSH_SSH_KEY` | Generar SSH key, registrar en Platform.sh Console → Account → SSH Keys |
| `PLATFORMSH_PROJECT_ID` | Platform.sh Console → tu proyecto → Settings |

---

## Opcion 5: Lagoon (`deploy-lagoon.yml.example`)

### Que hace

Usa la API GraphQL de Lagoon para hacer deploy.

### Activar

```bash
mv .github/workflows/deploy-lagoon.yml.example .github/workflows/deploy-lagoon.yml
```

### Secrets necesarios

| Secret | Como obtenerlo |
|---|---|
| `LAGOON_API_TOKEN` | Lagoon UI → tu usuario → Create API Token |
| `LAGOON_PROJECT_NAME` | Nombre del proyecto en Lagoon |

---

## Alternativa mas simple: integracion nativa del hosting

Si no se necesita control fino sobre cuando se deploya, la alternativa mas simple es:

1. Configurar la integracion nativa de GitHub en el dashboard del hosting (boton "Connect" o similar).
2. Usar **branch protection rules** en GitHub (Settings → Branches → Add rule en `main`) para exigir que el workflow `CI` pase antes de poder hacer merge.

De esta forma, nada llega a `main` sin pasar los checks, y el hosting deploya automaticamente sin necesidad de mantener un workflow de deploy.

---

Siguiente: [Previews por PR con Tugboat](Tugboat-Previews)
