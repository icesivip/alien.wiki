# Reglas de dimensionamiento de lotes
EL dimensionamiento de lotes tiene como fin determinar cuándo y en que cantidades se debe realizar la elaboración o pedido de un producto determinado en un tiempo X (este tiempo esta divido en periodos). Además, se realiza teniendo en cuenta una demanda que puede variar en el tiempo. 

Para implementar estas reglas se debe tener en cuenta dos aspectos:

Primero, las reglas de dimensionamiento afectan: los niveles de inventario, los costos de instalación y pedido, los requisitos de capacidad, la disponibilidad, etc. 

Segundo, las reglas de dimensionamiento se ven afectadas por: los números de inventario en la lista de materiales, el costo de configuración o la orden de compra, el costo de llevar un artículo en inventario, el código de bajo nivel de un artículo.

## Técnicas de dimensionamiento de lotes
_**(FOQ) cantidad de orden fija:**_ Los modelos de cantidad fija, se basan principalmente en que las cantidades de los pedidos son fijas pero el tiempo que pasa entre los pedidos no es el mismo, esto se hace porque se basan en que el punto de re-orden depende totalmente del consumo y los consumos no son iguales. Algunas características son:

* Su funcionalidad principal está orientada a tratar de fijar un punto específico en que debe hacerse una nueva orden (R) y el tamaño que debe tener esa orden (Q).
* Su objetivo principal es minimizar los costos o maximizar contribuciones o ganancias y siempre tratar de que todos los parámetros como: costos para manejar los inventarios, costos de ordenar y costos de escasez, tengan un equilibrio.
* La relación entre R y Q muestra que cuando la situación del inventario baja
al “punto específico en que debe hacerse una nueva orden”, debemos
colocar una nueva orden.

**_(EOQ) Cantidad de orden económica:_** Es un método que, tomando en cuenta la demanda determinista de un producto (es decir, una demanda conocida y constante), el costo de mantener el inventario, y el costo de solicitar un pedido, produce como salida la cantidad óptima de unidades a pedir para minimizar costos por mantenimiento del producto. El principio del EOQ es simple, y se basa en encontrar el punto en el que los costos por pedir un producto y los costos por mantenerlo en inventario son iguales. El modelo EOQ parte de los siguientes supuestos básicos:

1. La demanda es conocida, constante e independiente. En general se trabaja con unidades de tiempo anuales pero el modelo puede aplicarse a otras unidades de tiempo.
2. El tiempo de espera, tiempo de carga o tiempo de re-abastecimiento, del proveedor, o de alistamiento es constante y conocido.
3. El inventario se re-abastece instantáneamente cuando llega a cero, con la llegada del lote pedido.
4. No existen descuentos por volumen de pedido.
5. Los costes totales son la suma de los costes de adquisición (independientes de la cantidad pedida en virtud del supuesto anterior, y, por tanto, irrelevantes para su cálculo), los costes de mantener el inventario (proporcionales al volumen/importe del inventario) y los costes de pedido (fijos por orden); su formulación es constante y conocida a lo largo del período considerado.

Como consecuencia de estos supuestos:
1. No habrá escasez de existencias.
2. La cantidad óptima que pedir será constante.

![Formula EOQ# ](https://www.gestiondeoperaciones.net/wp-content/uploads/2015/05/deduccion-formula-eoq.gif)

D= Annual demand for the item

Q= Orden quantity

S= Cost of orden preparation 

H= Inventory carrting cost per unit per year

_**(L4L) Lote por lote:**_ también llamado cantidad discreta de pedido.  Genera pedidos planificados en consultas igual a los requisitos netos en cada período, minimizando así los costos de mantenimiento del inventario. Se caracteriza por:

* no tener inventario adicional disponible 
* ser utilizado para alimentos o artículos perecederos para los cuales el mercado fluctúa ampliamente.
* Produce exactamente lo necesario sin tener que trasladar inventario a periodos futuros
* Deprecia los costos y las restricciones de capacidad de ordenar

Este es el modelo de control de inventario predilecto al aplicar programas MPS y MRP y es totalmente compatible que los sistemas de producción enfocados en el proceso.

