# DEBUG LOG - GREEN GYM

## 1. Configuración inicial
Se creó la estructura base del proyecto con HTML5 semántico, incluyendo <header>, <main>, <section> y <article>.

---

## 2. Problemas detectados

- Bajo rendimiento (Performance ~30%) en Lighthouse
- Contraste insuficiente en tarjetas
- Uso de imágenes externas pesadas
- Navegación sin optimización inicial

---

## 3. Soluciones aplicadas

- Se optimizaron imágenes usando parámetros (?w=400&q=60)
- Se implementó lazy loading en imágenes
- Se eliminó "background: fixed" para mejorar rendimiento
- Se mejoró contraste usando fondos más oscuros
- Se aplicó tipografía fluida con clamp()
- Se añadió diseño responsivo con media queries
- Se implementó container queries en componentes