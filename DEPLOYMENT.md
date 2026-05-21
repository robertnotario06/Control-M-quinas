# Guía de Deployment 🚀

Esta guía te ayudará a publicar la aplicación en producción.

## Opción 1: Vercel (Frontend) + Railway (Backend)

Esta es la forma más rápida y recomendada para comenzar.

### Paso 1: Preparar el repositorio en GitHub

```bash
# Crear repositorio en GitHub (control-maquinas)
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/tu-usuario/control-maquinas.git
git push -u origin main
```

### Paso 2: Deployar Backend en Railway

1. **Ir a [railway.app](https://railway.app)** y registrarse
2. **Crear nuevo proyecto**
3. **Conectar repositorio GitHub**
4. **Seleccionar carpeta `backend`**
5. **Configurar variables de entorno:**
   - `PORT=5001`
   - `NODE_ENV=production`
   - `JWT_SECRET=generar-valor-aleatorio-fuerte-aqui`
   
6. **Deploy automático**

Railway te dará una URL como: `https://control-maquinas-prod.up.railway.app`

### Paso 3: Deployar Frontend en Vercel

1. **Ir a [vercel.com](https://vercel.com)** y registrarse
2. **Conectar cuenta GitHub**
3. **Importar proyecto `control-maquinas`**
4. **Configurar build:**
   - Root Directory: `frontend`
   - Build Command: `npm run build`
   - Output Directory: `dist`

5. **Configurar variables de entorno:**
   - `VITE_API_URL=https://control-maquinas-prod.up.railway.app`

6. **Deploy**

Tu aplicación estará en: `https://control-maquinas.vercel.app`

---

## Opción 2: Render (Frontend + Backend)

Alternativa a Vercel y Railway (todo en un solo proveedor).

### Paso 1: Deployar Backend en Render

1. **Ir a [render.com](https://render.com)** y crear cuenta
2. **New > Web Service**
3. **Conectar repositorio GitHub**
4. **Configurar:**
   - Name: `control-maquinas-api`
   - Environment: `Node`
   - Build Command: `npm install`
   - Start Command: `cd backend && npm start`
   - Root Directory: (dejar vacío)

5. **Agregar variables de entorno:**
   ```
   PORT=5001
   NODE_ENV=production
   JWT_SECRET=valor-aleatorio-muy-fuerte
   ```

6. **Deploy**

URL será: `https://control-maquinas-api.onrender.com`

### Paso 2: Build Frontend

Crear archivo `build.sh` en la raíz:

```bash
#!/bin/bash
cd frontend
npm install
npm run build
```

### Paso 3: Deployar Frontend en Render

1. **New > Static Site**
2. **Conectar repositorio**
3. **Configurar:**
   - Build Command: `cd frontend && npm run build`
   - Publish Directory: `frontend/dist`

4. **Agregar variable:**
   - `VITE_API_URL=https://control-maquinas-api.onrender.com`

---

## Opción 3: AWS (EC2 + S3)

Para mayor control y escalabilidad.

### Paso 1: Backend en EC2

```bash
# Conectar a instancia EC2
ssh -i tu-llave.pem ubuntu@tu-ip-publica

# Actualizar sistema
sudo apt update && sudo apt upgrade -y

# Instalar Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Clonar repositorio
git clone https://github.com/tu-usuario/control-maquinas.git
cd control-maquinas/backend

# Instalar dependencias
npm install

# Crear archivo .env
nano .env
# Agregar:
# PORT=5001
# NODE_ENV=production
# JWT_SECRET=valor-seguro

# Instalar PM2 para mantener proceso activo
npm install -g pm2
pm2 start src/server.js --name "control-maquinas-api"
pm2 startup
pm2 save
```

### Paso 2: Frontend en S3 + CloudFront

```bash
# Build frontend
cd ../frontend
npm run build

# Actualizar VITE_API_URL en .env antes del build
```

Luego cargar carpeta `dist/` a bucket S3 y configurar CloudFront.

---

## Opción 4: DigitalOcean App Platform

Plataforma sencilla y asequible.

### Crear App

1. Ir a [digitalocean.com/products/app-platform](https://www.digitalocean.com/products/app-platform)
2. **Create App**
3. **Conectar GitHub**
4. **Crear dos servicios:**

**Servicio 1 - Backend**
```yaml
name: control-maquinas-api
github:
  repo: tu-usuario/control-maquinas
  branch: main
source_dir: backend
build_command: npm install
run_command: npm start
envs:
  - key: PORT
    value: "8080"
  - key: NODE_ENV
    value: production
  - key: JWT_SECRET
    value: ${JWT_SECRET}  # Agregar desde panel
```

**Servicio 2 - Frontend**
```yaml
name: control-maquinas-web
github:
  repo: tu-usuario/control-maquinas
  branch: main
source_dir: frontend
build_command: npm run build
envs:
  - key: VITE_API_URL
    value: https://control-maquinas-api-xxxxx.ondigitalocean.app
```

---

## Migrar de SQLite a PostgreSQL (Recomendado para Producción)

SQLite es bueno para desarrollo, pero para producción usa PostgreSQL.

### Paso 1: Crear base de datos PostgreSQL

En Render, Railway, o DigitalOcean:
- Crear nueva base de datos PostgreSQL
- Anotar credenciales

### Paso 2: Actualizar backend

```bash
# Instalar driver PostgreSQL
npm install pg
```

**Actualizar `backend/src/db.js`:**

```javascript
import pg from 'pg';

const { Pool } = pg;

const pool = new Pool({
  connectionString: process.env.DATABASE_URL
});

export const query = (text, params) => pool.query(text, params);
export const getClient = () => pool.connect();
```

### Paso 3: Migrar esquema

```bash
npm install migrate-cli
npx migrate create initial
# Editar migration con SQL de SQLite adaptado a PostgreSQL
npx migrate up
```

---

## Configuración Segura

### Variables de Entorno Seguras

**Generar JWT_SECRET fuerte:**
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### HTTPS Obligatorio

Todos los proveedores (Vercel, Railway, Render) incluyen HTTPS automáticamente.

### Renovar Certificados SSL

Se renuevan automáticamente con Let's Encrypt.

---

## Monitoreo en Producción

### Logs

**Railway:**
```
Dashboard > Proyecto > Logs
```

**Vercel:**
```
Dashboard > Proyecto > Logs
```

**Render:**
```
Dashboard > Servicio > Logs
```

### Alertas

Configurar notificaciones para:
- Errores de deployment
- Caída de servicio
- Alto uso de recursos

---

## Performance & Optimización

### Frontend

```bash
# Analizar bundle
npm install -D webpack-bundle-analyzer
```

### Backend

- Usar connection pooling (pg-pool)
- Habilitar compresión gzip
- Configurar cache headers

### Base de Datos

- Crear índices en campos de búsqueda
- Hacer backups automáticos
- Monitorear tamaño

---

## Dominio Personalizado

### Conectar dominio en Vercel

1. Ir a Vercel Dashboard
2. Settings > Domains
3. Agregar dominio
4. Seguir instrucciones de DNS

### Conectar dominio en Railway

1. Railway Dashboard
2. Proyecto > Settings
3. Domain > Add Domain
4. Configurar registros DNS

---

## Rollback y Versionado

### En Vercel

Automático: seleccionar deployment anterior en historial

### En Railway

```bash
# Ver versiones
railway logs

# Volver a versión anterior
# Desde dashboard: Deployments > Deploy anterior > Reactivar
```

---

## Solucionar Problemas Comunes

### Error: "Cannot find module"
```bash
# Asegurar npm install está en build command
npm install && npm start
```

### Error: "Port already in use"
- Especificar puerto diferente en .env
- Verificar que no hay otro proceso

### CORS errors
```bash
# Verificar VITE_API_URL en frontend
# Debe ser URL completa del backend en producción
```

### Imágenes no aparecen
- Verificar que /uploads existe en servidor
- Usar URLs absolutas en respuestas API

---

## Checklist Pre-Producción

- [ ] Cambiar contraseñas de usuarios por defecto
- [ ] Generar JWT_SECRET fuerte
- [ ] Habilitar HTTPS (automático)
- [ ] Configurar backups automáticos
- [ ] Configurar alertas de monitoreo
- [ ] Usar PostgreSQL en lugar de SQLite
- [ ] Revisar variables de entorno
- [ ] Probar flujo completo en staging
- [ ] Documentar acceso y credenciales
- [ ] Configurar dominio personalizado

---

**¡Listo para publicar! 🎉**
