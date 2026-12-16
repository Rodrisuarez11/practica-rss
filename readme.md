# 📡 Sindicación de Contenidos Web con RSS y Agregadores (Inoreader)

Práctica guiada del módulo **Lenguajes de Marcas y Sistemas de Gestión de Información** (**1.º DAW**), correspondiente al **RA2 (CE2.i y CE2.j)**.

## 🌐 Enlaces del proyecto publicado (GitHub Pages)

* **Página web suscribible (`index.html`):** <https://rodrisuarez11.github.io/practica-rss/>
* **Canal de sindicación (`feed.xml`):** <https://rodrisuarez11.github.io/practica-rss/feed.xml>

## 📂 Estructura del repositorio

```text
practica-rss/
├── index.html   # Web principal con autodetección RSS y lectura dinámica del feed
├── feed.xml     # Archivo de sindicación en formato RSS 2.0 (UTF-8)
└── README.md    # Documentación del proyecto
```

## 🛠️ Tecnologías y características implementadas

* **RSS 2.0 (`feed.xml`):** Estructura XML válida con metadatos del canal (`<title>`, `<link>`, `<description>`) y entradas (`<item>`) con fechas en formato estándar **RFC 822**.
* **Autodetección en HTML5 (`index.html`):** Inclusión de la etiqueta `<link rel="alternate" type="application/rss+xml" ... />` en el `<head>` para que navegadores y agregadores detecten el canal automáticamente.
* **Acceso directo e icono estándar:** Enlace visible en el cuerpo de la página con el icono vectorial (SVG) oficial de RSS.
* **Carga dinámica con JavaScript (ampliación):** Uso de `fetch('feed.xml')` y `DOMParser` para leer el archivo XML y renderizar las noticias automáticamente en la portada web.
* **Verificación en agregador:** Canal validado y suscrito mediante **Inoreader**.

## 👤 Autor

* **Rodrigo Suárez Jiménez** — 1.º Desarrollo de Aplicaciones Web (DAW)