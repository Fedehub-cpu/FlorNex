# Features Module

Contiene todas las funcionalidades de negocio organizadas por módulos independientes.

Cada feature se carga de forma lazy (bajo demanda) para optimizar el rendimiento.

## Features disponibles

- **auth**: Autenticación y gestión de sesión
- **dashboard**: Panel principal con resumen y métricas
- **orders**: Gestión completa de pedidos
- **customers**: Gestión de clientes
- **products**: Catálogo y gestión de productos
- **inventory**: Control de stock e inventario
- **payments**: Seguimiento de pagos y transacciones
- **deliveries**: Gestión de entregas y envíos
- **suppliers**: Gestión de proveedores
- **settings**: Configuración de la aplicación

## Estructura de cada feature

Cada feature puede organizarse internamente según sus necesidades:

```
feature-name/
├── pages/          # Páginas principales (componentes de ruta)
├── components/     # Componentes específicos de la feature
├── services/       # Servicios específicos
├── models/         # Modelos/interfaces específicos
└── feature.routes.ts  # Configuración de rutas lazy
```
