# Reglas de programación

## Reglas para los controladores (Views)
- Cada ruta debe estar asociada a una vista.
- Las vistas deben retornar templates o respuestas JSON en caso de APIs.

## Reglas para los modelos
- Las relaciones entre modelos deben estar bien definidas (OneToOne, ManyToMany).
- Los modelos deben ser fieles al diagrama de clases del proyecto.

## Reglas para las plantillas (Templates)
- Todas las plantillas deben extender del archivo base (`base.html`).
- Todas los templates deben ser HTML.