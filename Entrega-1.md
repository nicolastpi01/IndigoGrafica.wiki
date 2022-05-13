## Casos de uso a alto nivel
<img src="https://github.com/nicolastpi01/IndigoGrafica/blob/main/imagenes/Diagrama%20entrega%201.png" width="350" height="200"/>

## Casos de uso
### Realizar un pedido
#### Pre-comdición
N/A

#### Escenario
* Como usuario quiero realizar n pedidos.

#### Post-condición
* Se notifica al usuario que el pedido se realizó con exito.

### Consultar pedidos en estado "pendiente"
#### Pre-comdición
N/A

#### Escenario
* Como encargado quiero consultar pedidos que aún no fueron reservados.

#### Post-condición
* Se muestran en pantalla los pedidos pendientes (si los hay).

### Reservar un pedido
#### Pre-comdición
* Tiene que haber al menos un pedido cargado por un usuario.
* Se debe consultar pedidos realizados.

#### Escenario
* Como encargado quiero reservar un pedido para trabajarlo.

#### Post-condición
* Se muestra en pantalla el pedido actualizado.