# TiniDrop

[English](README.md) · **Español** · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md) · [日本語](README.ja.md)

Salas de datos y enlaces con seguimiento para rondas de financiación y operaciones.

TiniDrop es un producto alojado de pitch y salas de datos de Würzburg, Alemania. Un fundador envía un pitch deck, una propuesta o una carpeta de due diligence, y luego ve quién lo abrió, qué páginas leyó y si firmó. Las analíticas por página, las firmas, los NDA y los enlaces para inversores están en una sola cuenta. Cuando el pitch debe ser una página en lugar de un PDF, la misma cuenta aloja HTML y ZIP.

**[tinidrop.com](https://tinidrop.com)** · Würzburg, Alemania · Inglés, español, portugués, alemán, francés, árabe, japonés

<p align="center">
  <img src="assets/homepage.png" alt="Página de inicio de TiniDrop" width="820" />
</p>

## Salas de datos

Las salas de datos empiezan en Pro, con 3 salas. Pro Max añade salas ilimitadas y permisos por archivo, con carpetas, preguntas y respuestas por escrito, un registro de auditoría y tareas de la operación. La sala está pensada para la due diligence desde la ronda seed hasta la Series A, con un precio publicado, desde la misma cuenta que ya envió el pitch deck. Pro Max tiene una prueba gratuita de 14 días.

## Enlaces para inversores con seguimiento

Los PDF, pitch decks, propuestas y contratos se abren en el navegador. El destinatario no descarga ningún archivo ni crea una cuenta. El recuento de visitas está en Free. Los planes de pago añaden quién abrió el enlace, cuándo, y un email cuando vuelve. Pro añade el tiempo en cada página.

<p align="center">
  <img src="assets/scene-link.png" alt="Copiar un enlace para compartir" width="520" />
</p>

## Firmas y bloqueos

Solo puede exigir una firma antes de que se abra el archivo. Pro añade la firma multipartes y un NDA que el visitante acepta antes de que se abra el archivo. Contraseña, solo vista, marca de agua, captura de email y protección contra capturas de pantalla están en el mismo enlace.

<p align="center">
  <img src="assets/scene-pdf.png" alt="Leer un documento en el navegador" width="520" />
</p>

## Páginas de pitch

Una carpeta de archivos se sube como un conjunto. El HTML, y un ZIP con `index.html`, se convierte en un sitio en vivo en `*.tinidrop.app`. El dominio propio para sitios web empieza en Starter, y para documentos en Pro. Un build estático es una demo alojada: HTTPS, sin Git, sin CI.

<p align="center">
  <img src="assets/scene-upload.png" alt="Subir un archivo desde tu escritorio" width="520" />
</p>

Solo y los planes superiores también incluyen una API, webhooks y enlaces de solicitud de archivos, para que la otra parte pueda enviarte un archivo sin cuenta. Hay una [CLI](https://github.com/TiniDrop/cli) y [documentación de la API](https://tinidrop.com/api-docs).

## Precios

Precios mensuales del producto actual. La facturación anual está en el sitio. Sin tarjeta para Free. Los archivos se almacenan en la UE.

| Plan | Precio | Incluye |
| --- | --- | --- |
| **Free** | $0 | 5 MB por archivo, 1 archivo + 1 sitio web, enlaces de 30 días, QR, recuento de visitas, PDF/HTML en el navegador |
| **Starter** | $7 | Enlaces permanentes, sin marca TiniDrop, 25 MB, quién lo vio, alertas por email, dominio propio para sitios web |
| **Solo** | $15 | Contraseña, desactivar descarga, firma eSign obligatoria, URL personalizada, API, webhooks, solicitudes de archivos, 75 MB |
| **Pro** | $35 | Salas de datos (3), analíticas por página, NDA, marca de agua, eSign multipartes, dominio propio para documentos, 5 plazas de equipo |
| **Pro Max** | $99 | Salas de datos ilimitadas, permisos por archivo, registro de auditoría, preguntas y respuestas, protección contra capturas de pantalla, 10 plazas de equipo, prueba gratuita de 14 días |

[Comparación completa](https://tinidrop.com/pricing)

## Repositorios públicos

El producto en sí es privado. Estas son las partes públicas.

| Repositorio | |
| --- | --- |
| [TiniDrop](https://github.com/TiniDrop/TiniDrop) | Este perfil |
| [cli](https://github.com/TiniDrop/cli) | `tinidrop deploy ./dist` |
| [brand](https://github.com/TiniDrop/brand) | Logo y color |
| [templates](https://github.com/TiniDrop/templates) | HTML que puedes comprimir en ZIP y alojar |
| [examples](https://github.com/TiniDrop/examples) | Sitio Sweet Delights y un NDA de ejemplo |
| [security](https://github.com/TiniDrop/security) | Cómo informar de una vulnerabilidad |

## Contacto

[hello@tinidrop.com](mailto:hello@tinidrop.com) · [tinidrop.com](https://tinidrop.com) · [API](https://tinidrop.com/api-docs) · [LinkedIn](https://linkedin.com/company/tinidrop) · [X](https://x.com/tinidrophq) · [Instagram](https://www.instagram.com/tinidrop/) · [Facebook](https://www.facebook.com/p/TiniDrop-61590698865356/)
