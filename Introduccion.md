# Wiki — Pipeline CI/CD para Drupal 11

Bienvenido a la documentación completa de este repositorio. Esta wiki está organizada para que cualquier persona pueda entender el proyecto desde cero, replicarlo en otro proyecto Drupal y saber exactamente qué tocar en cada archivo.

## Indice de paginas

### Primeros pasos

| Pagina | Descripcion |
|---|---|
| [Introduccion](Introduccion) | Que es este repo, para que sirve y cual es su filosofia |
| [Requisitos previos](Requisitos-previos) | Todo lo que hay que instalar antes de poder usar el proyecto |
| [Configuracion local con DDEV](Configuracion-local-DDEV) | Levantar el sitio Drupal en tu maquina con DDEV |

### El codigo

| Pagina | Descripcion |
|---|---|
| [Estructura del proyecto](Estructura-del-proyecto) | Mapa completo de carpetas y archivos, para que sirve cada uno |
| [Modulo custom drupal-misc](Modulo-custom-drupal-misc) | Documentacion del modulo custom de ejemplo incluido |
| [Tema custom mi-tema](Tema-custom-mi-tema) | Documentacion del tema custom de ejemplo incluido |

### El pipeline CI/CD

| Pagina | Descripcion |
|---|---|
| [Vision general del pipeline](Pipeline-CI-CD) | Como funcionan los workflows juntos, el orden de ejecucion |
| [Lint y calidad de codigo](Lint-y-calidad-de-codigo) | PHPCS, PHPStan, ESLint, Stylelint — como correrlos y configurarlos |
| [Tests PHPUnit](Tests-PHPUnit) | Tests unitarios y de kernel, cobertura de codigo |
| [Tests E2E con Playwright](Tests-E2E-Playwright) | Tests funcionales de extremo a extremo en el navegador |
| [Quality — Lighthouse, A11y y regresion visual](Quality-Lighthouse-A11y-BackstopJS) | Performance, accesibilidad y regresion visual con BackstopJS |
| [Opciones de deploy](Deploy) | Las 5 opciones de deploy incluidas: SSH, Acquia, Pantheon, Platform.sh, Lagoon |
| [Previews por PR con Tugboat](Tugboat-Previews) | Como activar previews automaticos de Pull Request |

### Configuracion y adaptacion

| Pagina | Descripcion |
|---|---|
| [Adaptar a tu proyecto](Adaptar-a-tu-proyecto) | Checklist paso a paso de todo lo que hay que cambiar para usar esto en un Drupal real |
| [Secrets de GitHub](Secrets-GitHub) | Tabla completa de todos los secrets necesarios y como configurarlos |
| [Troubleshooting](Troubleshooting) | Problemas comunes y como resolverlos |

---

## Lectura recomendada segun tu rol

**Si sos nuevo en el proyecto y queres entender que hay aqui:**
1. [Introduccion](Introduccion)
2. [Estructura del proyecto](Estructura-del-proyecto)
3. [Vision general del pipeline](Pipeline-CI-CD)

**Si queres levantar el sitio localmente:**
1. [Requisitos previos](Requisitos-previos)
2. [Configuracion local con DDEV](Configuracion-local-DDEV)

**Si queres usar este pipeline en otro proyecto Drupal:**
1. [Introduccion](Introduccion)
2. [Adaptar a tu proyecto](Adaptar-a-tu-proyecto)
3. [Secrets de GitHub](Secrets-GitHub)
4. [Opciones de deploy](Deploy)

**Si queres agregar o modificar tests:**
1. [Tests PHPUnit](Tests-PHPUnit)
2. [Tests E2E con Playwright](Tests-E2E-Playwright)
3. [Quality — Lighthouse, A11y y regresion visual](Quality-Lighthouse-A11y-BackstopJS)

---

> **Nota:** Todos los archivos del repo contienen comentarios `# CAMBIAR:` o `// CAMBIAR:` en los puntos exactos que deben adaptarse a un proyecto real. La pagina [Adaptar a tu proyecto](Adaptar-a-tu-proyecto) consolida todos esos puntos en un solo checklist.
