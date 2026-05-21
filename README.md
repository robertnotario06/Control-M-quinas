# Sistema de Control de Máquinas 🤖

Una aplicación web moderna para gestionar y registrar parámetros de control de máquinas expendedoras. Permite que técnicos registren chequeos detallados y encargados supervisen el proceso mediante reportes y gráficos.

## 🎯 Características

### Para Técnicos
- ✅ Registrar y completar chequeos de máquinas
- 📸 Subir imágenes y adjuntarlas a los chequeos
- 📝 Registrar observaciones (pintura, errores, estado general)
- 📦 Gestionar inventario de repuestos
- 📂 Ver máquinas organizadas por localizaciones
- 💬 Ver comentarios del encargado y marcar tareas completadas

### Para Encargados
- 📊 Ver dashboard con estado de todas las máquinas
- 📈 Generar reportes filtrados por máquina, técnico y fecha
- 📋 Historial completo de chequeos
- 🗂️ Gestionar localizaciones jerárquicas (carpetas)
- 📥 Importar/exportar máquinas desde Excel
- 🎯 Crear tareas para técnicos con descripciones detalladas
- 📅 Calendario de tareas con estado de completación

### Funcionalidades Generales
- 🌓 Modo oscuro/claro automático
- 🔐 Autenticación con JWT
- 📱 Interfaz responsive (desktop, tablet, móvil)
- 🗄️ Base de datos SQLite con historial de cambios
- 📸 Galería de imágenes con descarga

## 🛠️ Stack Tecnológico

### Frontend
- **React 18** - Biblioteca UI
- **Vite** - Herramienta de build
- **Tailwind CSS** - Estilos
- **Axios** - Cliente HTTP
- **XLSX** - Importación/exportación Excel

### Backend
- **Node.js** - Runtime JavaScript
- **Express** - Framework web
- **SQLite** - Base de datos
- **Multer** - Carga de archivos
- **JWT** - Autenticación

## 📋 Requisitos Previos

Antes de instalar, asegúrate de tener:
- **Node.js** 16+ (`node --version`)
- **npm** 8+ (`npm --version`)
- **Git** (para clonar el repositorio)

## 🚀 Instalación Local

### 1. Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/control-maquinas.git
cd control-maquinas
```

### 2. Instalar dependencias del backend

```bash
cd backend
npm install
```

### 3. Instalar dependencias del frontend

```bash
cd ../frontend
npm install
```

### 4. Configurar variables de entorno

Crear archivos `.env` en ambas carpetas:

**backend/.env**
```
PORT=5001
NODE_ENV=development
JWT_SECRET=tu-clave-secreta-muy-fuerte-aqui
```

**frontend/.env**
```
VITE_API_URL=http://localhost:5001
```

### 5. Inicializar base de datos (automático)

La base de datos SQLite se crea automáticamente en la primera ejecución.

### 6. Ejecutar en desarrollo

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```

La aplicación estará disponible en `http://localhost:3000`

## 📚 Estructura del Proyecto

```
control-maquinas/
├── backend/
│   ├── src/
│   │   ├── routes/          # Rutas API
│   │   ├── middleware/      # Middleware de autenticación
│   │   ├── db.js            # Conexión a BD
│   │   ├── server.js        # Servidor Express
│   │   └── initDb.js        # Inicialización de BD
│   ├── public/
│   │   └── uploads/         # Imágenes subidas
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/      # Componentes React
│   │   ├── context/         # Context API (Auth, Theme)
│   │   ├── theme.js         # Sistema de temas
│   │   ├── api.js           # Cliente Axios
│   │   └── App.jsx          # Componente raíz
│   ├── vite.config.js       # Configuración Vite
│   └── package.json
│
└── README.md                # Este archivo
```

## 🔑 Usuarios por Defecto

Para las primeras pruebas, se crean automáticamente:

- **Usuario Admin**
  - Email: `admin@test.com`
  - Contraseña: `admin123`
  - Rol: Encargado

- **Usuario Técnico**
  - Email: `tecnico@test.com`
  - Contraseña: `tecnico123`
  - Rol: Técnico

> ⚠️ **IMPORTANTE:** Cambiar estas contraseñas en producción

## 🔄 Flujo Principal

1. **Técnico inicia sesión** y ve lista de máquinas asignadas
2. **Selecciona una máquina** y abre el formulario de chequeo
3. **Completa parámetros** (OK/NOK) con observaciones
4. **Sube imágenes** del estado de la máquina
5. **Registra inventario** si es necesario
6. **Guarda el chequeo** con fecha y hora

7. **Encargado** ve el historial y filtra por fecha, máquina o técnico
8. **Genera reportes** exportables a CSV
9. **Monitorea tareas** en el calendario
10. **Aprueba trabajos** completados por técnicos

## 🚢 Deployment

La aplicación está optimizada para deployment en:
- **Vercel** (Frontend)
- **Render** o **Railway** (Backend)

### Comandos Build

**Frontend:**
```bash
cd frontend
npm run build
# Genera carpeta 'dist/' lista para producción
```

**Backend:**
No requiere build, solo necesita Node.js en el servidor.

## 🔒 Seguridad

- ✅ Contraseñas hasheadas con bcrypt
- ✅ Autenticación JWT con tokens seguros
- ✅ CORS configurado
- ✅ Validación de entrada en servidor
- ✅ Limite de tamaño de archivo (5MB)

**Para producción:**
- [ ] Cambiar JWT_SECRET a valor aleatorio fuerte
- [ ] Habilitar HTTPS
- [ ] Configurar CORS específicamente
- [ ] Habilitar CSP headers
- [ ] Usar base de datos PostgreSQL en lugar de SQLite

## 🐛 Troubleshooting

### Error: "Cannot find module 'express'"
```bash
cd backend && npm install
```

### Error: "Port 3000 already in use"
```bash
# Cambiar puerto en vite.config.js o usar otro puerto
lsof -i :3000  # Ver qué usa el puerto
kill -9 <PID>  # Matar proceso
```

### Error: "Database connection failed"
```bash
# Verificar que backend/.env está configurado
# Eliminar control_maquinas.db y reiniciar servidor
```

### Imágenes no aparecen
```bash
# Verificar que /backend/public/uploads existe
mkdir -p backend/public/uploads
# Reiniciar servidor backend
```

## 📝 Licencia

Este proyecto está bajo licencia MIT. Ver [LICENSE](./LICENSE) para más detalles.

## 👥 Autores

- Desarrollado como solución de control de máquinas expendedoras

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📞 Soporte

Para reportar bugs o solicitar features, abre un [Issue](https://github.com/tu-usuario/control-maquinas/issues)

---

**Última actualización:** Mayo 2026
