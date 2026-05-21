# Guía Detallada de Instalación 📦

Esta guía te ayudará a instalar y ejecutar la aplicación en tu máquina local.

## 📋 Requisitos

Asegúrate de tener instalado:

### Node.js y npm

```bash
# Verificar Node.js
node --version
# Debe ser 16.0.0 o superior

# Verificar npm
npm --version
# Debe ser 8.0.0 o superior
```

Si no tienes instalado:
- **Windows/Mac:** Descargar de [nodejs.org](https://nodejs.org)
- **Linux (Ubuntu/Debian):**
  ```bash
  sudo apt update
  sudo apt install nodejs npm
  ```

### Git

```bash
git --version
# Debe estar instalado
```

Si no tienes instalado:
- **Windows/Mac:** Descargar de [git-scm.com](https://git-scm.com)
- **Linux:**
  ```bash
  sudo apt install git
  ```

## 🚀 Pasos de Instalación

### Paso 1: Clonar el Repositorio

```bash
# Opción A: Clonar desde GitHub
git clone https://github.com/tu-usuario/control-maquinas.git

# Opción B: Descargar ZIP y extraer
# (si no tienes git)
```

Entrar a la carpeta:
```bash
cd control-maquinas
```

### Paso 2: Instalar Dependencias del Backend

```bash
# Entrar a la carpeta backend
cd backend

# Instalar las dependencias necesarias
npm install
```

Esto descargar paquetes como Express, JWT, Multer, etc.

### Paso 3: Instalar Dependencias del Frontend

```bash
# Volver a la carpeta raíz (desde backend)
cd ..

# Entrar a la carpeta frontend
cd frontend

# Instalar las dependencias
npm install
```

Esto descargará React, Vite, Tailwind, Axios, etc.

### Paso 4: Configurar Variables de Entorno

**4.1 Backend - Crear archivo `.env`**

```bash
# Volver a la carpeta backend
cd ../backend

# Crear archivo .env
cp .env.example .env  # (o crear manualmente en Windows)

# Editar el archivo
nano .env  # Linux/Mac
# o abrir en editor de texto en Windows
```

Contenido del archivo `backend/.env`:
```
PORT=5001
NODE_ENV=development
JWT_SECRET=tu-clave-secreta-muy-fuerte-cambiar-esto
```

> **Nota:** El `JWT_SECRET` puede ser cualquier texto. Para desarrollo, lo anterior está bien. Para producción, usa algo más complejo:
> ```bash
> node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
> ```

**4.2 Frontend - Crear archivo `.env`**

```bash
# Volver a frontend
cd ../frontend

# Crear archivo .env
cp .env.example .env  # (o crear manualmente)

# Editar
nano .env
```

Contenido del archivo `frontend/.env`:
```
VITE_API_URL=http://localhost:5001
```

### Paso 5: Crear Carpeta de Uploads (si no existe)

```bash
# Desde la raíz del proyecto
mkdir -p backend/public/uploads
```

Esta carpeta almacenará las imágenes subidas.

## ▶️ Ejecutar la Aplicación

Necesitas **2 terminales abiertas** (una para backend, otra para frontend).

### Terminal 1: Ejecutar Backend

```bash
# Asegúrate de estar en la carpeta backend
cd backend

# Ejecutar servidor de desarrollo
npm run dev
```

**Salida esperada:**
```
[nodemon] watching extensions: js,json
[nodemon] watching paths: .
Server running on port 5001
Database initialized
```

✅ El backend está corriendo en `http://localhost:5001`

### Terminal 2: Ejecutar Frontend

```bash
# En una NUEVA terminal
cd control-maquinas/frontend

# Ejecutar desarrollo server
npm run dev
```

**Salida esperada:**
```
VITE v5.0.8
ready in 234 ms
➜  Local:   http://localhost:3000/
➜  press h to show help
```

✅ El frontend está corriendo en `http://localhost:3000`

## 🔐 Acceso Inicial

Abre el navegador en `http://localhost:3000`

**Usuarios de prueba creados automáticamente:**

| Email | Contraseña | Rol |
|-------|-----------|-----|
| admin@test.com | admin123 | Encargado |
| tecnico@test.com | tecnico123 | Técnico |

Puedes crear más usuarios desde el panel de administración.

## 🗄️ Base de Datos

La base de datos SQLite se crea automáticamente en:
```
backend/control_maquinas.db
```

### Ver datos de la base (opcional)

**Instalar herramienta SQLite Browser:**
- [sqlite.org/download](https://sqlite.org/download.html)
- O usar extension de VS Code: "SQLite"

Luego abrir el archivo `backend/control_maquinas.db`

## 🔧 Troubleshooting

### Error: "npm command not found"

```bash
# Verificar que npm está en PATH
which npm  # Linux/Mac
where npm  # Windows

# Si no aparece, reinstalar Node.js
```

### Error: "Cannot find module 'express'"

```bash
# Reinstalar dependencias
cd backend
rm -rf node_modules package-lock.json
npm install
```

### Error: "Port 5001 already in use"

```bash
# Opción A: Cambiar puerto en backend/.env
PORT=5002

# Opción B: Matar proceso usando el puerto
# Linux/Mac:
lsof -i :5001
kill -9 <PID>

# Windows (en PowerShell como admin):
netstat -ano | findstr :5001
taskkill /PID <PID> /F
```

### Error: "Port 3000 already in use"

```bash
# Cambiar puerto en vite.config.js (frontend)
# O matar proceso en puerto 3000 (similar a arriba)
```

### Error: "Connect ECONNREFUSED 127.0.0.1:5001"

Significa que el backend no está corriendo. Verificar:

```bash
# 1. Terminal de backend está ejecutándose?
# 2. Puerto 5001 está configurado?
# 3. No hay errores en la terminal del backend?
# 4. Intentar en navegador: http://localhost:5001/health
```

### Las imágenes no se cargan

```bash
# Verificar que la carpeta existe
ls -la backend/public/uploads  # Linux/Mac
dir backend\public\uploads     # Windows

# Si no existe, crearla
mkdir -p backend/public/uploads
```

### Base de datos corrupta

```bash
# Eliminar y recrear
cd backend
rm control_maquinas.db
npm run dev
# Se recreará automáticamente
```

## 📝 Estructura después de instalar

Deberías ver:

```
control-maquinas/
├── backend/
│   ├── node_modules/        # Dependencias (creado por npm install)
│   ├── public/
│   │   └── uploads/         # Imágenes
│   ├── src/
│   ├── .env                 # Variables de entorno
│   ├── control_maquinas.db  # Base de datos (creado al ejecutar)
│   └── package.json
│
├── frontend/
│   ├── node_modules/        # Dependencias
│   ├── src/
│   ├── .env                 # Variables de entorno
│   └── package.json
│
└── README.md
```

## ✅ Verificar que todo funciona

1. **Frontend cargado:** Abrir `http://localhost:3000`
   - Debería ver la pantalla de login

2. **Login exitoso:** Usar `admin@test.com` / `admin123`
   - Debería entrar al dashboard

3. **Backend responde:** 
   ```bash
   curl http://localhost:5001/health
   # Debería retornar: {"status":"Server is running"}
   ```

4. **Base de datos existe:**
   ```bash
   ls -la backend/control_maquinas.db
   # Debería existir el archivo
   ```

## 🎓 Próximos Pasos

1. **Explorar la aplicación**
   - Crear máquinas
   - Hacer un chequeo
   - Subir imágenes

2. **Revisar código**
   - Frontend: `frontend/src/components/`
   - Backend: `backend/src/routes/`

3. **Customizar**
   - Cambiar colores en `frontend/src/theme.js`
   - Agregar parámetros en base de datos
   - Ajustar validaciones

4. **Pasar a Producción**
   - Ver [DEPLOYMENT.md](./DEPLOYMENT.md)

## 📞 Necesitas Ayuda?

- Revisar [README.md](./README.md) para más información
- Buscar en Issues de GitHub
- Crear nuevo Issue describiendo el problema

---

**¡Instalación completada!** 🎉

Ahora puedes empezar a usar la aplicación. ¡Que disfrutes!
