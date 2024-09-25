- Buscar producto por nombre: Implementación de buscador para localizar productos por su nombre.
- Filtrar por precio Mayor/Menor: Filtra todos los productos y los organiza o de mayor-menor, o menor-mayor.
- Filtrar por mayor vendidos: Filtra los productos y los organiza por mas vendidos primero.
- Filtrar por categorías: Filtra todos los productos , desde el header por sus categorías como camisetas, joggers, etc.
- Generar factura pedido: Cuando se agrega al carrito y se paga, te da la opción de descargar una factura con la información del pedido.

La mayoría de filtros se realizan en el template buscar.html, con una diferencia en filtrar por categoría, y es que el header de la base.html se encarga de mandar a filtrar por categoría. En cuanto a generar factura pedido, esta se realiza en views.py, con generar_factura, para posteriormente visualizarlo en carrito.html y detalle_pedido.html. 
