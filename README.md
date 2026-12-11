# Despiece de vidrio

Calculadora web estática para repartir piezas rectangulares en planchas y retales. Descarga y abre `index.html` en un navegador: ese archivo contiene la web completa. No necesita servidor de aplicación, cuentas ni conexión para calcular. Las medidas no se guardan al cerrar la página.

1. Introduce el ancho y alto útiles (mm), y las cantidades de planchas o retales del mismo vidrio.
2. Añade las piezas. Desactiva el giro de 90° si tienen un sentido fijo.
3. Calcula el despiece. Revisa el plano y abre «Orden de corte». Puedes tocar un corte para verlo en azul. Las distancias de cada corte se miden desde el borde del bloque indicado.

El ejemplo inicial es ficticio. Se prueban 72 combinaciones de orden y selección, siempre con cortes de borde a borde de cada bloque. Se prioriza colocar las piezas y después reducir el sobrante. No se garantiza el óptimo. Antes de cortar un pedido real, confirma el margen de bordes, el ancho mínimo de tira que puede separarse y si el corte consume material. El cálculo no valida esas tolerancias. Divide pedidos de más de 200 piezas.

El código fuente editable viene en `fuentes-web.txt`: es un paquete de texto con instrucciones para restaurar el proyecto.
