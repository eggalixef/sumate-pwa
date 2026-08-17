# Súmate PWA v1

Versión instalable desde Safari en iPhone, sin Mac ni Xcode.

## Publicar rápido en Vercel

1. Entra a vercel.com desde Safari o computadora y crea una cuenta.
2. Crea un proyecto nuevo y sube el contenido de esta carpeta a un repositorio GitHub, o usa cualquier hosting estático compatible.
3. No requiere build: `index.html` está en la raíz.
4. Abre la URL HTTPS publicada desde Safari en el iPhone.
5. Safari > Compartir > **Agregar a pantalla de inicio**.
6. Abre Súmate desde el icono creado. Se ejecutará en modo standalone.

## Qué incluye

- Home / mercados / búsqueda.
- Mercado de producto y demanda.
- “Lo quiero”.
- Precio objetivo con persistencia local.
- Checkout y compra protegida simulada.
- Ronda PS6.
- Actividad y perfil.
- Modo vendedor, curva de demanda, creación de oferta e inventario.
- `localStorage` para conservar el estado.
- `manifest.webmanifest` e iconos de instalación.
- Service worker y caché offline básico.
- Safe areas de iPhone.

## Importante

Es un prototipo funcional de front-end. Pagos, usuarios reales, base de datos, push notifications, logística y marketplace real todavía son simulados.
