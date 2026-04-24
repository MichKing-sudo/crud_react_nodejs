# 📦 Gestión de Productos - CRUD React + Node.js

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js](https://img.shields.io/badge/Node.js-18+-green.svg)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19+-blue.svg)](https://reactjs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-green.svg)](https://www.mongodb.com/)

Una aplicación web completa para la gestión de productos, construida con React en el frontend y Node.js con Express en el backend, utilizando MongoDB como base de datos.

## ✨ Características

- **CRUD Completo**: Crear, leer, actualizar y eliminar productos
- **Interfaz Moderna**: Diseño responsivo con React y estilos CSS
- **API RESTful**: Backend robusto con Express.js
- **Base de Datos NoSQL**: Integración con MongoDB Atlas
- **Validación de Datos**: Validaciones en frontend y backend
- **Gestión de Estado**: Uso de hooks de React para estado local
- **Proxy de Desarrollo**: Configuración para desarrollo local

## 🛠️ Tecnologías Utilizadas

### Frontend
- **React 19** - Biblioteca para interfaces de usuario
- **Vite** - Herramienta de construcción rápida
- **Axios** - Cliente HTTP para peticiones API
- **CSS** - Estilos personalizados

### Backend
- **Node.js** - Entorno de ejecución JavaScript
- **Express.js** - Framework web minimalista
- **MongoDB Atlas** - Base de datos NoSQL en la nube
- **Mongoose** - ODM para MongoDB
- **CORS** - Middleware para compartir recursos

### DevOps
- **npm** - Gestor de paquetes
- **dotenv** - Gestión de variables de entorno

## 🚀 Instalación

### Prerrequisitos
- Node.js 18 o superior
- Cuenta en MongoDB Atlas
- npm o yarn

### Pasos de Instalación

1. **Clona el repositorio**
   ```bash
   git clone https://github.com/MichKing-sudo/crud_react_nodejs.git
   cd crud_react_nodejs
   ```

2. **Instala dependencias del backend**
   ```bash
   cd backend
   npm install
   ```

3. **Instala dependencias del frontend**
   ```bash
   cd ../frontend
   npm install
   ```

4. **Configura las variables de entorno**

   Crea un archivo `.env` en la carpeta `backend`:
   ```env
   MONGODB_URI=mongodb+srv://tu-usuario:tu-contraseña@cluster.mongodb.net/nombre-db
   PORT=3000
   ```

5. **Inicia el backend**
   ```bash
   cd backend
   npm start
   ```

6. **Inicia el frontend** (en otra terminal)
   ```bash
   cd frontend
   npm run dev
   ```

7. **Accede a la aplicación**

   Abre tu navegador en `http://localhost:5173`

## 📖 Uso

### Funcionalidades Principales

- **Agregar Producto**: Completa el formulario con nombre, precio, stock y descripción
- **Editar Producto**: Haz clic en "Editar" en cualquier fila de la tabla
- **Eliminar Producto**: Confirma la eliminación con el botón "Eliminar"
- **Ver Productos**: La tabla muestra todos los productos ordenados por fecha de creación

### API Endpoints

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/products` | Obtener todos los productos |
| GET | `/api/products/:id` | Obtener un producto específico |
| POST | `/api/products` | Crear un nuevo producto |
| PUT | `/api/products/:id` | Actualizar un producto existente |
| DELETE | `/api/products/:id` | Eliminar un producto |

### Ejemplo de Petición

```javascript
// Crear un producto
const newProduct = {
  name: "Producto Ejemplo",
  price: 29.99,
  stock: 100,
  description: "Descripción del producto"
};

fetch('/api/products', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify(newProduct),
});
```

## 📁 Estructura del Proyecto

```
crud_react_nodejs/
├── backend/
│   ├── models/
│   │   └── Product.js          # Modelo de Mongoose para productos
│   ├── package.json            # Dependencias del backend
│   ├── server.js               # Servidor Express principal
│   └── .env                    # Variables de entorno (no incluido)
├── frontend/
│   ├── public/
│   │   ├── favicon.svg         # Ícono de la aplicación
│   │   └── icons.svg           # Íconos SVG
│   ├── src/
│   │   ├── App.jsx             # Componente principal de React
│   │   ├── index.css           # Estilos globales
│   │   ├── main.jsx            # Punto de entrada de React
│   │   └── assets/             # Recursos estáticos
│   ├── package.json            # Dependencias del frontend
│   ├── vite.config.js          # Configuración de Vite
│   └── index.html              # HTML principal
├── .gitignore                  # Archivos ignorados por Git
└── README.md                   # Este archivo
```

## 🔧 Configuración

### Variables de Entorno

| Variable | Descripción | Ejemplo |
|----------|-------------|---------|
| `MONGODB_URI` | URI de conexión a MongoDB Atlas | `mongodb+srv://user:pass@cluster.mongodb.net/dbname` |
| `PORT` | Puerto del servidor backend | `3000` |

### Desarrollo

- **Frontend**: `npm run dev` en `/frontend`
- **Backend**: `npm start` en `/backend`
- **Build**: `npm run build` en `/frontend` para producción

## 🤝 Contribución

¡Las contribuciones son bienvenidas! Para contribuir:

1. Haz fork del proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

### Guías de Contribución

- Sigue las convenciones de código existentes
- Agrega tests para nuevas funcionalidades
- Actualiza la documentación según sea necesario
- Asegúrate de que todos los tests pasen

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

## 📞 Contacto

- **Autor**: MichKing
- **GitHub**: [MichKing-sudo](https://github.com/MichKing-sudo)
- **Proyecto**: [crud_react_nodejs](https://github.com/MichKing-sudo/crud_react_nodejs)

---

⭐ Si te gusta este proyecto, ¡dale una estrella en GitHub!