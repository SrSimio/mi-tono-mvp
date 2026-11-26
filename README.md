# Mi Tono · MVP (prototipo académico)

> **Prototipo académico** del curso Plan de Negocios (UNSA), Equipo 3. **No es una tienda real:** no se vende ni se cobra nada, y los datos que se escriben se quedan en el navegador de quien la usa.

**Ver la tienda:** https://srsimio.github.io/mi-tono-mvp/

## Qué es

**Mi Tono** es una propuesta de línea de bases de maquillaje para Alexia en la que cada tono tiene un **código** (9 códigos: 3 profundidades × 3 subtonos, por ejemplo `M2-N`). La idea: encuentras tu tono una vez y lo vuelves a pedir siempre igual.

Este MVP sirve para medir tres cosas antes de fabricar: si las clientas encuentran su tono sin comprar a ciegas, cuánto pagarían por probarlo y por la base, y qué canal trae más pedidos.

## Qué incluye la página

- **Tienda por código:** fichas de los 9 tonos, carrito y pago simulado (Yape, Plin, tarjeta).
- **Kit de 9 muestras:** con prueba de precio (S/ 5 contra S/ 10) y cupón descontable.
- **Probador virtual tipo filtro:** el maquillaje se coloca solo sobre la cara en tres modos: modelo real, tu foto o cámara en vivo. Se puede agregar o quitar base, corrector, contorno, rubor, iluminador, sombras y labial, y comparar el antes y el después.
- **Simulador de pedidos:** cómo compraría la clienta por Instagram, WhatsApp o en una activación.
- **Panel de métricas:** conversión, precio del kit, interés en el pack y respuestas sobre cuánto pagarían.

## Cómo usar el probador

1. Abre la tienda y entra a **Probador**.
2. Elige **Modelo real**, **Tu foto** o **Cámara en vivo**.
3. Prueba distintos códigos de base: con el código correcto la base no se nota; con uno equivocado se ve el borde en la mandíbula.

La detección de la cara necesita internet la primera vez (unos segundos). La foto y el video se procesan **en el navegador**: no se suben ni se guardan. La cámara pide permiso al navegador; funciona mejor en Chrome o Edge.

## Documentos del MVP

| Documento | Para qué sirve |
| --- | --- |
| [Catálogo Mi Tono](documentos/Catalogo_Mi_Tono.pdf) | Catálogo de producto de 8 páginas |
| [Kit de impresión](documentos/Kit_Impresion_Codigo_Mi_Tono.pdf) | Abanico de tonos, etiquetas, caja, tarjeta «Tu código es…» y guía de aplicación |
| [Plan del MVP](documentos/Plan_MVP_Codigo_Mi_Tono.pdf) | Qué se prueba, cómo y con qué metas |
| [Diseño del servicio](documentos/Diseno_MVP_Servicio_Mi_Tono.pdf) | Recorrido de la clienta y estándares de servicio |
| [Guía para medir cuánto pagarían](documentos/Guia_Medir_Cuanto_Pagarian_Mi_Tono.pdf) | Preguntas de precio, cómo sacar las cuentas y cómo decidir |

## Avisos

- Las fotos de producto y de modelos fueron **generadas con IA** y son **imágenes referenciales**: no son clientas reales ni reseñas.
- La marca **Alexia** pertenece a su titular y aquí se usa solo como propuesta académica.
- Los logos de medios de pago y de redes sociales pertenecen a sus dueños y solo ilustran el flujo de compra.
- La detección de la cara usa [MediaPipe Face Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker) (Google, licencia Apache 2.0), que se carga desde jsDelivr.

## Estructura

```
index.html     la tienda completa (una sola página)
img/           las 29 imágenes del MVP
documentos/    los PDF del MVP
```
