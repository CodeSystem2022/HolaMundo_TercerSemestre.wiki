# JavaScript Semana:10

## Imagen de la relación de agregación: 

![ImagenSistemaDeVentas](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/12937e05-dc35-4465-9a78-5b865820891f)

## Clases: Producto y Orden 

Este código es una implementación de dos clases: Producto y Orden, que se utilizan para modelar un sistema de pedidos de productos.

- La clase Producto tiene un constructor que recibe un nombre y un precio, y crea un producto con un identificador único (_idProducto). Los métodos get y set se utilizan para acceder y modificar los atributos privados _nombre y _precio. El método toString devuelve una representación en cadena del objeto Producto.

- La clase Orden tiene atributos estáticos (contadorOrdenes y MAX_PRODUCTOS) y un constructor que inicializa el identificador de la orden (_idOrden), una lista de productos (_productos) y un contador para realizar un seguimiento de la cantidad de productos agregados (_contadorProductosAgregados).

## Métodos: 

- El método agregarProducto agrega un producto a la lista _productos si no se ha alcanzado el límite de productos (MAX_PRODUCTOS). Si se supera el límite, muestra un mensaje de error.

- El método calcularTotal recorre la lista de productos y suma los precios para calcular el total de la venta.

- El método mostrarOrden muestra la información de la orden, incluyendo el identificador de la orden, el total de la venta y la lista de productos.

## Instancias de productos y órdenes / métodos:

En el código de ejemplo al final, se crean instancias de los productos (producto1, producto2, producto3) y de las órdenes (orden1, orden2). Luego, se agregan los productos a la orden orden1 utilizando el método agregarProducto. Finalmente, se muestra la orden utilizando el método mostrarOrden.

A modo de cierre, este código modela un sistema básico de pedidos de productos, donde se pueden crear productos, agregarlos a una orden y mostrar la información de la orden.


## [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/semana10/Javascript/decima%20semana/SistemaVentas.js)