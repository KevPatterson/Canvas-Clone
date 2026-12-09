<div align="center">

# 🎨 Canvas Clone

### Editor de diseños gráficos en el navegador

[![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Fabric.js](https://img.shields.io/badge/Fabric.js-Canvas-2D3748?style=for-the-badge)](http://fabricjs.com/)

**Proyecto experimental de editor visual con lienzo personalizado, almacenamiento de diseños y búsqueda de stickers.**

[Inicio rápido](#-inicio-rápido) · [Arquitectura](#️-arquitectura) · [Configuración](#️-configuración) · [Seguridad](#-seguridad)

</div>

---

## Descripción

Canvas Clone es una aplicación web construida con Next.js que permite iniciar diseños a partir de tamaños de lienzo predefinidos y editar su contenido mediante un canvas basado en Fabric.js.

La aplicación integra autenticación con Stack Auth, datos de usuario y diseños en Convex, y una ruta de servidor para consultar recursos gráficos de Freepik.

## Funcionalidades

<table width="100%">
<tr>
<td width="50%" valign="top">

### 🖼️ Creación de diseños
- Selección de dimensiones del lienzo.
- Creación de nuevos registros de diseño.
- Edición de contenido sobre un canvas.
- Carga de plantillas JSON en el editor.

</td>
<td width="50%" valign="top">

### 🔐 Cuenta y datos
- Integración de autenticación Stack Auth.
- Registro de usuarios en Convex.
- Modelo de datos para usuarios y diseños.
- Identificación del propietario de los diseños.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧩 Recursos gráficos
- Ruta de servidor para búsqueda de stickers.
- Consulta de recursos vectoriales de Freepik.
- Respuestas de respaldo cuando el proveedor no está disponible.

</td>
<td width="50%" valign="top">

### 🛠️ Editor
- Canvas con dimensiones personalizadas.
- Carga de diseños serializados.
- Selección y eliminación de objetos.
- Renderizado adaptado a la densidad de pantalla.

</td>
</tr>
</table>

## Tecnologías

- **Next.js 15.3:** aplicación web y rutas de servidor.
- **React 19:** interfaz.
- **TypeScript:** tipado.
- **Fabric.js 6:** manipulación del lienzo.
- **Convex:** persistencia de usuarios y diseños.
- **Stack Auth:** autenticación.
- **Tailwind CSS 4:** estilos.
- **Radix UI y Lucide React:** componentes e iconografía.
- **Freepik API:** consulta de stickers a través de una ruta del servidor.

## 🧱 Arquitectura

~~~text
app/
├── (routes)/
│   ├── workspace/        # Espacio de trabajo y creación de diseños
│   └── design/           # Edición de un diseño
├── api/
│   └── stickers/         # Consulta de stickers
├── ConvexClientProvider.jsx
├── Provider.jsx
└── layout.js

components/
└── ui/                   # Componentes de interfaz

context/                  # Contextos del editor y usuario
convex/
├── schema.js             # Esquema de datos
├── users.js              # Operaciones de usuarios
└── designs.js            # Operaciones de diseños
~~~

## 🚀 Inicio rápido

### Requisitos previos

- Node.js compatible con Next.js 15.
- npm.
- Proyecto de Convex.
- Proyecto de Stack Auth configurado.

### Instalación

~~~bash
git clone https://github.com/KevPatterson/Canvas-Clone.git
cd Canvas-Clone
npm install
~~~

### Configurar servicios

La aplicación utiliza servicios externos. Configura sus credenciales en un archivo local `.env.local`, siguiendo la configuración de Stack Auth y Convex para tu entorno.

La URL pública de Convex se lee desde `NEXT_PUBLIC_CONVEX_URL`:

~~~env
NEXT_PUBLIC_CONVEX_URL=tu_url_de_convex
~~~

La ruta de stickers utiliza una clave de Freepik en el servidor. Debe configurarse como variable de entorno del servidor:

~~~env
FREEPIK_API_KEY=tu_clave_de_freepik
~~~

No publiques `.env.local`, no incluyas claves privadas en variables `NEXT_PUBLIC_` y no reutilices credenciales que ya hayan sido compartidas públicamente.

### Ejecutar en desarrollo

~~~bash
npm run dev
~~~

Abre `http://localhost:3000`.

### Scripts disponibles

~~~bash
npm run dev      # Servidor Next.js de desarrollo
npm run build    # Compilación de producción
npm run start    # Servidor de producción
npm run lint     # Script de lint configurado en package.json
~~~

## Datos y persistencia

El esquema de Convex define dos entidades principales:

- **users:** nombre, correo, imagen de perfil y referencia opcional a una suscripción.
- **designs:** nombre, dimensiones, plantilla JSON, vista previa y referencia al usuario propietario.

La aplicación crea el registro de usuario asociado a la sesión y guarda registros de diseños desde el espacio de trabajo.

## 🔐 Seguridad

**Estado de la rama `main`:** la ruta `app/api/stickers/route.js` obtiene actualmente la clave solo desde `process.env.FREEPIK_API_KEY`; ya no contiene un valor alternativo incrustado en el código. Sin embargo, versiones anteriores del archivo publicaron una clave y esa credencial debe considerarse comprometida.

1. Revoca o rota la clave desde Freepik antes de volver a utilizar la integración.
2. Guarda únicamente la nueva clave en la variable de entorno privada `FREEPIK_API_KEY` del servidor.
3. Recuerda que la corrección de `main` no elimina la clave de commits anteriores ni de clones o forks que ya la contengan.
4. Revisa los despliegues y registros donde pudo haberse utilizado la credencial anterior.

No copies ni compartas claves de API en issues, documentación o capturas de pantalla.

## Limitaciones y próximos pasos

- Revisar el flujo completo de persistencia y carga de diseños recientes.
- Completar la gestión de errores cuando Convex o Stack Auth no estén disponibles.
- Validar permisos de acceso a cada diseño en las operaciones del backend.
- Revisar y completar la configuración segura de la integración de stickers.
- Añadir pruebas para creación, lectura y edición de diseños.

---

<div align="center">

Desarrollado por **[Kevin Reinaldo Patterson Forján](https://github.com/KevPatterson)**

[Repositorio](https://github.com/KevPatterson/Canvas-Clone)

</div>
