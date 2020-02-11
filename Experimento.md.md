# Nivel actual de Emparejamiento 

## Propósito

Conocer los tiempos de respuesta del motor de emparejamiento así como conocer sus límites en términos de carga y procesos simultáneos.


## Resultados esperados

Obtener una respuesta promedio de 300 milisegundos al intentar realizar un emparejamiento después de haber persistido un evento ya se compra o venta. Así como  poder soportar de 1000 a 5000 solicitudes/segundo durante 10 minutos. Identificar el punto crítico en peticiones y en tiempo donde el sistemas deja de responder efectivamente.

## Recursos requeridos

Se requiere de una base de datos donde se están persistiendo los eventos. Un servicio que permita enviar los eventos eventos y el motor de emparejamiento que procese la información, compare los registros y responda si encuentra una coincidencia entre la condiciones y las características de 2 eventos. Un servidor donde esté alojado los servicios y motor mencionados anteriormente.

## Elementos de arquitectura involucrados

Gestor Ofertas
Gestor de Emparejamiento

## Esfuerzo estimado:

Tiempo hombre: 32 horas
