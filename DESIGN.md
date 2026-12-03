# Diseño · Catálogo STAND UP

## Idea
El catálogo es un buzo escolar STAND UP: campo rojo de marca con dos franjas hueso a la izquierda que se llenan según el paso del pedido. La información de cada prenda cuelga como etiqueta de ropa; las tallas son etiquetas tejidas cosidas.

## Color
- Rojo de marca `#B3261E` (fondo dominante), rojo profundo `#8E1D16` (cabecera), rojo oscuro `#5C110C` (bandas, filas de colegios, panel de pago).
- Hueso `#EDE6D8` / `#F7F2E8` (etiquetas, botón principal, franjas), blanco `#FFFFFF` (paneles de foto, ticket).
- Carbón `#1C1C1C` (texto sobre hueso, talla elegida). Verde WhatsApp `#1E8E4F` solo para botones de WhatsApp.
- Texto secundario sobre rojo `#F5E4DC` (5.3:1).

## Tipografía
- Oswald 600–700 en mayúsculas: títulos, nombres de prenda, tallas, precios.
- Archivo 400–700: texto, botones, datos.
- Yellowtail: solo el logo "Stand UP", blanco sobre placa roja; nunca se recolorea.

## Componentes
- Etiqueta colgante (`.tag`): hueso, ojal rojo, hilo; marca, nombre, colegio y talla, precio o "Precio por confirmar". Entra con un balanceo.
- Talla tejida (`.woven`): hueso con doble borde y costuras punteadas; elegida = carbón.
- Muestras de color (`.swatch`): círculo de tela + nombre; cambian la foto en la misma imagen con barrido.
- Ticket del pedido: blanco con bordes dentados.

## Movimiento
- Momento propio: las franjas del riel se llenan hasta el paso actual (0.9 s, ease-out).
- Foto de la prenda: entrada (1.1 s) y flotación suave; cambio de color con barrido. Todo se apaga con `prefers-reduced-motion`.
