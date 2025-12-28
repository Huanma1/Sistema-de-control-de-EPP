# Sistema-de-control-de-EPP
Sistema integral para la gestión del ciclo de vida de los equipos de protección individual (EPI) en entornos industriales, con registros digitales, verificación de identidad basada en QR y una robusta API RESTful.
# EPP Control System - Gestión Industrial de Activos y Equipos

![Laravel](https://img.shields.io/badge/Laravel-10-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.1-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Status](https://img.shields.io/badge/Status-En_Desarrollo-yellow?style=for-the-badge)

**EPP Control System** es una plataforma tecnológica integral diseñada para optimizar la gestión de Activos y Equipos de Protección Personal (EPP) en entornos industriales y de minería. El sistema resuelve la problemática del control de inventario asignado a trabajadores, digitalizando el ciclo completo desde la solicitud hasta la devolución.

Este repositorio contiene el código fuente del **Backend (API RESTful)** y el **Panel Administrativo Web**.

---

## 🚀 Características Clave y Desafíos Técnicos

### 1. Sistema de Actas Digitales Dinámicas
El núcleo del sistema es la generación y control de registros de entrega y recepción.
- **Desafío**: Reemplazar el uso de papel en terreno por un flujo 100% digital.
- **Solución**: Implementación de formularios dinámicos que generan documentos PDF en tiempo real, sirviendo como respaldo legal de la transacción de equipos.

### 2. Autenticación y Seguridad Avanzada
- **API Security**: Implementación de **Laravel Sanctum** para asegurar los endpoints consumidos por aplicaciones externas y clientes móviles.
- **Control de Acceso (RBAC)**: Uso de roles y permisos configurables para gestionar diversos niveles de acceso (Administración, Almacén, Operaciones).
- **Validación de Identidad**: Integración de escaneo de **Códigos QR** (basados en documentos de identidad) para validación rápida y segura en puntos de entrega.

### 3. Gestión de Dotación y RRHH
Relaciones complejas de recursos humanos modeladas para el entorno industrial:
- **Contratos y Turnos**: Lógica de negocio para segmentar trabajadores por faena, contrato y turno, permitiendo un control preciso de la dotación activa.
- **Carga Masiva**: Herramientas integradas para la importación y actualización de grandes volúmenes de datos de personal.

### 4. API RESTful de Integración
Diseño de una arquitectura robusta para la comunicación con aplicaciones móviles.
- **Arquitectura**: Clean API design con respuestas JSON estandarizadas.
- **Middleware**: Capas de seguridad y validación de datos en cada petición.

---

## 🛠️ Stack Tecnológico

- **Backend Framework**: Laravel 10.x
- **Base de Datos**: MySQL (Relacional)
- **Frontend Admin**: Blade Templates + Bootstrap 5 + ES6 JavaScript.
- **Librerías Destacadas**:
  - Gestión de Roles y Permisos.
  - Generación dinámica de reportes PDF.
  - Engine de generación y lectura de códigos QR.

---

## 📸 Vistas Previas

| Panel Principal | Gestión de Equipos |
|-----------|------------------|
| ![Dashboard Placeholder](https://via.placeholder.com/400x200?text=Dashboard+Admin) | ![View Placeholder](https://via.placeholder.com/400x200?text=Control+de+Inventario) |

---

## 🔧 Instalación Local

1.  **Clonar Repositorio**
    ```bash
    git clone https://github.com/tu-usuario/epp-control-system.git
    cd epp-control-system
    ```

2.  **Instalar dependencias**
    ```bash
    composer install
    npm install && npm run build
    ```

3.  **Configurar entorno**
    ```bash
    cp .env.example .env
    php artisan key:generate
    ```

4.  **Base de Datos**
    ```bash
    php artisan migrate --seed
    ```

5.  **Correr servidor**
    ```bash
    php artisan serve
    ```

---

## 📄 Licencia

Este proyecto es software de código abierto distribuido bajo la licencia [MIT](https://opensource.org/licenses/MIT) (o licencia personalizada según prefieras).
