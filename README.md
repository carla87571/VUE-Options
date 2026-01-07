# Vue 3 - Options API & Composition API

Este proyecto es un curso completo de Vue 3 que cubre tanto la **Options API** como la **Composition API**, incluyendo los conceptos fundamentales y avanzados del framework.

## 📚 Contenido del Curso

### 1. Props
- Cómo pasar datos de un componente padre a un componente hijo
- Definición y validación de props
- Uso de props en ambas APIs

### 2. API de Opciones (Options API)
- Estructura tradicional de componentes Vue
- Uso de `data()`, `methods`, `computed`, y `watch`
- Ciclo de vida de componentes

### 3. API de Composición (Composition API)
- Función `setup()` como punto de entrada
- Organización del código con mejor reutilización
- Comparación con Options API

### 4. Computed Properties
- Propiedades calculadas para valores derivados
- Caching automático de valores
- Uso en ambas APIs

### 5. toRefs
- Conversión de propiedades reactivas a refs individuales
- Mantenimiento de la reactividad al desestructurar
- Uso con props

### 6. Provide / Inject
- Comunicación entre componentes sin prop drilling
- Compartir datos entre componentes anidados
- Alternativa al pasar props manualmente

### 7. Expose
- Control de qué propiedades/métodos exponer al componente padre
- Uso de refs para acceder a componentes hijos
- Encapsulación de la lógica interna

### 8. Watch
- Observación de cambios en datos reactivos
- Callbacks cuando los valores cambian
- Recepción de valor nuevo y valor anterior
- Uso con refs y reactive

### 9. Refs
- Referencias reactivas a elementos del DOM
- Acceso directo a elementos HTML
- Uso de `ref(null)` para referencias de template

### 10. Script Setup
- Sintaxis simplificada de Composition API
- Menos código boilerplate
- Macros de compilación: `defineProps`, `defineExpose`
- Mejor rendimiento y developer experience

## 🚀 Project Setup

### Instalar dependencias
```bash
npm install
```

### Ejecutar en modo desarrollo
```bash
npm run serve
```

### Compilar para producción
```bash
npm run build
```

### Lints y corrección de código
```bash
npm run lint
```

## 📖 Estructura del Proyecto

```
src/
├── App.vue          # Componente principal con provide
├── main.js          # Punto de entrada
└── components/
    └── HomePage.vue # Componente con ejemplos de todas las APIs
```

## 🌿 Ramas del Repositorio

Cada concepto está en su propia rama para facilitar el seguimiento:

- `09-provide-inyect` - Ejemplos de provide/inject
- `10-refs` - Referencias a elementos del DOM
- `11-script-setup` - Implementación con script setup

## 🛠️ Tecnologías

- Vue 3
- JavaScript
- Babel
- Vue CLI

## 📝 Notas

Este proyecto demuestra las diferencias y similitudes entre Options API y Composition API, ayudando a entender cuándo usar cada enfoque.

### Customize configuration
See [Configuration Reference](https://cli.vuejs.org/config/).
