# EduÚtil — versión XHTML (Módulo II)

## Estructura de carpetas

- `index.xhtml`: página de inicio.
- `productos.xhtml`: catálogo, filtros y tabla de categorías.
- `ofertas.xhtml`: productos destacados en oferta.
- `nosotros.xhtml`: información de la propuesta empresarial.
- `contacto.xhtml`: formulario que prepara una consulta para WhatsApp.
- `carrito.xhtml`: carrito de demostración con total estimado.
- `detalle.xhtml`: ficha de producto según el identificador de la URL.
- `css/estilos.css`: presentación visual externa.
- `js/eduutil.js`: catálogo y funciones de carrito/contacto.
- `imagenes/logo-eduutil.png`: logotipo extraído del HTML original.

## Criterios XHTML aplicados

Los documentos declaran XHTML 1.0 Strict, incluyen el espacio de nombres XHTML, usan etiquetas y atributos en minúsculas, valores entre comillas, elementos vacíos autocerrados (`<meta />`, `<link />`, `<img />`, `<input />`) y anidamiento correcto. La presentación y el comportamiento se separan en CSS y JavaScript externos.

## Fragmentos representativos

**Estructura de la página:** cada documento contiene declaración XML, DOCTYPE XHTML 1.0 Strict, elemento raíz `html`, cabecera `head` y contenido `body`.

**Navegación:** el encabezado común enlaza las siete páginas mediante archivos `.xhtml` relativos.

**Tabla:** `productos.xhtml` presenta las seis categorías del informe empresarial y ejemplos de artículos en una tabla con `caption`, `thead`, `tbody`, `th` y `td`.

**Formulario:** `contacto.xhtml` recoge nombre, correo y consulta. JavaScript prepara el texto y lo envía al enlace de WhatsApp.

**WhatsApp:** la integración está en `js/eduutil.js`, función `sendWhatsApp()`. El número comercial configurado es **+507 6791-1074** (Panamá). La variable `WHATSAPP_NUMBER` usa el formato internacional sin el signo `+` ni espacios (`50767911074`). Todas las páginas incluyen un botón flotante que abre WhatsApp con un mensaje inicial; el formulario de contacto y el envío de consulta del carrito utilizan el mismo número. Confirma que este número está autorizado para publicarse como contacto comercial antes de subir el sitio.

**Carrito:** usa `localStorage` del navegador para conservar temporalmente la selección. Es una simulación académica; no realiza pagos ni envía pedidos a una base de datos.

## Validación pendiente de ejecución en W3C

Abrir cada archivo `.xhtml` en https://validator.w3.org/ y validar por carga de archivo. La estructura XML se puede comprobar también con un analizador XML. La validación local no sustituye el informe oficial del validador W3C.

## Publicación

La carpeta está preparada para publicarse en un hosting estático (por ejemplo, GitHub Pages). Todavía no incluye un enlace público ni un repositorio remoto: ambos requieren publicar esta carpeta en una cuenta/servicio elegido.
