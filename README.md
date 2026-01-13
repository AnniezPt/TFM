# MARKAI - Consultora de Marketing Híbrida con IA

![MARKAI](https://img.shields.io/badge/MARKAI-Marketing%20con%20IA-6366f1?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## 📋 Descripción

**MARKAI** es una landing page para una consultora de marketing híbrida que utiliza Inteligencia Artificial para generar planes de marketing personalizados para PYMEs y autónomos en España.

### Propuesta de valor
- 🎯 **Plan de marketing gratuito** generado por IA en ~1 hora
- 📄 **Versión impresa opcional** por 19,99€ (tripwire)
- 🚀 **Servicios de implementación** bajo demanda
- 🇪🇸 **Enfocado al mercado español**

## ✨ Características

### Diseño
- 🌙 Dark mode premium con estética de agencia tech
- 🎨 Gradientes púrpura/rosa como identidad de marca
- 📱 100% responsive (desktop, tablet, móvil)
- ✨ Animaciones de scroll y micro-interacciones

### Funcionalidades
- 📝 Formulario multi-paso (3 fases) completamente funcional
- 🔔 Modal de confirmación tras envío
- 🧭 Navegación suave con scroll
- 📊 Secciones: Hero, Stats, Proceso, Propuesta de valor, Precios, Servicios, Testimonios, CTA

### Tecnologías
- HTML5 semántico
- CSS3 con variables personalizadas
- JavaScript vanilla (sin dependencias)
- Google Fonts (Outfit)
- SVG icons inline

## 🚀 Instalación

### Opción 1: Abrir directamente
```bash
# Simplemente abre index.html en tu navegador
open index.html
```

### Opción 2: Servidor local
```bash
# Con Python
python -m http.server 8000

# Con Node.js (npx)
npx serve .

# Con PHP
php -S localhost:8000
```

### Opción 3: Deploy en GitHub Pages
1. Sube este repositorio a GitHub
2. Ve a Settings > Pages
3. Selecciona la rama `main` y carpeta `/ (root)`
4. ¡Tu web estará disponible en `https://tu-usuario.github.io/markai-web`!

## 📁 Estructura del proyecto

```
markai-web/
├── index.html          # Página principal (todo incluido)
├── README.md           # Este archivo
├── LICENSE             # Licencia MIT
└── .gitignore          # Archivos ignorados por Git
```

## 🎯 Secciones de la web

| Sección | Descripción |
|---------|-------------|
| **Hero** | Propuesta de valor principal con CTA |
| **Stats** | Datos del mercado español (2.9M PYMEs, +33% éxito, etc.) |
| **Cómo funciona** | 3 pasos: Brief → IA trabaja → Recibe plan |
| **Propuesta de valor** | Comparativa vs consultoría tradicional |
| **Precios** | Plan gratis + opción impresa 19,99€ |
| **Servicios** | 8 categorías de implementación (SEO, RRSS, Email, etc.) |
| **Testimonios** | 3 casos de clientes ficticios |
| **CTA Final** | Captura de email + botón de acción |

## 🛠️ Personalización

### Cambiar colores
Edita las variables CSS en `:root`:
```css
:root {
    --bg: #0a0a0f;           /* Fondo principal */
    --card: #12121a;         /* Fondo de cards */
    --accent: #6366f1;       /* Color principal */
    --grad: linear-gradient(135deg, #6366f1, #a855f7, #ec4899); /* Gradiente */
}
```

### Cambiar tipografía
Reemplaza la importación de Google Fonts y la variable `font-family`.

### Añadir backend
El formulario está preparado para conectar con:
- Zapier / Make
- Google Sheets API
- Backend propio (Node.js, Python, PHP)
- Servicios de email marketing (Mailchimp, Brevo, etc.)

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo [LICENSE](LICENSE) para más detalles.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:
1. Haz fork del proyecto
2. Crea una rama (`git checkout -b feature/nueva-funcionalidad`)
3. Commit tus cambios (`git commit -m 'Añade nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Abre un Pull Request

## 📧 Contacto

Desarrollado como proyecto de TFM para una consultora de marketing híbrida con IA.

---

⭐ Si te ha sido útil, ¡dale una estrella al repo!
