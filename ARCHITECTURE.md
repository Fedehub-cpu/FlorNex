# Arquitectura del Proyecto Flornex

Este documento describe la arquitectura Feature-Based implementada en el proyecto Flornex.

## 📐 Tipo de Arquitectura

**Feature-Based Architecture** con componentes standalone y lazy loading.

## 📂 Estructura de Carpetas

```
src/app/
├── core/                          # Elementos globales singleton
│   ├── guards/                    # Guards de protección de rutas
│   ├── interceptors/              # Interceptores HTTP
│   ├── services/                  # Servicios globales
│   └── models/                    # Interfaces y modelos compartidos
│
├── shared/                        # Recursos reutilizables
│   ├── components/                # Componentes UI compartidos
│   ├── directives/                # Directivas personalizadas
│   ├── pipes/                     # Pipes de transformación
│   └── utils/                     # Utilidades y helpers
│
├── layout/                        # Estructura visual y navegación
│   └── [Componentes de layout]
│
├── features/                      # Funcionalidades de negocio
│   ├── auth/                      # Autenticación
│   ├── dashboard/                 # Panel principal
│   ├── orders/                    # Gestión de pedidos
│   ├── customers/                 # Gestión de clientes
│   ├── products/                  # Catálogo de productos
│   ├── inventory/                 # Control de inventario
│   ├── payments/                  # Seguimiento de pagos
│   ├── deliveries/                # Gestión de entregas
│   ├── suppliers/                 # Gestión de proveedores
│   └── settings/                  # Configuración
│
├── app.ts                         # Componente raíz
├── app.config.ts                  # Configuración de la aplicación
└── app.routes.ts                  # Configuración de rutas principales
```

## 🎯 Principios de la Arquitectura

### 1. Separación de Responsabilidades
- **Core**: Funcionalidad global y única instancia
- **Shared**: Recursos reutilizables sin lógica de negocio
- **Features**: Módulos independientes con su propia lógica
- **Layout**: Estructura visual separada del contenido

### 2. Componentes Standalone
- Todos los componentes son standalone (Angular 14+)
- Sin necesidad de NgModules
- Importaciones explícitas y tree-shaking optimizado

### 3. Lazy Loading
- Cada feature se carga bajo demanda
- Mejora el tiempo de carga inicial
- Optimización automática del bundle

### 4. Escalabilidad
- Estructura modular que permite crecer sin refactorización
- Cada feature es independiente
- Fácil de mantener y testear

## 📋 Convenciones

### Estructura Interna de Features
Cada feature puede organizarse internamente según necesite:

```
feature-name/
├── pages/              # Componentes de página (rutas)
├── components/         # Componentes específicos
├── services/           # Servicios de la feature
├── models/             # Modelos/interfaces específicos
└── feature.routes.ts   # Configuración de rutas lazy
```

### Nomenclatura
- Carpetas: `kebab-case` (minúsculas con guiones)
- Archivos: `nombre.tipo.ts` (ej: `user.service.ts`, `auth.guard.ts`)
- Componentes: `PascalCase` en el código
- Selectores: `app-nombre-componente`

## 🚀 Ventajas de esta Arquitectura

1. **Mantenibilidad**: Código organizado y fácil de localizar
2. **Escalabilidad**: Agregar nuevas features sin afectar las existentes
3. **Performance**: Lazy loading optimiza la carga
4. **Testabilidad**: Módulos independientes facilitan el testing
5. **Colaboración**: Múltiples desarrolladores pueden trabajar en paralelo
6. **Mobile-First**: Estructura optimizada para PWA

## 🔧 Configuración Técnica

- **Angular**: 22.1.4
- **TypeScript**: 5.x
- **Estilos**: SCSS
- **Routing**: Standalone con lazy loading
- **Patrón**: Feature-Based Architecture

## 📝 Próximos Pasos

A medida que se desarrollen las features, cada una deberá:

1. Crear sus propias rutas con lazy loading
2. Implementar componentes standalone
3. Mantener servicios específicos dentro de la feature
4. Documentar su funcionalidad en su propio README

## 🎨 Consideraciones Mobile-First

La aplicación está diseñada para:
- Dispositivos móviles (iPhone, Android)
- Tabletas (iPad)
- Desktop (PC)

Priorizar diseño responsive y touch-friendly en todos los componentes.
