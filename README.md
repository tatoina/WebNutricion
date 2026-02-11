# WebNutri - Página Web Profesional

Página web profesional para tu negocio de nutrición.

## 📁 Archivos

- `index.html` - Página principal
- `styles.css` - Estilos CSS
- `script.js` - Funcionalidad JavaScript

## ✨ Características

- **Diseño Responsive**: Se adapta a móviles, tablets y escritorio
- **Navegación Suave**: Scroll animado entre secciones
- **Formulario de Contacto**: Con validación de campos
- **Banners Publicitarios**: 2 espacios para promociones
- **Efectos Visuales**: Animaciones sutiles y profesionales

## 🎨 Personalización

### Cambiar Colores

Edita las variables CSS en `styles.css` (líneas 2-11):

```css
--primary-color: #2d6a4f;    /* Color principal */
--secondary-color: #52b788;   /* Color secundario */
--accent-color: #d4a574;      /* Color de acentos */
```

### Modificar Textos

Edita el archivo `index.html` y cambia:
- Nombre del negocio (línea 11 y 22)
- Título y descripción del Hero
- Información personal en "Quién Soy"
- Servicios ofrecidos
- Datos de contacto (email, teléfono)

### Añadir Imágenes

Reemplaza el placeholder en la sección "Quién Soy":
1. Guarda tu imagen en la misma carpeta
2. En `index.html`, busca la sección `.image-placeholder`
3. Reemplaza el `<div>` por: `<img src="tu-imagen.jpg" alt="Descripción">`

### Modificar Banners Publicitarios

Busca las secciones `.ad-banner` en `index.html` y personaliza:
- Texto del banner
- Enlace del botón
- Emojis y etiquetas

### Configurar Formulario

El formulario actualmente simula el envío. Para hacerlo funcional:

**Opción 1: FormSubmit (Gratis)**
1. Ve a [formsubmit.co](https://formsubmit.co)
2. Reemplaza en `index.html` línea 282:
```html
<form action="https://formsubmit.co/TU-EMAIL" method="POST">
```

**Opción 2: EmailJS (Gratis con límite)**
1. Registra en [emailjs.com](https://www.emailjs.com)
2. Sigue su documentación para integrar

## 🚀 Cómo Visualizar

1. **Abrir directamente**: Doble clic en `index.html`
2. **Con Live Server** (recomendado para desarrollo):
   - Instala la extensión "Live Server" en VS Code
   - Click derecho en `index.html` → "Open with Live Server"

## 📱 Redes Sociales

Actualiza los enlaces de redes sociales en:
- Sección de contacto (líneas 361-363)
- Footer (líneas 398-401)

## 🔧 Mejoras Futuras

- Añadir imágenes reales
- Integrar Google Maps para ubicación
- Conectar formulario con email real
- Añadir blog de artículos
- Integrar chat de WhatsApp flotante
- Sistema de reservas online

## 📄 Licencia

Uso personal y comercial permitido.

---

**Desarrollado para WebNutri - 2026**
