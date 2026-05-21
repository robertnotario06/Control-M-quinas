# ⚡ Quick Start - Comienza en 5 Minutos

¿Quieres empezar rápido? Sigue estos pasos.

## 1️⃣ Requisitos Previos

```bash
# Verificar Node.js está instalado
node --version  # Debe ser 16+

# Verificar npm
npm --version   # Debe ser 8+
```

Si no lo tienes: [Descargar Node.js](https://nodejs.org)

## 2️⃣ Clonar y Instalar

```bash
# Clonar
git clone https://github.com/tu-usuario/control-maquinas.git
cd control-maquinas

# Instalar backend
cd backend && npm install && cd ..

# Instalar frontend
cd frontend && npm install && cd ..
```

## 3️⃣ Configurar

**backend/.env:**
```
PORT=5001
NODE_ENV=development
JWT_SECRET=mi-clave-secretaAAAAA
```

**frontend/.env:**
```
VITE_API_URL=http://localhost:5001
```

## 4️⃣ Ejecutar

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

## 5️⃣ Acceder

Abrir: **http://localhost:3000**

```
Email: admin@test.com
Contraseña: admin123
```

---

## 📚 Documentos Completos

- **[README.md](./README.md)** - Descripción completa
- **[INSTALLATION.md](./INSTALLATION.md)** - Instalación detallada
- **[DEPLOYMENT.md](./DEPLOYMENT.md)** - Publicar en producción
- **[FEATURES.md](./FEATURES.md)** - Todas las características
- **[CONTRIBUTING.md](./CONTRIBUTING.md)** - Contribuir al proyecto

## 🆘 Problemas?

### Puerto 5001 en uso
```bash
# Cambiar en backend/.env
PORT=5002
```

### Port 3000 en uso
```bash
# Matar proceso (Linux/Mac)
lsof -i :3000 | grep LISTEN | awk '{print $2}' | xargs kill -9
```

### Dependencias no instalan
```bash
cd backend && rm -rf node_modules && npm install
```

## 🎯 Próximos Pasos

1. ✅ Crear una máquina en "Localizaciones"
2. ✅ Completar un chequeo
3. ✅ Subir imágenes
4. ✅ Ver en Reportes
5. ✅ Leer [FEATURES.md](./FEATURES.md) para más opciones

---

¡Listo! 🚀 Ahora explora la aplicación.
