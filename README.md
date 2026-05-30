# Desafío 3: Media Queries 📱💻

Este proyecto corresponde al tercer desafío del **Módulo 2** del bootcamp de **Desarrollo Front-End**. El objetivo central de este ejercicio es aplicar técnicas de diseño web responsivo (Responsive Web Design) mediante el uso de **Media Queries**, asegurando que la interfaz se adapte perfectamente a diferentes tamaños de pantalla utilizando un enfoque **Mobile-First**.

## 🔗 Revisa aquí
https://ciga25.github.io/m2d3_mediaqueries/


## 🎯 Objetivos del Desafío
* **Diseño Responsivo:** Implementar Media Queries para adaptar el diseño de la página a dispositivos móviles, tablets y pantallas de escritorio.
* **Enfoque Mobile-First:** Construir la base del CSS para pantallas pequeñas y escalar el diseño hacia pantallas más grandes utilizando `min-width`.
* **CSS Grid y Flexbox Avanzado:** Reorganizar las áreas del layout (grid-template-areas) dinámicamente según el breakpoint.
* **Manejo de Visibilidad:** Ocultar y mostrar elementos de la interfaz dependiendo del dispositivo (ej. menú hamburguesa vs. barra lateral de categorías).

## 🛠️ Tecnologías Utilizadas
* **HTML5:** Marcado semántico y estructurado.
* **CSS3:** Flexbox, CSS Grid y Media Queries (`@media`).
* **Google Fonts:** Tipografía *SUSE* para una lectura moderna y tecnológica.
* **FontAwesome:** Iconografía para redes sociales y botones de menú.

## 🌟 Características de la Adaptabilidad (Breakpoints)

El proyecto "Kinetic Core" maneja la responsividad a través de 3 estados principales configurados en la hoja de estilos:

### 1. Vista Móvil (Base - Menor a 768px)
* Diseño en una sola columna (`1fr`).
* Las tarjetas de productos ocupan el ancho total de la pantalla.
* Barra de navegación superior simplificada con un ícono de menú hamburguesa.
* Categorías ocultas por defecto para ahorrar espacio.

### 2. Vista Tablet (`min-width: 768px`)
* La grilla de productos (`.contenido`) transiciona a **2 columnas** (`1fr 1fr`).
* Reestructuración del layout general para aprovechar mejor el ancho de la pantalla, manteniendo el header superior.

### 3. Vista Desktop (`min-width: 992px`)
* Transformación total del layout mediante `grid-template-areas`.
* La barra de navegación pasa a ser un panel lateral (Sidebar) que ocupa la columna izquierda de la pantalla.
* Se oculta el ícono de hamburguesa y se despliega la lista completa de "Categorías".
* La grilla de productos se expande a **4 columnas** (`repeat(4, 1fr)`).
* Los botones de compra y precios de las tarjetas de producto se alinean horizontalmente para optimizar el espacio.

## 📂 Estructura del Proyecto

```
.
├── index.html          # Estructura principal del e-commerce.
├── assets/
│   ├── css/
│   │   └── styles.css  # Reglas de estilo (Mobile-First + Media Queries).
│   └── img/            # Imágenes de productos de movilidad eléctrica y accesorios.
```

---
*Este proyecto es parte del proceso de certificación en el bootcamp de Desarrollo Front-End - 2026.*
