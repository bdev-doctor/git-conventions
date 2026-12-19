<div align="center">

[English](./README.md) | **Español**

</div>

# Convenciones de Git en Español

Esta guía establece las convenciones estándar para el manejo de ramas, mensajes de commit y flujo de trabajo con Pull Requests, basadas en **Conventional Commits** y **Conventional Branch**.

---

## 1. Nomenclatura de ramas (`branches`)

El formato estándar utiliza **minúsculas, números y guiones** (`kebab-case`), evitando acentos, espacios o caracteres especiales:

```text
<tipo>/<id-ticket-opcional>-<descripcion-corta>
```

| Prefijo         | Propósito                                              | Ejemplo                            |
| :-------------- | :----------------------------------------------------- | :--------------------------------- |
| **`feat/`**     | Nuevas funcionalidades.                                | `feat/login-con-google`            |
| **`fix/`**      | Corrección de errores (bugs).                          | `fix/error-validacion-correo`      |
| **`hotfix/`**   | Corrección urgente en producción.                      | `hotfix/caida-pasarela-pago`       |
| **`refactor/`** | Mejoras de código sin cambiar comportamiento.          | `refactor/optimizar-consultas-sql` |
| **`docs/`**     | Cambios exclusivos en documentación.                   | `docs/actualizar-readme`           |
| **`chore/`**    | Tareas de mantenimiento, dependencias o configuración. | `chore/actualizar-dependencias`    |

* **Ramas principales.** Las ramas base (`main`, `develop`, `staging`) no llevan prefijo y deben estar protegidas contra *push* directo.

---

## 2. Mensajes de commit

Para facilitar la lectura del historial y automatizar *changelogs*, se utiliza el formato semántico:

```text
<tipo>(<ámbito opcional>): <descripción corta>

[cuerpo opcional: explica el qué y el porqué]

[pie opcional: referencias a issues o BREAKING CHANGES]
```

### Reglas de redacción

* **Prefijos estándar.** Aunque el texto esté en español, se recomienda mantener los tipos en inglés para compatibilidad con herramientas automatizadas (`commitlint`, `semantic-release`):
  * `feat`: Nueva característica.
  * `fix`: Corrección de un fallo.
  * `docs`: Documentación.
  * `style`: Formato, espacios o punto y coma (no afecta lógica).
  * `refactor`: Refactorización de código.
  * `perf`: Mejora de rendimiento.
  * `test`: Añadir o corregir pruebas.
  * `build` / `ci`: Cambios en compilación o integración continua.
  * `chore`: Tareas rutinarias.
* **Modo imperativo.** Escribe la descripción como una orden (*"añadir"*, *"corregir"*, *"eliminar"*), no en pasado (*"añadido"*).
* **Longitud y puntuación.** Mantén la primera línea bajo **50-72 caracteres**, en minúscula tras los dos puntos y **sin punto final**.
* **Cambios rupturistas.** Si un cambio rompe la compatibilidad hacia atrás, añade `!` antes de los dos puntos (ej. `feat!: cambiar estructura de respuesta de la API`) o detállalo en el pie con `BREAKING CHANGE:`.

### Ejemplos prácticos

```text
feat(auth): añadir autenticación de dos factores
fix(carrito): corregir cálculo de impuestos en envíos internacionales
docs: agregar guía de instalación rápida en español
refactor(api): simplificar controladores de usuario
```

---

## 3. Flujo de trabajo y Pull Requests (PR)

* **Commits atómicos.** Cada commit debe representar una única unidad lógica de trabajo. Evita mezclar un `fix` con un `refactor` en el mismo commit.
* **Títulos de PR.** Siguen la misma convención que los mensajes de commit (ej. `feat(perfil): permitir subir avatar`).
* **Vinculación de tareas.** En la descripción o pie del commit/PR, usa palabras clave para cerrar issues automáticamente al hacer merge: `Cierra #45` o `Fixes #45`.
* **Limpieza antes del merge.** Usa *Squash and merge* si la rama tiene muchos commits de prueba intermedios, o *Rebase* para mantener un historial lineal limpio.


## Documentación adicional

- [Convenciones Extendidas de Gitmoji](./docs/GITMOJI_CONVENTIONS.es.md)
- [Pull Requests y Coautoría](./docs/PR_AND_COAUTHORSHIP.es.md)
- [Soporte](./SUPPORT.es.md)
- [Política de Seguridad](./SECURITY.es.md)
- [Registro de Cambios](./CHANGELOG.es.md)

## Plantillas

GitHub carga `.github/PULL_REQUEST_TEMPLATE.md` por defecto al abrir un pull request. `.github/PULL_REQUEST_TEMPLATE.es.md` se mantiene por paridad bilingüe.