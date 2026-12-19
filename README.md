# Tech-Titan

**Prototipo inicial de configurador de computadoras con arquitectura en tres capas.**

Este repositorio conserva una exploración de catálogo de hardware, selección de componentes y validación de compatibilidad. El código está dentro de la carpeta `Tech-Titan/`.

## Arquitectura

| Capa | Carpeta | Tecnologías |
| --- | --- | --- |
| Presentación | `Tech-Titan/capa-presentacion/` | Next.js · React · TypeScript |
| Negocio | `Tech-Titan/capa-negocio/` | Node.js · TypeScript · API y reglas de compatibilidad |
| Datos | `Tech-Titan/capa-datos/` | PostgreSQL · Redis · Docker Compose |

## Código para revisar

- `Tech-Titan/capa-negocio/src/services/compatibility.ts`: reglas de compatibilidad.
- `Tech-Titan/capa-negocio/src/__tests__/compatibility.test.ts`: pruebas del motor.
- `Tech-Titan/capa-presentacion/src/app/pc-builder/`: interfaz del configurador.
- `Tech-Titan/package.json`: scripts para el entorno de desarrollo.

## Estado

Prototipo histórico conservado como referencia de aprendizaje. Para ver un proyecto de configurador más reciente, visita [CREAR PC](https://github.com/ediviewpoint/CREAR-PC).
