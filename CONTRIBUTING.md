# Guía de trabajo

## Ramas

- `main`: versión estable. Solo recibe `dev` cuando la versión funciona completa.
- `dev`: desarrollo. Acá se integra todo.
- `feat/...`: una por cada implementación. Sale de `dev` y vuelve a `dev`.

Nombres en inglés, en minúsculas y con guiones. Prefijos: `feat/`, `fix/`, `docs/`, `chore/`.
Ejemplo: `feat/quote-approval`.

## Commits (Conventional Commits, en inglés)

Formato: `tipo(módulo): descripción`

- Un solo cambio por commit, explícito y fácil de ubicar.
- Descripción en imperativo, en minúsculas y sin punto final.
- Tipos: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
- Módulo opcional pero recomendado: `clients`, `quotes`, `operations`, `auth`, `docs`, etc.

Ejemplos:

```
feat(quotes): add quote approval flow
fix(clients): validate tax id format
docs(srs): add accessibility requirements
```

Un control automático valida los commits de cada pull request.

## Pull requests

1. Creá una rama `feat/...` desde `dev`.
2. Hacé cambios chicos y explicados.
3. Abrí un pull request hacia `dev`, enlazado a su issue (`Closes #número`).
4. Un compañero lo revisa y aprueba antes de fusionar.

Nadie sube directo a `main` ni a `dev`.

## Issues y tablero

Cada tarea es un issue con responsable, repartidas de forma equitativa entre los 3.
El tablero (GitHub Projects) tiene las columnas: Pendiente, En curso, En revisión y Terminado.
Cada etapa de la cátedra es un hito (milestone).

## Definición de terminado

- Compila.
- Pasa las pruebas.
- Cumple accesibilidad.
- Está revisado por un compañero.

## Seguridad

Nunca subir claves, contraseñas ni cadenas de conexión al repositorio. Usar variables de entorno o secretos.
Si se sube una por error, avisar al equipo y cambiarla de inmediato.

## Idioma

Código, ramas y commits en inglés. Pantallas y documentos en español.
