# Secrets de GitHub

**[Home](Home) > Secrets de GitHub**

Los secrets son valores sensibles (tokens, llaves SSH, passwords) que los workflows necesitan pero que no pueden estar en el codigo. Se configuran en GitHub y GitHub los inyecta como variables de entorno durante la ejecucion de los workflows.

---

## Como configurar un secret

1. Ir al repositorio en GitHub.
2. Hacer clic en **Settings**.
3. En el menu lateral: **Secrets and variables → Actions**.
4. Hacer clic en **New repository secret**.
5. Ingresar el nombre y el valor del secret.
6. Hacer clic en **Add secret**.

---

## Tabla completa de secrets

### Opcionales pero recomendados (para ci.yml)

| Secret | Descripcion | Obligatorio |
|---|---|---|
| `CODECOV_TOKEN` | Token para subir la cobertura de PHPUnit a Codecov. Obtener en `codecov.io` despues de conectar el repo. | Opcional — sin el, el paso de Codecov se saltea silenciosamente |
| `LHCI_GITHUB_APP_TOKEN` | Token para que Lighthouse CI comente los scores en el PR. Obtener instalando la GitHub App de LHCI en el repo. | Opcional — sin el, Lighthouse corre igual pero no comenta en el PR |
| `SONAR_TOKEN` | SonarCloud — solo si se habilita SonarCloud manualmente (no esta en los workflows por defecto). | Opcional |

---

### Deploy por SSH generico (`deploy-ssh-generico.yml`)

| Secret | Descripcion | Como obtenerlo |
|---|---|---|
| `DEPLOY_SSH_KEY` | Contenido completo de la llave privada SSH, sin passphrase | `ssh-keygen -t ed25519 -f deploy_key -N ""; cat deploy_key` |
| `DEPLOY_HOST` | IP o dominio del servidor | Panel de tu hosting |
| `DEPLOY_USER` | Usuario SSH | Panel de tu hosting |
| `DEPLOY_PATH` | Ruta absoluta del directorio del sitio en el servidor | Ej: `/var/www/html/mi-sitio` |

**Preparacion del servidor:**
```bash
# En el servidor, agregar la llave publica al usuario que hace el deploy
cat deploy_key.pub >> ~/.ssh/authorized_keys
```

---

### Deploy a Pantheon (`deploy-pantheon.yml`)

| Secret | Descripcion | Como obtenerlo |
|---|---|---|
| `PANTHEON_SSH_KEY` | Contenido completo de la llave privada SSH | Generar SSH key, registrar la publica en Pantheon → Account → SSH Keys |
| `PANTHEON_SITE_UUID` | UUID unico del sitio en Pantheon | Dashboard de Pantheon → tu sitio → Connection Info |
| `TERMINUS_TOKEN` | Machine Token para la CLI Terminus | Pantheon → Account → Machine Tokens → "Create Machine Token" |

**Generar la llave SSH para Pantheon:**
```bash
ssh-keygen -t ed25519 -C "github-actions-pantheon" -f pantheon_key -N ""
# Copiar pantheon_key.pub a Pantheon Account → SSH Keys
# Guardar contenido de pantheon_key como secret PANTHEON_SSH_KEY
```

---

### Deploy a Acquia (`deploy-acquia.yml.example`)

| Secret | Descripcion | Como obtenerlo |
|---|---|---|
| `ACQUIA_SSH_KEY` | Contenido completo de la llave privada SSH | Generar SSH key, registrar la publica en Acquia → Account → SSH Keys |
| `ACQUIA_GIT_URL` | URL del repositorio Git de Acquia | Acquia Dashboard → Environments → View git information |

---

### Deploy a Platform.sh (`deploy-platformsh.yml.example`)

| Secret | Descripcion | Como obtenerlo |
|---|---|---|
| `PLATFORMSH_CLI_TOKEN` | API Token de Platform.sh | Platform.sh Console → Account Settings → API Tokens |
| `PLATFORMSH_SSH_KEY` | Contenido completo de la llave privada SSH | Generar SSH key, registrar la publica en Platform.sh Console → Account → SSH Keys |
| `PLATFORMSH_PROJECT_ID` | ID del proyecto | Platform.sh Console → tu proyecto → Settings → General |

---

### Deploy a Lagoon (`deploy-lagoon.yml.example`)

| Secret | Descripcion | Como obtenerlo |
|---|---|---|
| `LAGOON_API_TOKEN` | Token de la API GraphQL de Lagoon | Lagoon UI → tu usuario → User Settings → Create API Token |
| `LAGOON_PROJECT_NAME` | Nombre del proyecto en Lagoon | Lagoon UI → tu proyecto |

---

## Secrets vs. Variables

Ademas de secrets (valores ocultos), GitHub Actions tambien tiene **variables** (valores visibles, no sensibles). Se configuran en **Settings → Secrets and variables → Actions → Variables**.

Se podria usar una variable (en lugar de hardcodear en el workflow) para cosas como el nombre del sitio en Pantheon:

En GitHub como Variable: `TERMINUS_SITE = mi-sitio-drupal`

En el workflow:
```yaml
env:
  TERMINUS_SITE: ${{ vars.TERMINUS_SITE }}
```

---

## Buenas practicas con secrets

1. **Nunca imprimir secrets en los logs.** GitHub Actions los enmascara automaticamente, pero si se los formatea de alguna forma, podrian escaparse.

2. **Rotar periodicamente.** Especialmente los tokens de deploy — si un token se compromete, tener la capacidad de revocarlo y reemplazarlo rapidamente.

3. **Principio de minimo privilegio.** El usuario SSH de deploy deberia tener solo los permisos necesarios para copiar archivos y correr Drush, no acceso root.

4. **Separar secrets por entorno.** Usar **Environments** de GitHub Actions para tener secrets separados de staging y produccion, y requerir aprobacion manual para deploys a produccion.

---

## Como verificar que un secret esta funcionando

Agregar temporalmente un paso al workflow que confirme que la variable no esta vacia (sin imprimirla):

```yaml
- name: Verificar secret
  run: |
    if [ -z "${{ secrets.CODECOV_TOKEN }}" ]; then
      echo "CODECOV_TOKEN esta vacio"
    else
      echo "CODECOV_TOKEN esta configurado correctamente"
    fi
```

Borrar este paso despues de verificar.

---

Siguiente: [Troubleshooting](Troubleshooting)
