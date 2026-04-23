# Argentum-Track-Bug
Extensión de Chrome que captura bugs con screenshot, video y contexto completo del navegador, los analiza con IA y crea tickets automáticamente en Odoo 18 Helpdesk.

# Argentum Track Bug 🐛

Extensión de Chrome para equipos QA y usuarios finales que simplifica 
el reporte de bugs capturando screenshots o grabaciones de video con 
contexto completo del navegador (errores de consola, peticiones de red, 
información del browser), analiza el defecto automáticamente usando 
Claude AI y crea el ticket directamente en Odoo 18 Helpdesk — 
sin copy-paste, sin pasos manuales.

## ✨ Funcionalidades
- 📸 Captura de screenshot con delay (0/3/6s) y anotaciones
- 🎥 Grabación de video (tab o pantalla completa)
- ⏱️ Share Last Minute — buffer silencioso de 60s en segundo plano
- 🤖 Análisis de bug con IA (título, descripción, pasos, severidad)
- 🌐 Captura automática de contexto (consola, red, URL, navegador)
- 🎫 Creación directa de ticket en Odoo 18 Helpdesk
- ⚙️ Configuración por instancia (listo para múltiples clientes)

## 🛠️ Construido con
- Chrome Extension Manifest V3
- React + Vite + Tailwind CSS
- Claude API (claude-sonnet-4)
- Odoo 18 REST API