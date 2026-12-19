<div align="center">

[English](./GITMOJI_CONVENTIONS.md) | **Español**

</div>

# Convenciones Extendidas de Gitmoji

Esta guía amplía [CONTRIBUTING.es.md](../CONTRIBUTING.es.md) y alinea los emojis de commit con el [Gist de Gitmoji de parmentf](https://gist.github.com/parmentf/035de27d6ed1dce0b36a).

## Formato

```text
<emoji> :<shortcode>: <tipo>(<ámbito opcional>): <resumen en imperativo>
```

## Mapeo base

| Tipo de commit              | Emoji | Shortcode                     |
| :-------------------------- | :---: | :---------------------------- |
| Commit inicial              |   🎉   | `:tada:`                      |
| Etiqueta de versión         |   🔖   | `:bookmark:`                  |
| Nueva funcionalidad         |   ✨   | `:sparkles:`                  |
| Corrección de error         |   🐛   | `:bug:`                       |
| Metadatos                   |   📇   | `:card_index:`                |
| Documentación               |   📚   | `:books:`                     |
| Documentar código fuente    |   💡   | `:bulb:`                      |
| Rendimiento                 |   🐎   | `:racehorse:`                 |
| Cosmético                   |   💄   | `:lipstick:`                  |
| Pruebas                     |   🚨   | `:rotating_light:`            |
| Añadir una prueba           |   ✅   | `:white_check_mark:`          |
| Hacer pasar una prueba      |   ✔️   | `:heavy_check_mark:`          |
| Actualización general       |   ⚡   | `:zap:`                       |
| Mejorar formato/estructura  |   🎨   | `:art:`                       |
| Refactorizar código         |   🔨   | `:hammer:`                    |
| Eliminar código/archivos    |   🔥   | `:fire:`                      |
| Integración continua        |   💚   | `:green_heart:`               |
| Seguridad                   |   🔒   | `:lock:`                      |
| Actualizar dependencias     |   ⬆️   | `:arrow_up:`                  |
| Degradar dependencias       |   ⬇️   | `:arrow_down:`                |
| Lint                        |   👕   | `:shirt:`                     |
| Traducción                  |   👽   | `:alien:`                     |
| Texto                       |   📝   | `:pencil:`                    |
| Hotfix crítico              |   🚑   | `:ambulance:`                 |
| Despliegue                  |   🚀   | `:rocket:`                    |
| Corrección en MacOS         |   🍎   | `:apple:`                     |
| Corrección en Linux         |   🐧   | `:penguin:`                   |
| Corrección en Windows       |   🏁   | `:checkered_flag:`            |
| Trabajo en progreso         |   🚧   | `:construction:`              |
| Sistema de compilación CI   |   👷   | `:construction_worker:`       |
| Analítica o rastreo         |   📈   | `:chart_with_upwards_trend:`  |
| Eliminar dependencia        |   ➖   | `:heavy_minus_sign:`          |
| Añadir dependencia          |   ➕   | `:heavy_plus_sign:`           |
| Docker                      |   🐳   | `:whale:`                     |
| Archivos de configuración   |   🔧   | `:wrench:`                    |
| Package.json en JS          |   📦   | `:package:`                   |
| Fusionar ramas              |   🔀   | `:twisted_rightwards_arrows:` |
| Código deficiente / mejora  |   💩   | `:hankey:`                    |
| Revertir cambios            |   ⏪   | `:rewind:`                    |
| Cambios rupturistas         |   💥   | `:boom:`                      |
| Cambios por revisión        |   👌   | `:ok_hand:`                   |
| Accesibilidad               |   ♿   | `:wheelchair:`                |
| Mover/renombrar repositorio |   🚚   | `:truck:`                     |

## Reglas de extensión propia

1. Reutiliza el mapeo base antes de inventar un símbolo nuevo.
2. Prioriza glifos de buen contraste en terminales oscuras.
3. Declara el ámbito (`i18n`, `docs`, `dx`, `sec`, `ops`, `pair`).
4. Agrega tráilers `Co-authored-by: Nombre <correo>` en commits en pareja.
