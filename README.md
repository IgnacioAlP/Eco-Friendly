# 🌱 Eco-Friendly

### Sistema de Gestión Ambiental y Sostenibilidad

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.x-000000?style=for-the-badge&logo=flask&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

---

## 📋 Descripción del Proyecto

**Eco-Friendly** es una aplicación web diseñada para la gestión integral de datos ambientales y productos ecológicos. Desarrollada con Flask y siguiendo una arquitectura MVC (Modelo-Vista-Controlador), proporciona una plataforma robusta, modular y escalable para el manejo de información relacionada con la sostenibilidad y el cuidado del medio ambiente.

La aplicación permite administrar productos ecológicos, categorías, marcas, usuarios y transacciones, facilitando la promoción de prácticas sostenibles y el comercio responsable de productos amigables con el medio ambiente.

---

## ✨ Características Principales

- 🌱 **Gestión de Productos Ecológicos**: Administración completa de productos ambientalmente responsables con información detallada
- 🔐 **Sistema de Autenticación**: Control de acceso para usuarios y administradores
- 📊 **Dashboard Administrativo**: Panel de control con visualización de datos y estadísticas
- 🗂️ **Arquitectura MVC Organizada**: Código estructurado y fácil de mantener
- 💾 **Base de Datos Integrada**: Sistema de persistencia con MySQL
- 📱 **Interfaz Responsive**: Diseño adaptable a diferentes dispositivos
- ♻️ **Gestión de Categorías**: Organización por categorías de productos ecológicos
- 🌍 **Sistema de Envíos**: Gestión de envíos por ubicación geográfica (departamentos, provincias, distritos)
- 🎨 **Sistema de Presentaciones**: Manejo de colores, tallas y variantes de productos

---

## 🛠️ Tecnologías Utilizadas

### Backend
- **Python 3.8+**: Lenguaje de programación principal
- **Flask 3.x**: Framework web ligero y flexible
- **PyMySQL**: Conector para base de datos MySQL

### Frontend
- **HTML5**: Estructura de las páginas web
- **CSS3**: Estilos y diseño visual
- **JavaScript**: Interactividad del lado del cliente
- **Jinja2**: Motor de plantillas para renderizado dinámico

### Base de Datos
- **MySQL**: Sistema de gestión de base de datos relacional

### Arquitectura
- **Patrón MVC**: Separación clara entre Modelos, Vistas y Controladores

---

## 📋 Requisitos Previos

Antes de instalar y ejecutar la aplicación, asegúrate de tener instalado:

- **Python 3.8 o superior**
- **pip** (gestor de paquetes de Python)
- **MySQL** (servidor de base de datos)
- **Entorno virtual** (recomendado para aislar dependencias)

---

## 🚀 Instalación

Sigue estos pasos para configurar el proyecto en tu máquina local:

### 1. Clonar el Repositorio

```bash
git clone https://github.com/IgnacioAlP/Eco-Friendly.git
cd Eco-Friendly
```

### 2. Crear y Activar Entorno Virtual

**En Windows:**
```bash
python -m venv .venv
.venv\Scripts\activate
```

**En Linux/Mac:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Instalar Dependencias

Si existe un archivo `requirements.txt`:
```bash
pip install -r requirements.txt
```

Si no existe, instalar las dependencias principales:
```bash
pip install flask pymysql
```

---

## ⚙️ Configuración

### Configuración de Base de Datos

1. Crear una base de datos MySQL llamada `eco-friendly`:

```sql
CREATE DATABASE `eco-friendly` CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

2. Configurar las credenciales en el archivo `bd.py`:

```python
def obtener_conexion():
    return pymysql.connect(
        host='localhost',
        port=3306,
        user='root',
        password='tu_contraseña',  # Actualizar con tu contraseña
        db='eco-friendly'
    )
```

3. Importar el esquema de la base de datos (si existe un archivo SQL de respaldo)

---

## 💻 Uso

### Ejecutar la Aplicación

1. Asegúrate de que el entorno virtual esté activado
2. Ejecuta el archivo principal:

```bash
python main.py
```

3. Abre tu navegador web y accede a:

```
http://localhost:5000
```

### Rutas Principales

- `/` o `/index` - Página principal
- `/dashboard` - Panel de administración
- `/registro_de_usuario` - Registro de nuevos usuarios
- `/acerca_de` - Información sobre el proyecto
- `/ubicanos` - Ubicación y contacto

---

## 📁 Estructura del Proyecto

```
Eco-Friendly/
├── .venv/                          # Entorno virtual de Python
├── Templates/                      # Plantillas HTML principales
├── templates/                      # Plantillas HTML adicionales
│   └── templates/                  # Subdirectorio de templates
├── clases/                         # Modelos de datos y lógica de negocio
│   └── clase_categoria.py         # Clase para manejo de categorías
├── controladores/                  # Controladores MVC
│   ├── controlador_categoria.py   # Gestión de categorías
│   ├── controlador_dashboard.py   # Dashboard y estadísticas
│   ├── controlador_departamento.py # Gestión de departamentos
│   ├── controlador_detalle_presentacion.py
│   ├── controlador_distrito.py    # Gestión de distritos
│   ├── controlador_envio.py       # Gestión de envíos
│   ├── controlador_genero.py      # Gestión de géneros
│   ├── controlador_grupo_edad.py  # Gestión de grupos de edad
│   ├── controlador_marca.py       # Gestión de marcas
│   ├── controlador_presentacion.py # Gestión de presentaciones
│   ├── controlador_producto.py    # Gestión de productos
│   ├── controlador_provincia.py   # Gestión de provincias
│   ├── controlador_tipo_producto.py
│   ├── controlador_tipo_usuario.py
│   ├── controlador_transaccion.py # Gestión de transacciones
│   └── controlador_usuario.py     # Gestión de usuarios
├── static/                         # Archivos estáticos
│   ├── css/                        # Hojas de estilo
│   ├── js/                         # Scripts JavaScript
│   └── img/                        # Imágenes y recursos visuales
├── bd.py                           # Configuración de base de datos
├── main.py                         # Punto de entrada de la aplicación
└── README.md                       # Este archivo
```

### Descripción de Componentes

- **main.py**: Archivo principal que contiene la aplicación Flask, define todas las rutas y maneja las peticiones HTTP
- **bd.py**: Módulo de configuración y conexión a la base de datos MySQL
- **clases/**: Contiene las clases del modelo que representan las entidades del negocio
- **controladores/**: Implementa la lógica de negocio y actúa como intermediario entre las vistas y los modelos
- **Templates/**: Plantillas HTML con Jinja2 para renderizar las vistas dinámicas
- **static/**: Recursos estáticos (CSS, JavaScript, imágenes) que se sirven directamente al cliente

---

## 🏗️ Arquitectura

La aplicación sigue el patrón de arquitectura **MVC (Modelo-Vista-Controlador)**:

```
┌─────────────────────┐
│  Cliente (Browser)  │
└──────────┬──────────┘
           │ HTTP Request
           ↓
┌─────────────────────┐
│    main.py (Flask)  │ ← Enrutamiento y manejo de peticiones
└──────────┬──────────┘
           │
           ↓
┌─────────────────────┐
│   Controladores/    │ ← Lógica de negocio
└──────────┬──────────┘
           │
           ↓
┌─────────────────────┐
│      Clases/        │ ← Modelos de datos
└──────────┬──────────┘
           │
           ↓
┌─────────────────────┐
│  Base de Datos      │ ← Persistencia (MySQL)
│    (eco-friendly)   │
└─────────────────────┘
```

### Flujo de Datos

1. El **Cliente** realiza una petición HTTP al servidor
2. **main.py** (Flask) recibe la petición y la enruta al controlador apropiado
3. Los **Controladores** procesan la lógica de negocio
4. Las **Clases** del modelo interactúan con la base de datos a través de `bd.py`
5. Los datos se procesan y retornan a través de la cadena hasta el cliente
6. Las **Plantillas** (Templates) renderizan la respuesta HTML con los datos obtenidos

---

## 🌟 Funcionalidades

### Gestión de Productos Ecológicos
- ✅ Registro de productos con información detallada
- ✅ Clasificación por categorías ambientales
- ✅ Gestión de marcas eco-friendly
- ✅ Control de presentaciones (colores, tallas)
- ✅ Manejo de stock y disponibilidad
- ✅ Sistema de descuentos y precios
- ✅ Carga de imágenes de productos

### Panel Administrativo
- ✅ Dashboard con estadísticas de ventas
- ✅ Visualización de productos más vendidos
- ✅ Gestión de usuarios y permisos
- ✅ Control de categorías y marcas
- ✅ Administración de tipos de producto

### Sistema de Ubicación y Envíos
- ✅ Gestión de departamentos, provincias y distritos
- ✅ Cálculo de costos de envío por ubicación
- ✅ Registro de direcciones de entrega

### Gestión de Usuarios
- ✅ Registro y autenticación de usuarios
- ✅ Diferentes tipos de usuario
- ✅ Control de estados (activo/inactivo)
- ✅ Gestión de perfiles

---

## 🔧 Desarrollo

### Modo Desarrollo

Para ejecutar la aplicación en modo desarrollo con recarga automática:

**Linux/Mac:**
```bash
export FLASK_ENV=development
export FLASK_APP=main.py
python main.py
```

**Windows:**
```bash
set FLASK_ENV=development
set FLASK_APP=main.py
python main.py
```

### Recomendaciones para Desarrollo

1. **Usar entorno virtual**: Siempre activa el entorno virtual antes de trabajar
2. **Base de datos de prueba**: Considera usar una base de datos separada para desarrollo
3. **Debug Mode**: El modo debug está habilitado en `main.py` para facilitar el desarrollo
4. **Estructura de código**: Mantén la separación de responsabilidades siguiendo el patrón MVC

---

## 🤝 Contribución

Las contribuciones son bienvenidas y apreciadas. Para contribuir al proyecto:

1. **Fork** el repositorio
2. Crea una **rama** para tu feature:
   ```bash
   git checkout -b feature/nueva-funcionalidad
   ```
3. **Commit** tus cambios:
   ```bash
   git commit -m "Agregar nueva funcionalidad ecológica"
   ```
4. **Push** a la rama:
   ```bash
   git push origin feature/nueva-funcionalidad
   ```
5. Abre un **Pull Request** describiendo tus cambios

### Guías de Contribución

- Mantén el código limpio y bien documentado
- Sigue las convenciones de estilo de Python (PEP 8)
- Asegúrate de que tu código funcione correctamente antes de hacer push
- Escribe mensajes de commit descriptivos y claros
- Respeta la estructura MVC del proyecto
- Prueba tus cambios en diferentes escenarios

---

## 📝 Notas Adicionales

### Variables de Entorno

Para una mayor seguridad en producción, considera usar variables de entorno para:
- Credenciales de base de datos
- Secret key de Flask
- Configuración de modo debug

### Seguridad

- Cambia las credenciales predeterminadas de la base de datos
- No expongas información sensible en el código
- Usa HTTPS en producción
- Implementa validación de entrada de usuarios
- Mantén las dependencias actualizadas

---

## 📄 Licencia

Este proyecto no tiene una licencia especificada actualmente. Por favor, contacta al autor para obtener información sobre los términos de uso.

---

## 👤 Autor

**IgnacioAlP**

- GitHub: [@IgnacioAlP](https://github.com/IgnacioAlP)
- Proyecto: [Eco-Friendly](https://github.com/IgnacioAlP/Eco-Friendly)

---

## 🌍 Compromiso Ambiental

Este proyecto promueve prácticas sostenibles y el uso responsable de recursos. Al utilizar esta aplicación, contribuyes a la difusión de productos ecológicos y al cuidado del medio ambiente.

### ♻️ Juntos por un futuro más verde

---

## 📞 Soporte

Si encuentras algún problema o tienes sugerencias, por favor:

1. Abre un **Issue** en GitHub
2. Describe el problema detalladamente
3. Incluye pasos para reproducir el error (si aplica)
4. Comparte capturas de pantalla si es relevante

---

<div align="center">

### 🌳 Hecho con 💚 para un mundo más sustentable 🌿

[![GitHub](https://img.shields.io/badge/GitHub-IgnacioAlP-181717?style=for-the-badge&logo=github)](https://github.com/IgnacioAlP)

</div>
