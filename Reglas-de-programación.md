# Reglas de programación

## Reglas para los controladores (Views)
- Cada ruta debe estar asociada a una vista.
- Las vistas deben retornar templates o respuestas JSON en caso de APIs.

## Reglas para los modelos
- Cada modelo debe tener una clase `Meta` definida.
- Las relaciones entre modelos deben estar bien definidas (OneToOne, ManyToMany).

## Reglas para las plantillas (Templates)
- Todas las plantillas deben extender del archivo base (`base.html`).
