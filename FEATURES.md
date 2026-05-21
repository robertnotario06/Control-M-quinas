# Características Completas 🌟

Documentación detallada de todas las características de la aplicación.

## 👥 Sistema de Autenticación

### Registro de Usuario
- Crear nuevos técnicos y encargados
- Validación de email
- Contraseñas hasheadas con bcrypt
- JWT para sesiones seguras

### Login
- Autenticación por email/contraseña
- Recordar sesión
- Logout
- Refresh de tokens

### Roles
- **Técnico:** Registra chequeos
- **Encargado:** Supervisa y aprueba

---

## 🤖 Gestión de Máquinas

### Crear Máquina
- Nombre único
- Serial Number
- Nayax ID
- Contador
- Origen y Destino
- Asignar a localización

### Editar Máquina
- Modificar todos los datos
- Actualizar localización
- Cambiar responsable (futuro)

### Listar Máquinas
- Vista en grid
- Búsqueda por nombre/serial
- Filtros por localización
- Ver últimos chequeos

### Importar Máquinas (Excel)
- Formato: Localización | Nombre | Serial Number | Nayax ID | Contador | Origen | Destino
- Crea localizaciones automáticamente
- Evita duplicados
- Reporta cuántas se crearon

### Exportar Máquinas
- Formato CSV
- Incluye localización
- Organizado por carpeta
- Descarga directa

---

## 📂 Gestión de Localizaciones

### Crear Localizaciones Jerárquicas
```
Barcelona
├── Centro Histórico
│   └── Plaça Reial
├── Sagrada Familia
└── Barri Gòtic
```

### Operaciones
- ✅ Crear carpeta
- ✅ Crear subcarpeta
- ✅ Mover carpeta entre padres
- ✅ Eliminar carpeta
- ✅ Ver máquinas en carpeta
- ✅ Reasignar máquinas entre carpetas
- ✅ Ver descripción

### Vista Jerárquica
- Árbol expandible
- Contador de máquinas
- Acceso rápido

---

## 📋 Chequeos de Máquinas

### Crear Chequeo
- Fecha automática
- Seleccionar máquina
- Completar parámetros

### Completar Parámetros
Cada parámetro puede ser:
- **Select:** OK/NOK
- **Texto libre:** Descripción
- **Combo:** Predefinido + "Otro"

Parámetros estándar:
- **Cerradura:**
  - Cerradura Máquina
  - Cerradura Cajón
  - Puerta Cajón
- **PAX:**
  - PAX (habilita S/N PAX)
  - S/N PAX
- **Nayax:**
  - Nayax (habilita S/N Nayax)
  - S/N Nayax
- **Otros:**
  - Candado
  - Sacoa
  - Fuente 12V
  - Monedero

### Parámetros Modelo (Advanced)
- Modelo específico
- Estado de hardware
- Configuración

### Observaciones
- **Pintura:** Estado visual
- **Errores:** Problemas encontrados
- **Observaciones Generales:** Notas adicionales

### Imágenes
- Drag & drop
- Click para seleccionar
- Máximo 5 imágenes
- Máximo 5MB por imagen
- Formatos: JPG, PNG, GIF, WebP
- Ver galería expandida
- Descargar individual

### Inventario
- Cantidad | Artículo | Pedido | Recibido
- Agregar múltiples items
- Eliminar items
- Tabla organizada

### Estado
- Marcar como completado
- Permite cerrar chequeo

### Guardar Chequeo
- Validación de parámetros
- Almacena imágenes
- Registra inventario
- Actualiza datos de máquina

---

## 📊 Reportes y Historial

### Vista de Reportes (Encargado)
- Filtros por:
  - Máquina
  - Fecha inicio/fin
  - Técnico (próximamente)
- Tabla con resultados:
  - Fecha
  - Máquina
  - Técnico
  - Estado

### Historial por Máquina
- Todos los chequeos
- Ordenado por fecha
- Ver detalles completos
- Imágenes asociadas

### Exportar Reportes
- Formato CSV
- Con todos los parámetros
- Datos de máquina
- Timestamps

---

## 📅 Calendario de Tareas (Futuro)

### Crear Tarea
- Título
- **Descripción detallada** (características especiales a considerar)
- Fecha de ejecución
- Destino (clasificación)
- Máquinas asignadas

### Dashboard de Tareas
- Calendario mensual
- Código de color:
  - Gris: Pendiente
  - Amarillo: Completada por técnico
  - Verde: Completada y aprobada

### Flujo de Aprobación Bidireccional

**Por Técnico:**
1. Ve tarea con descripción
2. Completa chequeos requeridos
3. Marca "Completada por técnico"

**Por Encargado:**
1. Recibe notificación
2. Revisa visualmente máquinas
3. Verifica características descritas
4. Aprueba ("Completada por encargado")

### Notificaciones
- Badge de tareas pendientes
- Alertas cuando técnico completa
- Historial de notificaciones

---

## 🎨 Interfaz y Experiencia

### Modo Oscuro
- Activación automática
- Basado en preferencia del sistema
- Toggle manual en navegación
- Colores optimizados para cada modo

### Responsive Design
- Desktop: 1280px+
- Tablet: 768px-1279px
- Móvil: < 768px
- Touch-friendly en móvil

### Navegación
- Navbar persistente
- Menú según rol
- Breadcrumbs en vistas profundas
- Botones "Volver" intuitivos

### Componentes Visuales
- Cards con información
- Tablas scrolleables
- Modales para diálogos
- Alertas de éxito/error
- Indicadores de carga
- Iconos informativos

---

## 🔐 Seguridad Implementada

### Autenticación
- JWT con firma
- Refresh tokens
- Expiración configurable
- HTTPS en producción

### Autorización
- Verificación de rol en backend
- Control de acceso a recursos
- No se comparten datos entre técnicos

### Validación
- Validación en cliente (UX)
- Validación en servidor (seguridad)
- Límites de tamaño
- Tipos de datos

### Almacenamiento
- Contraseñas hasheadas
- No hay datos sensibles en localStorage
- Tokens seguros

---

## 📈 Analítica (Futuro)

### Dashboards Planeados
- Máquinas con más errores
- Técnicos más productivos
- Parámetros críticos
- Tendencias por período

### Reportes Automáticos
- Semanal/Mensual
- Por email
- PDF exportable

---

## 🔄 Integraciones (Futuro)

### Posibles Integraciones
- Google Sheets (sincronización)
- Slack (notificaciones)
- Twilio (SMS alertas)
- AWS S3 (almacenamiento imágenes)
- Zapier (automatización)

---

## 📱 Aplicación Móvil (Futuro)

Planes para app nativa:
- React Native
- Sincronización offline
- Cámara integrada
- Push notifications

---

## ⚙️ Configuración Avanzada

### Variables de Entorno
```
PORT=5001                    # Puerto backend
NODE_ENV=development         # Ambiente
JWT_SECRET=...              # Clave de firma
DATABASE_URL=...            # (Opcional) PostgreSQL
```

### Límites Configurables
- Máximo imágenes por chequeo: 5
- Máximo tamaño imagen: 5MB
- Máximo inventario items: sin límite
- Máximo parámetros: configurable

---

## 🚀 Performance

### Optimizaciones Implementadas
- Code splitting en frontend
- Lazy loading de componentes
- Compresión gzip
- Caché de imágenes
- Índices en BD

### Benchmarks
- Página carga en ~2s (local)
- API responde en <100ms
- Imágenes se comprimen al guardar
- BD maneja 10K+ registros eficientemente

---

## 🐛 Bugs Conocidos

Ninguno actualmente. ¡Reporta cualquier problema en Issues!

---

## 📚 Roadmap

### v1.1 (Junio 2026)
- [ ] Calendario completo
- [ ] Notificaciones en tiempo real
- [ ] Busca global
- [ ] Historial completo de cambios

### v1.2 (Julio 2026)
- [ ] App móvil
- [ ] Sincronización offline
- [ ] Análitica básica
- [ ] PostgreSQL soporte

### v2.0 (Agosto 2026)
- [ ] Multi-empresa
- [ ] Integraciones Slack/email
- [ ] Reportes avanzados
- [ ] Dashboard ejecutivo

---

Última actualización: Mayo 2026
