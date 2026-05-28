# Proyecto-Final
Em este trabajo se explicará para que fue hecho este código 

¿Que resuelve? Este programa resuelve o crea lo que es un listado de compras, en especifico esta diseñado para agregar productos junto a sus parecios,
este pudiendo ser utilizado en lo que es una tienda de conveniencia. Este agregando un producto junto a su precio, al fianla dando a elguir que producto eliminarse asi lo deseas. 
A continuacion, estara marcado el como funciona el programa con un "#". 

lista_compras = []
print("--- REGISTRO DE PRODUCTOS Y PRECIOS ---")
w ="sí"
while w == "sí" or w == "si":
    producto = input("Introduce el nombre del producto: ")
    # Convertimos el precio a número decimal (float) para poder sumarlo después
    precio = float(input(f"Introduce el precio de '{producto}': $"))
    # 'append' agrega el par [producto, precio] como una sublista
    lista_compras.append([producto, precio])
    # Preguntamos al usuario si desea continuar y actualizamos 'w'
    w = input("¿Quieres agregar otro producto? (sí/no): ").lower()
# Línea divisoria para separar secciones
print("-" * 50)
print("--- REVISANDO Y ELIMINANDO UN PRODUCTO ---")
# Mostramos lo que hay en la lista para que el usuario sepa qué puede elegir 
print("Productos actuales en tu lista:")
for elemento in lista_compras:
    print(f"- {elemento[0]}")
print("-" * 50)
# Ahora tú escribes el producto que quieras 
producto_a_eliminar = input("¿Qué producto deseas eliminar de la lista?: ")
# Usamos 'for' para revisar cada elemento dentro de la lista de compras
for elemento in lista_compras:
    # elemento[0] contiene el nombre del producto.
    # Usamos .lower() en ambos lados para que coincidan 'Manzana' y 'manzana'
    if elemento[0].lower() == producto_a_eliminar.lower():
        # 'remove' borra el elemento completo (nombre y precio)
        lista_compras.remove(elemento)
        print(f"¡Se eliminó '{elemento[0]}' de la lista con éxito!")
        break  # Salimos del bucle tras eliminarlo para evitar errores
else:
    # Este 'else' se ejecuta solo si el bucle 'for' terminó y no encontró el producto
    print(f"No se encontró '{producto_a_eliminar}' en tu lista. Verifica si lo escribiste bien.")
print("-" * 50)
print("--- DETALLE DE LA COMPRA Y SUMA TOTAL ---")
# Creamos una variable acumuladora para calcular la suma de los precios
suma_total = 0
print("Tu carrito de compras final:")
# Usamos 'for' para recorrer los productos que quedaron y sumar sus precios
for elemento in lista_compras:
    nombre_producto = elemento[0]
    precio_producto = elemento[1]
    print(f"• {nombre_producto}: ${precio_producto}")
    # Sumamos el precio del producto actual a nuestra variable acumuladora
    suma_total = suma_total + precio_producto
print("-" * 50)
# Mostramos el resultado final de la suma de todos los precios
print(f"El total a pagar por toda la compra es: ${suma_total}")
print("-" * 50)
