# Wireframes - Diseño de Interfaces

En esta sección se detallan los wireframes diseñados para la aplicación móvil (APP) y la interfaz de escritorio (DESKTOP).

---

# Pantallas del Móvil

## Wireframe General
<img src="https://github.com/Marcls2004/Projecte1_Repo_Server/blob/main/img_wiki/wireframe_movil.png" width="300" alt="Wireframe Móvil">

## Principal
<img src="https://github.com/Marcls2004/Projecte1_Repo_Server/blob/main/img_wiki/inicio_app.png" width="300" alt="Inicio App">

Como se puede ver en la imagen, en la cabecera de la aplicación se muestra el logotipo, el nombre de usuario y un acceso directo a las entradas adquiridas con anterioridad. Abajo irían los acontecimientos próximos que se harán, que si le das a uno te saldrá la información de sus entradas, y abajo del todo de la pantalla hay un botón flotante que te permite acceder a la cesta.

## Cesta
<img src="https://github.com/Marcls2004/Projecte1_Repo_Server/blob/main/img_wiki/cesta.png" width="300" alt="Cesta App">

La cabecera es parecida ala de la pantalla principal pero sin acceder a las entradas. Te saldrá un listado de todas las entradas que tienes en la cesta y, abajo del todo, hay un botón para poder hacer el trámite de compra y una cifra del total si compras todo.

## Información de la Entrada
<img src="https://github.com/Marcls2004/Projecte1_Repo_Server/blob/main/img_wiki/info_entradas.png" width="300" alt="Información Entrada">

Esto sería una ventana con toda la información de las entradas (tipo de entrada, nombre, precio) y abajo te permite añadirlo al carrito.

## Mis Entradas
<img src="https://github.com/Marcls2004/Projecte1_Repo_Server/blob/main/img_wiki/mis_entradas.png" width="300" alt="Mis Entradas">

Pantalla destinada a la consulta de compras realizadas. En la cabecera se incluye el botón de retroceso, el logotipo y el usuario. Muestra un listado con las entradas adquiridas, detallando para cada una de ellas el nombre del espectáculo, la fecha, el localizador único y el código QR correspondiente para escanear en la puerta.

---

# Desktop (Oficina / Taquilla)

## Vista General de Escritorio
<img src="https://github.com/Marcls2004/Projecte1_Repo_Server/blob/main/img_wiki/wireframe_desktop.png" width="400" alt="Wireframe Desktop">

## Listado de Ventas
<img src="https://github.com/Marcls2004/Projecte1_Repo_Server/blob/main/img_wiki/lista_vendes.png" width="400" alt="Listado de Ventas">

Panel de gestión para el personal de taquilla que incluye el logotipo, rol de oficina/taquilla, usuario y un menú superior de navegación (Llistat de vendes, Mapa Sala, Control Portes, Catàleg). Dispone de una barra de filtros avanzados (Espectacle, Data, Estat y Cercar) y una tabla detallada con las ventas registradas (ID Venda, Data/Hora, Espectacle, Import, Estat y Accions con enlace a [Detall]), además de la paginación inferior.

## Detalle de Venta
<img src="https://github.com/Marcls2004/Projecte1_Repo_Server/blob/main/img_wiki/detalls_vendes.png" width="400" alt="Detalle de Venta">

Vista detallada de una transacción específica que incluye botón para volver al listado, logotipo y título con la referencia de la venta. Se divide en la sección de Información General (fecha y hora, usuario comprador y su email, método de tarjeta de crédito con terminación, estado actual) y la sección de Entradas Asociadas en formato tabla (referencia, asiento, tipo, precio y estado). Finalmente, muestra el desglose del subtotal y costes de gestión junto con los botones de acción para reenviar entradas por email o gestionar reembolsos.