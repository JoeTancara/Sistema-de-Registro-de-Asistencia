# Sistema de Registro de Asistencia

Un sistema web para el control y registro de asistencia de empleados desarrollado con PHP, JavaScript y tecnologías modernas.

---
[![sistema-asistencia.png](https://i.postimg.cc/G2rkYCYG/sistema-asistencia.png)](https://postimg.cc/4KL7kjWx)
---

## 🎯 Características

- **Registro de Asistencia**: Captura automática de entrada y salida de empleados
- **Gestión de Usuarios**: Crear, editar y desactivar usuarios del sistema
- **Gestión de Departamentos**: Organizar usuarios por departamentos
- **Tipos de Usuario**: Define roles y permisos de acceso
- **Reportes Dinámicos**: Genera reportes de asistencia en PDF
- **Interfaz Intuitiva**: Diseño responsivo con Bootstrap 4
- **Gestión de Datos**: Tabla dinámica con DataTables para visualización de datos

## 🛠️ Tecnologías Utilizadas

- **Backend**: PHP 7
- **Frontend**: HTML5, Bootstrap 4, jQuery
- **Base de Datos**: MySQL/MariaDB
- **AJAX**: Para operaciones asincrónicas
- **DataTables**: Visualización y gestión de datos tabulares
- **FPDF**: Generación de reportes en PDF

## 📋 Requisitos Previos

- PHP 7 o superior
- MySQL 5.7 o MariaDB 10.4+
- Servidor Web (Apache, Nginx, etc.)
- Browser moderno con JavaScript habilitado

## 🚀 Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/JoeTancara/Sistema-de-Registro-de-Asistencia.git
cd Sistema-de-Registro-de-Asistencia
```

### 2. Crear la base de datos

- Abre tu gestor de base de datos (phpMyAdmin, MySQL Workbench, etc.)
- Importa el archivo `control_asistencia.sql`:
  ```bash
  mysql -u root -p < control_asistencia.sql
  ```
- O mediante phpMyAdmin: Importa → selecciona `control_asistencia.sql`

### 3. Configurar la conexión a la base de datos

Edita el archivo `admin/config/global.php`:

```php
<?php
define("DB_HOST", "localhost");      // Host del servidor
define("DB_USERNAME", "root");       // Usuario de MySQL
define("DB_PASSWORD", "");           // Contraseña de MySQL
define("DB_NAME", "control_asistencia");  // Nombre de la base de datos
define("DB_ENCODE", "utf8");         // Codificación
?>
```

### 4. Colocar los archivos en el servidor

Copia todo el contenido a tu carpeta web (ej: `htdocs` en XAMPP o `www` en WAMP):

```
htdocs/
└── Sistema-de-Registro-de-Asistencia/
    ├── admin/
    ├── ajax/
    ├── modelos/
    ├── vistas/
    ├── index.php
    ├── control_asistencia.sql
    └── README.md
```

### 5. Acceder al sistema

Abre tu navegador y dirígete a:

```
http://localhost/Sistema-de-Registro-de-Asistencia/
```

## 🔐 Credenciales de Acceso Predeterminadas

Al instalar, puedes acceder con:

- **Usuario**: `admin`
- **Contraseña**: `admin`

⚠️ **Recomendación**: Cambia las credenciales por defecto después de la instalación.

## 📁 Estructura del Proyecto

```
├── admin/                      # Panel administrativo
│   ├── ajax/                   # Archivos AJAX para operaciones
│   │   ├── asistencia.php
│   │   ├── departamento.php
│   │   ├── tipousuario.php
│   │   └── usuario.php
│   ├── config/
│   │   ├── Conexion.php       # Conexión a base de datos
│   │   └── global.php         # Configuración global
│   ├── files/                  # Almacenamiento de archivos
│   │   ├── materiales/
│   │   ├── negocio/
│   │   └── usuarios/
│   ├── modelos/               # Clases de modelo (MVC)
│   │   ├── Asistencia.php
│   │   ├── Departamento.php
│   │   ├── Tipousuario.php
│   │   └── Usuario.php
│   ├── vistas/               # Vistas del panel
│   │   ├── asistencia.php
│   │   ├── usuario.php
│   │   ├── departamento.php
│   │   ├── tipousuario.php
│   │   ├── header.php
│   │   ├── footer.php
│   │   └── scripts/
│   ├── reportes/             # Generación de reportes
│   │   ├── Factura.php
│   │   ├── exFactura.php
│   │   └── PDF_MC_Table.php
│   └── fpdf181/              # Librería FPDF
│
├── public/                    # Archivos públicos (CSS, JS, imágenes)
│   ├── css/
│   ├── js/
│   ├── fonts/
│   ├── images/
│   ├── img/
│   ├── datatables/
│   └── plugins/
│
├── vistas/                    # Vistas públicas
│   ├── login.php
│   ├── asistencia.php
│   ├── header.php
│   └── footer.php
│
├── control_asistencia.sql     # Dump de la base de datos
├── index.php                  # Punto de entrada
└── README.md                  # Este archivo
```

## 💻 Uso del Sistema

### Panel Administrativo

1. **Gestión de Usuarios**
   - Crear nuevos usuarios del sistema
   - Asignar departamentos y tipos de usuario
   - Cambiar contraseñas
   - Activar/desactivar usuarios

2. **Departamentos**
   - Crear y gestionar departamentos
   - Organizar empleados por área

3. **Tipos de Usuario**
   - Definir roles y niveles de acceso
   - Asignar permisos

4. **Registro de Asistencia**
   - Ver entrada y salida de empleados
   - Generar reportes de asistencia
   - Exportar datos en PDF

### Módulos Principales

#### Asistencia
- Captura automática de entrada/salida
- Búsqueda y filtrado por fecha
- Reporte consolidado de horas trabajadas

#### Usuarios
- CRUD completo de usuarios
- Gestión de imágenes de perfil
- Asignación de código de empleado

#### Reportes
- Reportes PDF personalizados
- Estadísticas de asistencia
- Exportación de datos

## 🔄 Flujo de Trabajo AJAX

El sistema utiliza AJAX para operaciones sin recarga de página:

```
Frontend (jQuery) → AJAX Request → Backend (PHP) → Database
                ↓
           Response JSON ← DataTables Update
```

Los archivos AJAX se encuentran en:
- `admin/ajax/asistencia.php`
- `admin/ajax/usuario.php`
- `admin/ajax/departamento.php`
- `admin/ajax/tipousuario.php`

## 🗄️ Esquema de Base de Datos

### Tablas Principales

**usuarios**
- Información de usuarios del sistema
- Roles, departamentos, estado

**asistencia**
- Registro de entrada/salida
- Timestamp automático
- Tipo de registro (Entrada/Salida)

**departamentos**
- Listado de departamentos
- Descripción y estado

**tipousuario**
- Tipos/roles de usuario
- Permisos asociados

## 🐛 Solución de Problemas

### Error de conexión a base de datos
```
"Ups parece que falló en la conexion con la base de datos"
```
**Solución**: Verifica las credenciales en `admin/config/global.php`

### Página en blanco
- Verifica que PHP esté correctamente instalado
- Revisa los logs de error del servidor (`error_log`)
- Asegúrate de que la extensión MySQLi esté habilitada

### Problemas con reportes PDF
- Verifica que la carpeta `reportes/` tenga permisos de escritura
- Asegúrate de que FPDF esté correctamente instalado

## 🔐 Seguridad

⚠️ **Notas Importantes**:

1. **Cambiar credenciales por defecto** inmediatamente después de la instalación
2. **Usar HTTPS** en producción
3. **Validar inputs** en el servidor (actualmente hay riesgo de SQL Injection)
4. **Usar prepared statements** en lugar de concatenación de strings
5. **Encriptar passwords** con `password_hash()` en lugar de MD5

## 📝 Mejoras Futuras

- [ ] Implementar autenticación con tokens JWT
- [ ] Usar prepared statements para mayor seguridad
- [ ] Agregar validación de entrada mejorada
- [ ] Crear API REST
- [ ] Implementar logs de auditoría
- [ ] Dashboard con gráficos de asistencia
- [ ] Exportación a Excel y otros formatos
- [ ] Notificaciones por email

## 👨‍💻 Autor

**Joe Tancara** - [GitHub](https://github.com/JoeTancara)

## 📄 Licencia

Este proyecto está bajo licencia MIT. Ver `LICENSE` para más detalles.

## 📞 Soporte

Para reportar bugs o solicitar features, abre un [issue en GitHub](https://github.com/JoeTancara/Sistema-de-Registro-de-Asistencia/issues).

## 🙏 Agradecimientos

- Librería [FPDF](http://www.fpdf.org/) para generación de PDF
- [Bootstrap](https://getbootstrap.com/) para el diseño responsivo
- [jQuery](https://jquery.com/) y [DataTables](https://datatables.net/) para interactividad

---

**Última actualización**: 29 de enero de 2026
