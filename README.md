# Flornex

> Aplicación web progresiva (PWA) para gestión integral de negocios artesanales

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Angular](https://img.shields.io/badge/Angular-v22+-red.svg)](https://angular.io/)
[![Node](https://img.shields.io/badge/Node-v24+-green.svg)](https://nodejs.org/)

---

## 📋 Tabla de Contenidos

- [Descripción](#-descripción)
- [Características Principales](#-características-principales)
- [Tecnologías Utilizadas](#-tecnologías-utilizadas)
- [Requisitos Previos](#-requisitos-previos)
- [Instalación](#-instalación)
- [Uso](#-uso)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Arquitectura](#-arquitectura)

---

## 🎯 Descripción

**Flornex** es una aplicación web progresiva (PWA) moderna y completa diseñada para centralizar y optimizar la gestión integral de negocios, especialmente enfocada en comercios de productos personalizados y artesanales.

### ¿Qué es Flornex?

Flornex es una solución todo-en-uno que permite gestionar eficientemente todos los aspectos operativos de tu negocio desde una única plataforma:

- 📦 **Gestión de Pedidos**: Control completo del ciclo de vida de cada pedido
- 👥 **Base de Datos de Clientes**: Registro detallado con historial y preferencias
- 🎨 **Catálogo de Productos**: Organización y seguimiento de tu inventario
- 💰 **Control de Pagos**: Seguimiento de transacciones y estado de cobros
- 📊 **Inventario**: Gestión de stock y materiales
- 🚚 **Seguimiento de Entregas**: Control del estado y programación de envíos

### Características Técnicas

**Progressive Web App (PWA)**
- ✅ Funciona en cualquier dispositivo: móviles, tabletas y ordenadores
- ✅ Instalable como aplicación nativa sin pasar por tiendas
- ✅ Modo offline: trabaja sin conexión a Internet
- ✅ Sincronización automática cuando vuelves a estar online
- ✅ Actualizaciones automáticas y transparentes

**Diseño Adaptativo**
- 📱 Interfaz responsive optimizada para todos los tamaños de pantalla
- 🎨 Diseño minimalista e intuitivo que facilita la navegación
- ⚡ Rendimiento optimizado para carga rápida
- 🌙 Experiencia de usuario fluida y sin fricciones

### ¿Por qué Flornex?

**Centralización Total**
Todo lo que necesitas para gestionar tu negocio en un solo lugar. Olvídate de múltiples hojas de cálculo, notas dispersas y aplicaciones diferentes para cada tarea.

**Accesibilidad Multiplataforma**
Consulta y gestiona tu negocio desde cualquier dispositivo. Ya sea en tu taller con el ordenador, atendiendo clientes con la tablet, o revisando pedidos desde el móvil.

**Trabajo Sin Límites**
Gracias a su capacidad offline, puedes seguir trabajando aunque no tengas conexión a Internet. Todos los cambios se sincronizan automáticamente cuando te reconectas.

**Productividad Mejorada**
Reduce el tiempo dedicado a tareas administrativas y céntrate en lo que realmente importa: crear productos excepcionales y atender a tus clientes.

### Público Objetivo

Flornex está diseñado especialmente para:
- 🌸 Negocios de flores eternas y arreglos florales personalizados
- 🎁 Creadores de cajas regalo y productos artesanales
- ⭐ Artesanos de cuadros estelares y productos customizados
- 💼 Autónomos y pequeños negocios que buscan profesionalizar su gestión
- 🏪 Emprendedores que necesitan una solución integral sin complicaciones técnicas

---

## 🛠 Tecnologías Utilizadas

- **Framework**: Angular 22
- **Lenguaje**: TypeScript 5.x
- **Estilos**: SCSS
- **Arquitectura**: Feature-Based con Componentes Standalone
- **Routing**: Lazy Loading

---

## 📦 Requisitos Previos

- **Node.js**: v18.x o superior
- **npm**: v9.x o superior
- **Angular CLI**: v22.x

```bash
# Verificar versiones instaladas
node --version
npm --version
ng version
```

---

## 🚀 Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/flornex.git
cd flornex
```

### 2. Instalar dependencias

```bash
npm install
```

### 3. Iniciar el servidor de desarrollo

```bash
ng serve
```

La aplicación estará disponible en `http://localhost:4200`

---

## 💻 Uso

```bash
# Desarrollo
ng serve

# Build de producción
ng build

# Ejecutar tests
ng test
```

---

## 📁 Estructura del Proyecto

```
flornex/
├── src/
│   ├── app/
│   │   ├── core/              # Servicios globales, guards, interceptors
│   │   ├── shared/            # Componentes y recursos reutilizables
│   │   ├── layout/            # Estructura visual y navegación
│   │   ├── features/          # Funcionalidades por módulo
│   │   │   ├── auth/
│   │   │   ├── dashboard/
│   │   │   ├── orders/
│   │   │   ├── customers/
│   │   │   ├── products/
│   │   │   ├── inventory/
│   │   │   ├── payments/
│   │   │   ├── deliveries/
│   │   │   ├── suppliers/
│   │   │   └── settings/
│   │   ├── app.component.ts
│   │   ├── app.config.ts
│   │   └── app.routes.ts
│   ├── assets/
│   ├── styles/
│   └── index.html
└── angular.json
```

---

## 🏗 Arquitectura

**Feature-Based Architecture** con componentes standalone y lazy loading para optimizar el rendimiento y la escalabilidad.

Cada feature es independiente y se carga bajo demanda, mejorando los tiempos de carga inicial.

