# Guía de Contribución

¡Gracias por tu interés en contribuir al proyecto de Control de Máquinas! 🎉

## Cómo Contribuir

### Reportar Bugs

Si encuentras un bug, abre un [Issue](https://github.com/tu-usuario/control-maquinas/issues) con:

- Descripción clara del problema
- Pasos para reproducir
- Comportamiento esperado
- Comportamiento actual
- Screenshots si es relevante
- Tu entorno (SO, navegador, versión de Node.js)

**Ejemplo:**
```
Título: Las imágenes no se guardan al editar máquina

Descripción:
Al intentar guardar un chequeo con imágenes adjuntas, aparece un error 500.

Pasos para reproducir:
1. Ir a Localizaciones
2. Seleccionar una máquina
3. Adjuntar una imagen
4. Hacer clic en "Guardar Chequeo"

Error: "Error al guardar el chequeo"

Entorno: macOS 13.2, Chrome 120, Node.js 18.14
```

### Solicitar Nuevas Características

Abre un Issue con:
- Descripción de la feature
- Por qué es útil
- Ejemplos de uso

### Enviar Pull Request

1. **Fork el repositorio**
   ```bash
   git clone https://github.com/tu-usuario/control-maquinas.git
   cd control-maquinas
   ```

2. **Crear rama de feature**
   ```bash
   git checkout -b feature/mi-nueva-caracteristica
   ```

3. **Hacer cambios**
   - Seguir el estilo de código existente
   - Agregar comentarios para código complejo
   - No remover funcionalidad existente

4. **Commit con mensajes claros**
   ```bash
   git commit -m "feat: agregar validación de imágenes"
   git commit -m "fix: corregir error al guardar parámetros"
   git commit -m "docs: actualizar README"
   ```

   **Formatos de mensaje:**
   - `feat:` Nueva característica
   - `fix:` Corrección de bug
   - `docs:` Cambios en documentación
   - `style:` Formato, sin cambios funcionales
   - `refactor:` Reorganizar código
   - `test:` Agregar/actualizar tests
   - `chore:` Actualizar dependencias, etc.

5. **Push a tu fork**
   ```bash
   git push origin feature/mi-nueva-caracteristica
   ```

6. **Abrir Pull Request**
   - Descripción clara de cambios
   - Relacionar con Issues (#123)
   - Incluir screenshots si es UI
   - Marcar como draft si no está completo

## Estándares de Código

### JavaScript/React

```javascript
// ✅ Buenos nombres
const handleMachineSubmit = async (machineData) => {
  try {
    const response = await updateMachine(machineData);
    setMachines([...machines, response.data]);
  } catch (error) {
    setError('Error al guardar máquina');
  }
};

// ❌ Evitar
const handleSubmit = async (data) => {
  // No claro qué es 'data'
  const res = await updateMachine(data);
  // ...
};
```

### Estructura de Archivos

```
src/
├── components/
│   ├── FeatureName.jsx      # Componente principal
│   ├── FeatureName.css      # Estilos (o usar Tailwind)
│   └── subcomponents/
├── hooks/
│   └── useCustomHook.js
├── context/
│   └── FeatureContext.js
└── utils/
    └── helpers.js
```

### Comentarios

```javascript
// Comentar el POR QUÉ, no el QUÉ
// ✅ Correcto
// Retrasar validación para evitar mutaciones en tiempo real
useEffect(() => {
  const timer = setTimeout(() => validateForm(), 500);
  return () => clearTimeout(timer);
}, [formData]);

// ❌ Incorrecto
// Establecer timeout de 500ms
setTimeout(() => validateForm(), 500);
```

## Testing

Aunque no hay suite de tests configurada, agrégalos para features nuevas:

```javascript
// En tests/components/MachineForm.test.js
import { render, screen } from '@testing-library/react';
import MachineForm from '../components/MachineForm';

test('muestra error cuando falta nombre', () => {
  render(<MachineForm />);
  const input = screen.getByPlaceholderText('Nombre');
  userEvent.clear(input);
  // Assertions...
});
```

## Documentación

- Actualizar README.md con nuevas features
- Documentar cambios de API en comentarios JSDoc
- Incluir ejemplos para features complejas

```javascript
/**
 * Actualiza un parámetro de máquina
 * @param {number} machineId - ID de la máquina
 * @param {Object} paramData - Datos del parámetro
 * @returns {Promise<Object>} Parámetro actualizado
 */
const updateParameter = (machineId, paramData) => {
  // ...
};
```

## Performance

Antes de enviar PR:

```bash
# Frontend - Analizar bundle
cd frontend
npm run build

# Verificar tamaño final
du -sh dist/
```

## Seguridad

- ❌ Nunca commitear API keys o contraseñas
- ❌ Nunca confiar en datos del cliente sin validar en servidor
- ✅ Usar variables de entorno para secretos
- ✅ Validar entrada en backend
- ✅ Usar HTTPS en producción

## Merge y Release

Los maintainers se encargan de:
- Revisar código
- Ejecutar tests
- Actualizar versión (semver)
- Crear release notes

## Preguntas?

- Abre un [Discussion](https://github.com/tu-usuario/control-maquinas/discussions)
- Contactar a maintainers en Issues

---

**¡Gracias por contribuir!** 🙌

