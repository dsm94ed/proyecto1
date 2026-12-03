# Yura Snacks — Pedidos en Lima

Mini aplicación web pensada para celular que permite a las clientas armar su pedido de barras energéticas de kiwicha y cacao, calcular el delivery según su distrito en Lima y enviar el resumen listo a WhatsApp (`wa.me/51987654321`).

## Funciones principales
- **Catálogo de productos:** Barra unidad (`S/ 6.00`), Pack x4 (`S/ 22.00`) y Pack x12 (`S/ 62.00`).
- **Carrito y envío por distrito:** Miraflores (`S/ 5`), San Borja (`S/ 5`), Jesús María (`S/ 6`), Surco (`S/ 7`) y Lima Cercado (`S/ 8`).
- **Validaciones:** Celular de 9 dígitos empezando en `9` y fecha de entrega desde hoy.
- **Guardado local (`localStorage`):** Precarga 3 pedidos de ejemplo y guarda los nuevos pedidos en el navegador sin enviar datos a un servidor externo.
- **Panel de la emprendedora:** Acceso con clave de demostración (`yura2026`), resumen de total vendido, tabla de pedidos y exportación a CSV.

## Cómo probarlo en local
1. Descarga o clona este repositorio.
2. Abre `index.html` directamente en tu navegador (o usa la vista móvil para probarlo como en celular).
3. Elige productos, completa los datos de entrega y prueba el envío por WhatsApp o entra al **Panel Dueña** con la clave `yura2026`.

> **Nota de demostración:** La clave `yura2026` es solo para pruebas locales en el navegador y no constituye un sistema de seguridad real.
