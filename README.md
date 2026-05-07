# Aplicación de Personajes (React + Vite)

Esta es una aplicación interactiva construida con React y Vite que permite buscar, gestionar y visualizar una lista de personajes.

## 🚀 Características

- **Búsqueda de Personajes**: Permite buscar personajes por nombre y añadirlos a una lista personalizada.
- **Gestión de Estado**: Utiliza `useState` y `useEffect` para manejar la lista de personajes y efectos secundarios (como cambiar el título del documento).
- **Navegación**: Implementa `react-router-dom` para navegar entre la página principal, el blog y el formulario de contacto.
- **Persistencia**: Los datos se guardan y recuperan del almacenamiento local (`localStorage`).
- **UI Interactiva**: Usa `SweetAlert2` para notificaciones visuales atractivas.
- **Diseño Responsivo**: Organiza los personajes en una cuadrícula dinámica.

## 🛠️ Tecnologías Utilizadas

- **React**: Biblioteca principal para la interfaz de usuario.
- **Vite**: Herramienta de construcción rápida para el desarrollo frontend.
- **React Router Dom**: Para el manejo de rutas.
- **SweetAlert2**: Para alertas y mensajes de confirmación.
- **CSS3**: Estilos personalizados, incluyendo animaciones y diseño de tarjetas.

## 📁 Estructura del Proyecto

- `src/_App.jsx`: Componente principal que gestiona la lógica de búsqueda y visualización.
- `src/componentes/`: Contiene componentes reutilizables como `Tarjeta` y `Menu`.
- `src/páginas/`: Páginas de la aplicación (`blog.jsx`, `Contacto.jsx`).
- `src/utils/`: Funciones de utilidad para almacenamiento y llamadas a API.
- `src/data/`: Datos estáticos de personajes en formato JSON y JS.

## ⚙️ Instalación y Ejecución

1. Clona el repositorio.
2. Instala las dependencias:
   ```bash
   npm install
   ```
3. Inicia el servidor de desarrollo:
   ```bash
   npm run dev
   ```
