---
title: "Overview"
source:
  - "*.md"
  - "package.json"
  - "pnpm-workspace.yaml"
  - "turbo.json"
  - "*.config.*"
generated: true
lastSync:
  sourceCommit: "c91bfd6001654f0a9fc7d007cd02793d2e4abe46"
  docHash: "0ade561f97b9"
---
## Descripción general

Este repositorio contiene un proyecto web con una arquitectura separada en frontend e integración con la red Starknet. El código indexado disponible actualmente es limitado, por lo que esta documentación describe lo que es visible a partir de las dependencias declaradas.

## Estructura del repositorio

```
frontend/   # Aplicación Next.js
```

El `package.json` raíz incluye únicamente la dependencia `three` / `@types/three`, lo que sugiere que existe código de visualización 3D fuera del directorio `frontend/`.

## Frontend

El frontend es una aplicación **Next.js** escrita en **TypeScript**. Las dependencias principales indican las siguientes capacidades:

### Conexión a Starknet
- `starknet` y `starknetkit` — integración con billeteras y contratos en la red Starknet.

### Gestión de estado y datos
- `@tanstack/react-query` — fetching y caché de datos asíncronos.
- `zod` — validación de esquemas en tiempo de ejecución.

### Interfaz de usuario
- `tailwindcss` + `tailwind-merge` + `clsx` — estilos utilitarios y composición de clases condicionales.
- `tailwindcss-animate` — animaciones declarativas con Tailwind.
- `framer-motion` — animaciones de componentes React.
- `lucide-react` — iconos SVG como componentes React.
- `react-hot-toast` — notificaciones tipo toast.

### Visualización 3D
- `three` — renderizado 3D con WebGL, disponible tanto en el paquete raíz como en el frontend.

## Estado de la documentación

No hay archivos fuente indexados en este commit (`Total indexed files: 0`). Las secciones anteriores se derivan exclusivamente de los archivos `package.json`. A medida que se indexe el código fuente, esta documentación debe ampliarse con:

- Estructura de rutas y páginas de Next.js.
- Componentes principales y su ubicación.
- Configuración de `starknetkit` y flujo de conexión de billetera.
- Uso concreto de `@tanstack/react-query` (queries, mutations, providers).
- Descripción de las escenas 3D con `three`.
