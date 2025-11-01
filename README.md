# Freelance Awake Map – Dan Córdoba

**Mapa mundial interactivo de husos horarios para freelancers**  
[Ver demo en vivo](https://dnc91dev.github.io/freelance-awake-map)

---

## Descripción

Herramienta web que permite a freelancers **saber en tiempo real qué países están despiertos y disponibles para trabajar** según la hora local.

- **+200 países** con coordenadas y UTC  
- **Click en cualquier país** → se ilumina el mundo  
- **Verde = disponible (8:00 – 22:00 local)**  
- **Rojo = dormido**  
- **Modo simple (Argentina por defecto)** + **Modo Avanzado (cualquier país base)**

---

## Tecnologías

- **HTML5**  
- **CSS3** (diseño responsive)  
- **JavaScript (ES6)**  
- **Leaflet.js** – Mapa interactivo  
- **GitHub Pages** – Hosting gratuito

---

## Funcionalidades

| Acción | Resultado |
|-------|----------|
| Cambiar hora base | Se actualiza en tiempo real |
| Hacer clic en un país | Se colorea todo el mapa |
| Activar "Modo Avanzado" | Selector de país base (200+ opciones) |
| Verde | 8:00 – 22:00 → ideal para reuniones |
| Rojo | Fuera de horario → dormido |

---

## Instalación (GitHub Pages)

1. **Clonar el repositorio**  
   ```bash
   git clone https://github.com/dnc91dev/freelance-awake-map.git


## Fuentes / Data Sources

| Elemento | Fuente | Detalle |
|---------|--------|--------|
| **Mapa base** | [OpenStreetMap](https://www.openstreetmap.org) | Tiles gratuitos vía Leaflet (`https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png`) |
| **Coordenadas de países (lat/lng)** | [World Atlas](https://www.worldatlas.com) + [GeoNames](https://www.geonames.org) | Datos aproximados de capitales o centroides nacionales |
| **Husos horarios (UTC offset)** | [IANA Time Zone Database](https://www.iana.org/time-zones) + [Wikipedia: List of time zones by country](https://en.wikipedia.org/wiki/List_of_time_zones_by_country) | Valores estándar (sin DST automático por simplicidad) |
| **Horario laboral** | Definido manualmente | **8:00 – 22:00** hora local – rango flexible para freelancers remotos |
| **Leaflet.js** | [CDN Unpkg](https://unpkg.com/leaflet@1.9.4) | Biblioteca open-source para mapas interactivos |
