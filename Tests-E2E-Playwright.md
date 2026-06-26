# Tests E2E con Playwright

**[Home](Home) > Tests E2E con Playwright**

Los tests E2E (End to End) verifican flujos completos del sitio Drupal en un navegador real. A diferencia de PHPUnit, Playwright abre Chrome, navega por el sitio y verifica que las cosas se vean y funcionen como se espera.

---

## Donde viven los tests

```
tests/playwright/
├── specs/
│   └── smoke.spec.ts        # Tests de ejemplo incluidos
├── playwright.config.ts     # Configuracion de Playwright
├── package.json             # Dependencias de Playwright (separado del raiz)
└── pnpm-lock.yaml
```

---

## Tests de ejemplo incluidos

`tests/playwright/specs/smoke.spec.ts` incluye cuatro tests de ejemplo:

```typescript
// Test 1: Verificar que la home carga
test('la home carga correctamente', async ({ page }) => {
  await page.goto('/');
  await expect(page).toHaveTitle(/.+/);
  await expect(page.locator('body')).not.toContainText('Fatal error');
});

// Test 2: Verificar que existe la pagina de login
test('la pagina de login existe y tiene el formulario esperado', async ({ page }) => {
  await page.goto('/user/login');
  await expect(page.locator('#edit-name')).toBeVisible();
  await expect(page.locator('#edit-pass')).toBeVisible();
});

// Test 3: Login de usuario
test('un usuario puede loguearse', async ({ page }) => {
  await page.goto('/user/login');
  await page.fill('#edit-name', 'admin');
  await page.fill('#edit-pass', 'admin');
  await page.click('#edit-submit');
  await expect(page.locator('body')).toContainText('admin');
});

// Test 4: Verificar links del menu principal
test('no hay errores 404 en los enlaces principales del menu', async ({ page }) => {
  await page.goto('/');
  const links = await page.locator('nav a').all();
  for (const link of links.slice(0, 5)) {
    const href = await link.getAttribute('href');
    if (href && href.startsWith('/')) {
      const response = await page.request.get(href);
      expect(response.status()).toBeLessThan(400);
    }
  }
});
```

Todos tienen comentarios `// CAMBIAR` indicando que adaptar al sitio real.

---

## Configuracion de Playwright

`tests/playwright/playwright.config.ts`:

```typescript
const BASE_URL = process.env.BASE_URL || 'http://127.0.0.1:8080';

export default defineConfig({
  testDir: './specs',
  fullyParallel: true,
  retries: process.env.CI ? 2 : 0,  // 2 reintentos en CI, 0 en local
  reporter: process.env.CI ? [['html'], ['list']] : 'list',

  use: {
    baseURL: BASE_URL,
    trace: 'retain-on-failure',       // Captura traces de tests fallidos
    screenshot: 'only-on-failure',    // Captura screenshots de tests fallidos
  },

  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    // Firefox y Safari estan comentados — descomentar si se necesitan
  ],
});
```

---

## Correr tests localmente

### Paso 1: Instalar dependencias

```bash
cd tests/playwright
pnpm install --frozen-lockfile
```

### Paso 2: Instalar navegadores

```bash
pnpm exec playwright install --with-deps chromium
```

`--with-deps` instala las dependencias del sistema operativo que necesita Chromium. En Linux esto puede requerir `sudo`.

### Paso 3: Asegurar que el sitio este corriendo

En DDEV, el sitio ya corre en `https://drupal.ddev.site`. Pero Playwright esta configurado para apuntar a `http://127.0.0.1:8080` (el servidor de Drush). Hay dos opciones:

**Opcion A: Usar el servidor Nginx de DDEV**

Cambiar `BASE_URL` para apuntar a DDEV:
```bash
BASE_URL=https://drupal.ddev.site pnpm exec playwright test
```

**Opcion B: Levantar `drush runserver` (igual que en CI)**

```bash
ddev exec drush runserver 127.0.0.1:8080 &
# Esperar unos segundos y luego:
BASE_URL=http://127.0.0.1:8080 pnpm exec playwright test
```

### Paso 4: Correr los tests

```bash
# Todos los tests
pnpm exec playwright test

# Con URL personalizada
BASE_URL=https://drupal.ddev.site pnpm exec playwright test

# Un archivo especifico
pnpm exec playwright test specs/smoke.spec.ts

# Un test especifico por nombre
pnpm exec playwright test --grep "la home carga"

# Modo headed (ver el navegador abierto)
pnpm exec playwright test --headed

# Modo debug (paso a paso)
pnpm exec playwright test --debug
```

### Ver el reporte HTML

Despues de correr los tests, ver el reporte:
```bash
pnpm exec playwright show-report
```

---

## Como funciona en CI (`e2e.yml`)

El workflow replica el build del sitio y luego corre Playwright:

1. Levanta un contenedor MySQL
2. Instala dependencias PHP con Composer
3. Copia `settings.ci.php`
4. Instala el sitio con `drush site-install`
5. Levanta `drush runserver 127.0.0.1:8080`
6. Instala Node.js y pnpm
7. Instala dependencias de Playwright
8. Instala Chromium con `playwright install --with-deps chromium`
9. Corre `playwright test` con `BASE_URL=http://127.0.0.1:8080`
10. Sube el reporte HTML como artifact de GitHub Actions (disponible 7 dias)

---

## Agregar tests propios

### Estructura recomendada

Crear archivos por funcionalidad, no un archivo gigante:

```
tests/playwright/specs/
├── smoke.spec.ts          # Tests de humo — site up, login
├── contenido.spec.ts      # Crear/editar/eliminar contenido
├── formularios.spec.ts    # Formularios de contacto, busqueda
├── usuario.spec.ts        # Registro, perfil, roles
└── integraciones.spec.ts  # Si el sitio se integra con APIs externas
```

### Template de test

```typescript
import { test, expect } from '@playwright/test';

test.describe('Gestion de articulos', () => {

  test.beforeEach(async ({ page }) => {
    // Login antes de cada test en este grupo
    await page.goto('/user/login');
    await page.fill('#edit-name', 'admin');
    await page.fill('#edit-pass', 'admin');
    await page.click('#edit-submit');
  });

  test('puede crear un articulo', async ({ page }) => {
    await page.goto('/node/add/article');
    await page.fill('#edit-title-0-value', 'Mi articulo de prueba');
    await page.click('#edit-submit');
    await expect(page.locator('.messages--status')).toContainText('Article Mi articulo de prueba ha sido creado');
  });

});
```

### Fixtures y helpers

Para datos de prueba compartidos, usar fixtures:

```typescript
// tests/playwright/fixtures.ts
import { test as base } from '@playwright/test';

type MyFixtures = {
  loggedInPage: Page;
};

export const test = base.extend<MyFixtures>({
  loggedInPage: async ({ page }, use) => {
    await page.goto('/user/login');
    await page.fill('#edit-name', 'admin');
    await page.fill('#edit-pass', 'admin');
    await page.click('#edit-submit');
    await use(page);
  },
});
```

---

## Artifacts de Playwright en GitHub Actions

Cuando un test falla en CI, el workflow sube el reporte completo como artifact:

```yaml
- name: Subir reporte de Playwright
  if: always()  # Sube el reporte incluso si los tests fallaron
  uses: actions/upload-artifact@v4
  with:
    name: playwright-report
    path: tests/playwright/playwright-report/
    retention-days: 7
```

Para ver el reporte:
1. Ir a la corrida del workflow en GitHub → Actions.
2. Bajar hasta la seccion "Artifacts".
3. Descargar `playwright-report`.
4. Abrir `index.html` en el navegador.

El reporte incluye screenshots, traces y video (si esta configurado) de los tests fallidos.

---

Siguiente: [Quality — Lighthouse, A11y y regresion visual](Quality-Lighthouse-A11y-BackstopJS)
