# CHIP Basic CRM

Landing page comercial de **CHIP Basic CRM**, una plataforma todo-en-uno para gestionar clientes, vender productos digitales y captar leads desde redes sociales.

---

## Características

- **Gestión de Clientes** — Perfil 360°, pipeline Kanban, lead scoring con IA y segmentación avanzada
- **Ecommerce Digital** — Venta de cursos, ebooks, membresías y templates con Stripe y PayPal integrados
- **Social Media Hub** — Captación automática de leads desde Instagram, TikTok, LinkedIn y YouTube
- **IA Integrada** — Lead scoring predictivo, emails personalizados y chatbot de ventas 24/7
- **Email Marketing** — Secuencias automatizadas, newsletters y tests A/B
- **Mensajería Unificada** — WhatsApp Business, Instagram DM, Messenger y Telegram en una sola bandeja
- **Automatizaciones** — Workflows visuales sin código entre todas las herramientas
- **Analytics en Tiempo Real** — Métricas de ventas, ROI de campañas y forecast de ingresos
- **Funnel Builder** — Páginas de captura, upsells y thank you pages sin código

---

## Stack

| Tecnología | Uso |
|------------|-----|
| HTML5 / CSS3 | Landing page (sin frameworks) |
| Inter (Google Fonts) | Tipografía |
| `serve` (npm) | Servidor estático para producción |

---

## Instalación local

```bash
# Clonar el repositorio
git clone https://github.com/ChipGmail/mi-CRM-Vibecoder.git
cd mi-CRM-Vibecoder

# Instalar dependencias
npm install

# Iniciar servidor local
npm start
```

Abre `http://localhost:3000` en tu navegador.

---

## Despliegue en Railway

1. Conecta este repositorio en [railway.app](https://railway.app)
2. Railway detecta el `package.json` automáticamente
3. El comando de inicio es `serve . -l $PORT`
4. En **Settings → Networking → Generate Domain** para obtener tu URL pública

No se requiere configuración adicional.

---

## Estructura del proyecto

```
mi-CRM-Vibecoder/
├── index.html       # Landing page completa
├── package.json     # Configuración del servidor para Railway
├── .gitignore
└── README.md
```

---

## Planes de precios incluidos en la landing

| Plan | Precio | Destacado |
|------|--------|-----------|
| Starter | Gratis | 500 contactos, 3 productos, 1 red social |
| Pro | €79/mes | Ilimitado, IA completa, WhatsApp Business |
| Enterprise | €249/mes | Multi-cuenta, API, white-label, soporte 24/7 |

---

## Licencia

MIT © 2026 CHIP Basic CRM
