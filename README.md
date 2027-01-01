# Food Link

<img src="docs/banner.svg" width="100%" alt="Food Link: una donación de alimentos llega de un negocio a una organización.">

<p>
<img src="docs/tec/nextjs.svg" height="36" alt="Next.js">
<img src="docs/tec/typescript.svg" height="36" alt="TypeScript">
<img src="docs/tec/tailwind.svg" height="36" alt="Tailwind">
</p>

[![Compilación](https://github.com/Aless0307/food-link/actions/workflows/compilacion.yml/badge.svg)](https://github.com/Aless0307/food-link/actions/workflows/compilacion.yml)

## Descripción

Prototipo de una plataforma para la donación de excedentes de alimentos. Los negocios publican los productos disponibles con su cantidad y fecha de caducidad; las organizaciones los solicitan, coordinan la recolección y confirman la entrega mediante un código.

El proyecto comprende la interfaz y el flujo de uso. Los datos son de ejemplo: no incluye servidor ni base de datos.

<img src="docs/captura.jpg" width="100%" alt="Donaciones disponibles con caducidad, cantidad y precio.">

## Funcionalidades

| Organización                                            | Negocio                                                   |
| :------------------------------------------------------ | :-------------------------------------------------------- |
| Consulta de donaciones con caducidad, cantidad y precio | Publicación de donaciones gratuitas o a precio reducido   |
| Solicitud de una parte o de la totalidad del producto   | Seguimiento de las entregas pendientes                    |
| Mensajes con el negocio                                 | Validación de la entrega con el código de la organización |
| Historial                                               | Historial                                                 |

## Aspectos técnicos

| Aspecto      | Solución                                                 |
| :----------- | :------------------------------------------------------- |
| Estructura   | Next.js 15 con App Router                                |
| Formularios  | React Hook Form, con validación mediante esquemas de Zod |
| Interfaz     | Tailwind CSS y componentes de Radix UI                   |
| Verificación | Revisión de tipos y compilación en cada cambio           |

## Instalación

Requiere Node.js 20 o superior.

```bash
npm install
npm run dev
```

La aplicación se abre en `http://localhost:9002`.

## Estructura

| Ruta                 | Contenido                                           |
| :------------------- | :-------------------------------------------------- |
| `src/app/`           | Páginas: inicio, detalle de la donación y acerca de |
| `src/components/`    | Tarjetas, formularios, mensajes y validación        |
| `src/components/ui/` | Componentes de interfaz reutilizables               |

## Limitaciones

- Los cambios se pierden al recargar la página.
- No hay cuentas de usuario; el perfil se elige en la pantalla principal.
- La mensajería y la recolección son simuladas.

## Autor

Alessandro Atilano Hernández · 2025 · [GitHub](https://github.com/Aless0307)
