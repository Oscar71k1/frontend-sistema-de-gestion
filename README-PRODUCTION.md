# Frontend - Sistema Universitario

## 🚀 Despliegue en Producción

### **URLs del Sistema:**
- **Gateway:** `https://gateway-2cephsf20-ofs-projects-1419b589.vercel.app`
- **Frontend:** Usar `production.html` para producción

### **Configuración:**

1. **Archivo de configuración:** `production-config.js`
2. **Página principal:** `production.html`
3. **API Base URL:** Configurada para usar el gateway de Vercel

### **Funcionalidades:**

#### **Autenticación:**
- ✅ Registro de usuarios
- ✅ Login de usuarios
- ✅ Gestión de sesiones
- ✅ Logout

#### **Gestión de Pagos:**
- ✅ Crear pagos
- ✅ Ver pagos del usuario
- ✅ Filtrar por estado
- ✅ Actualizar estado de pagos

#### **Dashboard:**
- ✅ Información del usuario
- ✅ Pagos recientes
- ✅ Navegación intuitiva

### **Endpoints Utilizados:**

#### **Usuarios:**
- `POST /api/usuarios/registro` - Registro de usuario
- `POST /api/usuarios/login` - Login de usuario
- `GET /api/usuarios/perfil/:id` - Obtener perfil
- `GET /api/usuarios/validar/:id` - Validar usuario

#### **Pagos:**
- `POST /api/pagos/crear` - Crear pago
- `GET /api/pagos/usuario/:usuarioId` - Pagos de usuario
- `GET /api/pagos/:id` - Pago específico
- `PUT /api/pagos/:id/estado` - Actualizar estado

### **Cómo Usar:**

1. **Abrir `production.html`** en el navegador
2. **Registrar un usuario** o usar credenciales existentes
3. **Iniciar sesión** con las credenciales
4. **Crear pagos** desde el dashboard
5. **Gestionar pagos** desde la sección de pagos

### **Desarrollo Local:**

Para desarrollo local, usar:
- `index.html` - Página principal
- `config.js` - Configuración local
- `app.js` - Lógica de la aplicación

### **Producción:**

Para producción, usar:
- `production.html` - Página principal
- `production-config.js` - Configuración de producción
- `app.js` - Lógica de la aplicación

### **Características:**

- ✅ **Responsive Design** - Funciona en móviles y desktop
- ✅ **Modern UI** - Interfaz moderna y intuitiva
- ✅ **Real-time Updates** - Actualizaciones en tiempo real
- ✅ **Error Handling** - Manejo de errores robusto
- ✅ **Loading States** - Estados de carga
- ✅ **Toast Notifications** - Notificaciones de usuario

### **Tecnologías:**

- **HTML5** - Estructura
- **CSS3** - Estilos
- **JavaScript ES6+** - Lógica
- **Font Awesome** - Iconos
- **Google Fonts** - Tipografías

### **Compatibilidad:**

- ✅ Chrome 80+
- ✅ Firefox 75+
- ✅ Safari 13+
- ✅ Edge 80+
- ✅ Mobile browsers

## 🎉 **¡Sistema Completo Funcionando!**

El frontend está completamente integrado con el sistema de microservicios desplegado en Vercel.

