<div align="center">

[English](./CONTRIBUTING.md) | **Español**

</div>

# Guía de Contribución

¡Gracias por tu interés en contribuir a este proyecto! Para mantener un historial limpio, colaborativo y fácil de mantener, por favor sigue estas normas antes de enviar tus cambios.

## Guías relacionadas

- [Convenciones Extendidas de Gitmoji](./docs/GITMOJI_CONVENTIONS.es.md)
- [Pull Requests y Coautoría](./docs/PR_AND_COAUTHORSHIP.es.md)
- [Soporte](./SUPPORT.es.md)
  
---

## 1. Cómo empezar

1. Haz un **Fork** del repositorio en GitHub.
2. Clona tu fork en tu máquina local:

   ```bash
   git clone https://github.com/tu-usuario/nombre-del-repositorio.git
   ```

3. Crea una rama nueva a partir de `main` (o `develop` según corresponda) siguiendo nuestra convención de nombres:

   ```bash
   git checkout -b feat/nombre-de-tu-funcionalidad
   ```

---

## 2. Convenciones de Git

### Nomenclatura de ramas (`branches`)

Usa **minúsculas, números y guiones** (`kebab-case`), sin acentos ni caracteres especiales:

`<tipo>/<id-ticket-opcional>-<descripcion-corta>`

| Prefijo | Propósito | Ejemplo |
| :--- | :--- | :--- |
| **`feat/`** | Nuevas funcionalidades. | `feat/login-con-google` |
| **`fix/`** | Corrección de errores (bugs). | `fix/error-validacion-correo` |
| **`hotfix/`** | Corrección urgente en producción. | `hotfix/caida-pasarela-pago` |
| **`refactor/`** | Mejoras de código sin cambiar comportamiento. | `refactor/optimizar-consultas-sql` |
| **`docs/`** | Cambios exclusivos en documentación. | `docs/actualizar-readme` |
| **`chore/`** | Tareas de mantenimiento, dependencias o configuración. | `chore/actualizar-dependencias` |

- **Ramas principales.** Las ramas base (`main`, `develop`, `staging`) no llevan prefijo y están protegidas contra *push* directo.

### Mensajes de commit

Seguimos el estándar **Conventional Commits**:

```text
<tipo>(<ámbito opcional>): <descripción corta>

[cuerpo opcional: explica el qué y el porqué]

[pie opcional: referencias a issues o BREAKING CHANGES]
```

- **Tipos permitidos:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`.
- **Reglas de redacción:**
  - Escribe en **modo imperativo** (*"añadir"*, *"corregir"*, *"eliminar"*).
  - Mantén la primera línea bajo **50–72 caracteres**, en minúscula tras los dos puntos y **sin punto final**.
  - Para cambios que rompen compatibilidad, usa `!` antes de los dos puntos (ej. `feat!: cambiar estructura de la API`) o añade `BREAKING CHANGE:` en el pie.

**Ejemplos:**

```text
feat(auth): añadir autenticación de dos factores
fix(carrito): corregir cálculo de impuestos en envíos internacionales
docs: agregar guía de instalación rápida
```

---

## 3. Envío de Pull Requests (PR)

1. Asegúrate de que el código cumpla con el estilo del proyecto y que todas las pruebas pasen sin errores.
2. Mantén los **commits atómicos** (una única unidad lógica por commit).
3. El **título del PR** debe seguir la misma convención que los mensajes de commit (ej. `feat(perfil): permitir subir avatar`).
4. Vincula el issue relacionado en la descripción usando palabras clave como `Cierra #45` o `Fixes #45`.
5. Abre el Pull Request hacia la rama principal correspondiente y describe brevemente qué problema resuelve o qué mejora aporta.

---

## 4. Licencia

Al contribuir a este proyecto, aceptas que tus contribuciones se publiquen bajo la misma **Licencia MIT** que cubre el repositorio.
