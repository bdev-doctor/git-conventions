<div align="center">

[English](./README.md) | **Español**

# 🧭 Convenciones de Git

**Estándares bilingües para ramas, Conventional Commits, Gitmojis y Pull Requests.**

[![Licencia: MIT](https://img.shields.io/badge/Licencia-MIT-22d3ee.svg?style=flat-square)](./LICENSE)
[![Lint Markdown](https://github.com/bdev-doctor/git-conventions/actions/workflows/lint-markdown.yml/badge.svg)](https://github.com/bdev-doctor/git-conventions/actions/workflows/lint-markdown.yml)
[![PRs Bienvenidos](https://img.shields.io/badge/PRs-bienvenidos-a855f7.svg?style=flat-square)](./CONTRIBUTING.es.md)

</div>

---

## ✨ Qué incluye

Esta guía establece un flujo de trabajo limpio y automatizado para equipos y proyectos *open source*, basado en **Conventional Commits**, **Conventional Branch** y **Gitmojis de un solo emoji**.

## 🌿 Nomenclatura de ramas (`branches`)

Usa **minúsculas, números y guiones** (`kebab-case`), evitando acentos o caracteres especiales:

```text
<tipo>/<id-ticket-opcional>-<descripcion-corta>
```

| Prefijo | Propósito | Ejemplo |
| :--- | :--- | :--- |
| **`feat/`** | Nuevas funcionalidades | `feat/login-con-google` |
| **`fix/`** | Corrección de errores (bugs) | `fix/error-validacion-correo` |
| **`hotfix/`** | Corrección urgente en producción | `hotfix/caida-pasarela-pago` |
| **`refactor/`** | Mejoras de código sin cambiar comportamiento | `refactor/optimizar-consultas-sql` |
| **`docs/`** | Cambios exclusivos en documentación | `docs/actualizar-readme` |
| **`ci/`** | Flujos de CI/CD y automatización | `ci/lint-markdown` |
| **`chore/`** | Mantenimiento, dependencias o configuración | `chore/actualizar-dependencias` |

> **Ramas principales:** Las ramas base (`main`, `develop`, `staging`) no llevan prefijo y deben estar protegidas contra *push* directo.

## 💬 Mensajes de commit

Usa **un único emoji al inicio** seguido del formato semántico:

```text
<emoji> <tipo>(<ámbito opcional>): <descripción corta>

[cuerpo opcional: explica el qué y el porqué]

[pie opcional: referencias a issues, BREAKING CHANGES o Co-authored-by]
```

### Tipos estándar

| Emoji | Tipo | Descripción |
| :---: | :--- | :--- |
| ✨ | `feat` | Nueva característica |
| 🐛 | `fix` | Corrección de un fallo |
| 📚 | `docs` | Cambios en documentación |
| 🎨 | `style` | Formato, espacios o estructura |
| 🔨 | `refactor` | Refactorización de código |
| 🐎 | `perf` | Mejora de rendimiento |
| ✅ | `test` | Añadir o corregir pruebas |
| 📦 | `build` | Sistema de compilación o scripts |
| 👷 | `ci` | Flujos de integración continua |
| 🔧 | `chore` | Tareas rutinarias |

### Reglas de redacción

* **Modo imperativo:** Escribe la descripción como una orden (*"añadir"*, *"corregir"*, *"eliminar"*), no en pasado.
* **Longitud y puntuación:** Mantén la primera línea bajo **50–72 caracteres**, minúscula tras los dos puntos y **sin punto final**.
* **Cambios rupturistas:** Añade `!` antes de los dos puntos (ej. `💥 feat!: cambiar estructura de respuesta de la API`) o inclúyelo en el pie con `BREAKING CHANGE:`.

### Ejemplos prácticos

```text
✨ feat(auth): añadir autenticación de dos factores
🐛 fix(carrito): corregir cálculo de impuestos en envíos internacionales
📚 docs: agregar guía de instalación rápida en español
🔨 refactor(api): simplificar controladores de usuario
```

## 🤝 Pull Requests y Plantillas

* **Commits atómicos:** Una única unidad lógica de trabajo por commit.
* **Títulos de PR:** Siguen la misma convención que los mensajes de commit.
* **Vinculación de tareas:** Usa palabras clave como `Cierra #45` o `Fixes #45` en la descripción del PR.
* **Plantillas:** GitHub carga `.github/PULL_REQUEST_TEMPLATE.md` por defecto al abrir un pull request. `.github/PULL_REQUEST_TEMPLATE.es.md` se mantiene por paridad bilingüe.
* **Historial limpio:** Usa *Squash and merge* o *Rebase* antes de fusionar en `main`.

## 🧪 Validación local

```bash
pnpm install
pnpm lint:md
```

## 📚 Centro de documentación

* [Convenciones Extendidas de Gitmoji](./docs/GITMOJI_CONVENTIONS.es.md)
* [Pull Requests y Coautoría](./docs/PR_AND_COAUTHORSHIP.es.md)
* [Guía de Contribución](./CONTRIBUTING.es.md)
* [Código de Conducta](./CODE_OF_CONDUCT.es.md)
* [Política de Seguridad](./SECURITY.es.md)
* [Soporte](./SUPPORT.es.md)
* [Registro de Cambios](./CHANGELOG.es.md)

## 📬 Contacto

Para dudas, issues o reportes, escribe a **dev@braco.dev**.

## 📄 Licencia

Este proyecto está bajo la [Licencia MIT](./LICENSE).
