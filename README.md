# 🎮 Gaming Setup - Portal de Videojuegos

Un sitio web moderno y responsivo dedicado a los mejores videojuegos de disparos en tercera persona. Con diseño futurista, acordeones interactivos y efectos visuales increíbles.

## 📁 Estructura del Proyecto

```
mi-pagina/
├── index.html                    # Página principal - Hub de juegos
├── views/
│   ├── gears-of-war.html        # Página de Gears of War
│   ├── halo.html                # Página de Halo (próximamente)
│   ├── resident-evil.html       # Página de Resident Evil (próximamente)
│   └── call-of-duty.html        # Página de Call of Duty (próximamente)
├── img/                          # Imágenes y recursos
│   ├── fondo2.png
│   ├── logo_gears.png
│   ├── gears-of-war-fondo2.jpg
│   └── gears-of-war-2-portada.jpg
├── styles/                       # Estilos CSS
│   ├── main.css                 # Estilos globales e index
│   └── gears-of-war.css         # Estilos específicos Gears of War
├── .gitignore                    # Configuración Git
├── .vscode/                      # Configuración VS Code
│   └── settings.json
└── README.md                     # Documentación
```

## 🚀 Características

✨ **Diseño Responsivo**
- Mobile-first approach
- Breakpoints para tablet (768px) y móvil (480px)
- Optimizado para todos los dispositivos

🎨 **Efectos Visuales**
- Animaciones suaves (glow, pulse, slide)
- Transiciones interactivas
- Drop shadows dinámicos en imágenes
- Efectos hover mejorados

♿ **Accesibilidad**
- Soporte para `prefers-reduced-motion`
- Soporte para `prefers-color-scheme`
- Atributos `alt` en todas las imágenes
- Navegación accesible por teclado

⚡ **Performance**
- CSS variables para fácil mantenimiento
- Estilos separados por componente
- Fuentes optimizadas de Google Fonts

## 🎨 Colores Principales

| Variable | Color | Uso |
|----------|-------|-----|
| `--color-cyan` | `#00ffff` | Texto principal (index) |
| `--color-magenta` | `#ff00ff` | Efectos de sombra |
| `--color-red` | `#ff0000` | Texto principal (Gears of War) |
| `--color-dark-bg` | `#0a0a0a` | Fondo oscuro |

## 📱 Responsive Breakpoints

```css
Escritorio:  > 768px   (estilos por defecto)
Tablet:      ≤ 768px   (redimensionamiento de texto e espacios)
Móvil:       ≤ 480px   (optimización extrema)
```

## 🛠️ Desarrollo

### Requerimientos
- Navegador moderno (Chrome, Firefox, Safari, Edge)
- Editor de código (VS Code recomendado)

### Instalación Local
```bash
# Clonar repositorio
git clone https://github.com/tu-usuario/mi-pagina.git
cd mi-pagina

# Abrir en navegador (sin servidor necesario)
# Opción 1: Doble clic en index.html
# Opción 2: Usar Live Server en VS Code
```

### Estructura de CSS
```
styles/
├── main.css              # Variables globales + index
│   ├── :root variables
│   ├── Reset global
│   ├── Tipografía
│   ├── Navegación
│   ├── Links
│   ├── Animaciones
│   ├── @media 768px
│   ├── @media 480px
│   └── @media prefers-*
│
└── gears-of-war.css      # Estilos específicos página Gears of War
    ├── :root variables
    ├── Body y tipografía
    ├── Accordion
    ├── Links
    ├── Animaciones
    ├── @media 768px
    ├── @media 480px
    └── @media prefers-*
```

## 📈 Mejoras Realizadas

✅ Rutas de archivos sin espacios (`gears-of-war.html`)
✅ Estructura HTML válida (un solo `<body>`, `<style>` en `<head>`)
✅ CSS separado en archivos externos
✅ Responsive design con media queries
✅ Variables CSS para mantenibilidad
✅ Animaciones y transiciones suaves
✅ Accesibilidad mejorada
✅ Atributos `alt` en imágenes
✅ `.gitignore` incluido
✅ Documentación completa

## 🎯 Próximas Mejoras

- [ ] Agregar más juegos (Halo, Resident Evil, Call of Duty)
- [ ] Agregar sistema de comentarios
- [ ] Integrar con Social Media
- [ ] Implementar búsqueda
- [ ] Agregar filtros y categorías
- [ ] Optimizar imágenes con WebP
- [ ] Agregar Service Worker (PWA)
- [ ] Implementar lazy loading

## 🔍 SEO

Incluye meta tags esenciales:
```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gaming Setup</title>
```

**Mejoras futuras:**
- Meta descriptions
- Open Graph tags (para compartir)
- Schema.org microdata
- Sitemap XML
- Robots.txt

## 🖼️ Optimización de Imágenes

Recomendaciones:
```bash
# Usar TinyPNG o similar
# Convertir a WebP para mejor compresión
# Añadir srcset para responsive images
```

## 🤝 Contribuciones

¿Quieres contribuir? ¡Haz un fork y crea un Pull Request!

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📝 Licencia

Este proyecto está bajo la Licencia MIT. Ver archivo `LICENSE` para más detalles.

## 👨‍💻 Autor

Creado con ❤️ para gamers y desarrolladores.

---

**Última actualización:** Junio 2026
**Versión:** 2.0 (Optimizada con CSS separado y responsive)

