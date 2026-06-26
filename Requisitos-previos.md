# Requisitos previos

**[Home](Home) > Requisitos previos**

Esta pagina lista todo lo que hay que instalar en tu maquina antes de poder usar el proyecto localmente. Los requisitos para CI/CD (GitHub Actions) no requieren instalacion local — son manejados por los workflows automaticamente.

---

## Software requerido

### 1. Git

Necesario para clonar el repositorio y trabajar con ramas.

**Verificar si ya esta instalado:**
```bash
git --version
# Deberia mostrar: git version 2.x.x
```

**Instalar:**
- macOS: viene preinstalado o via `brew install git`
- Ubuntu/Debian: `sudo apt install git`
- Windows: descargar de https://git-scm.com

---

### 2. Docker Desktop (o Docker Engine en Linux)

DDEV usa Docker para levantar los contenedores del sitio. Es el unico requisito de infraestructura real.

**Verificar si ya esta instalado:**
```bash
docker --version
# Deberia mostrar: Docker version 24.x.x o superior
```

**Instalar:**
- macOS: [Docker Desktop para Mac](https://docs.docker.com/desktop/install/mac-install/)
- Windows: [Docker Desktop para Windows](https://docs.docker.com/desktop/install/windows-install/) (requiere WSL2)
- Linux (Ubuntu): 
  ```bash
  curl -fsSL https://get.docker.com | sh
  sudo usermod -aG docker $USER
  # Cerrar sesion y volver a abrir para que el grupo surta efecto
  ```

> **Nota para Windows:** Docker Desktop en Windows requiere WSL2 (Windows Subsystem for Linux 2). Durante la instalacion de Docker Desktop, el instalador guia el proceso.

---

### 3. DDEV

DDEV es el entorno de desarrollo local. Gestiona los contenedores de PHP, base de datos, web server y provee una URL local con HTTPS automatico.

**Verificar si ya esta instalado:**
```bash
ddev version
# Deberia mostrar: DDEV version v1.24.x o superior
```

**Instalar:**

macOS (con Homebrew):
```bash
brew install ddev/ddev/ddev
```

Linux:
```bash
curl -fsSL https://ddev.com/install.sh | bash
```

Windows (en PowerShell con permisos de administrador):
```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072
iex ((New-Object System.Net.WebClient).DownloadString('https://ddev.com/install.sh'))
```

**Documentacion oficial:** https://ddev.readthedocs.io/en/stable/users/install/ddev-installation/

---

### 4. Composer (opcional en local con DDEV)

Con DDEV, Composer corre dentro del contenedor via `ddev composer`. Sin embargo, puede ser util tener Composer instalado localmente para autocompletado en el IDE.

**Verificar:**
```bash
composer --version
# Deberia mostrar: Composer version 2.x.x
```

**Instalar (si lo queres local):**
```bash
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php --install-dir=/usr/local/bin --filename=composer
```

> **Importante:** Siempre correr Composer a traves de DDEV (`ddev composer ...`) para usar el PHP 8.5 del contenedor. Composer local puede usar una version diferente de PHP.

---

### 5. Node.js y pnpm (opcional en local)

Los linters JS/CSS (ESLint, Stylelint) y los tests E2E (Playwright) usan Node.js. En CI esto es manejado por los workflows. Si queres correrlos localmente:

**Instalar Node.js 24.x:**

Con `nvm` (recomendado para poder cambiar versiones):
```bash
# Instalar nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.0/install.sh | bash
# Reiniciar terminal, luego:
nvm install 24
nvm use 24
node --version  # v24.x.x
```

**Instalar pnpm:**
```bash
npm install -g pnpm
pnpm --version  # 11.x.x
```

---

## Software opcional pero recomendado

### Editor de codigo

Cualquier editor funciona. Los mas usados con Drupal:
- **VS Code** con las extensiones: PHP Intelephense, Drupal Syntax Highlighting, GitLens.
- **PHPStorm** (pago, tiene soporte nativo para Drupal).

### GitHub CLI (`gh`)

Util para crear PRs, ver status de workflows y manejar secrets desde la terminal:
```bash
# macOS
brew install gh

# Linux
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update && sudo apt install gh

# Autenticarse
gh auth login
```

---

## Verificacion final

Antes de seguir, correr:
```bash
docker --version    # 24.x o superior
ddev version        # v1.24.x o superior
git --version       # 2.x
```

Si los tres muestran version, el entorno esta listo para seguir con la [configuracion local en DDEV](Configuracion-local-DDEV).

---

Siguiente: [Configuracion local con DDEV](Configuracion-local-DDEV)
