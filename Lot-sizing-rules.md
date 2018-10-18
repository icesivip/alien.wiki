# Lot sizing rules
The lot sizing rules (or lot sizing techniques) are a group of methods that were made for decide when to order (in periods) a product or raw materials and how much of them are needed each period. These methods are also made taking into account that the demand can change over time.

To implements these rules it is necesary to keep in mind this two aspects:

First, the lot sizing rules affect: quantity of stock, setup and ordery costs, capacity requirement and availability.

Second, the lot sizing rules are affected by: number or levels in BOM (Bill Of Material), cost of setup or purchase order, cost of carrying an item in inventory, low level code of an item.

## Lot sizing techniques
_**Lot-for-Lot (L4L):**_ Also called discrete order quantity. It generates planned orders in quantities equal to the net requirements in each period, this way it is minimize (by making it 0) the cost of carrying an item in inventory. It is characterize for:

* No having extra-inventory.
* It is commonly used for food or items with a short expiry date.
* Depreciate the costs and restrictions of order capacity.

This technique is the predetermined one for MPS and MRP programs and it is totally compatible with production systems focus on processes. 

_**Periods Of Supply (POS):**_ Lot size will be equal to the net requirements for a certain number of periods in the future.

_**Fixed Order Quantity (FOQ):**_ These type of models are based on the idea that the quantity of the order are fixed, but the time between them is not. This, because is based on the premise that the point of re-order depends totally of consume and consume it is not equal. Come characteristics are:

* His main functionality is oriented in trying to fixed an specific point to make an order (R) and the size of this order (Q).
* His main objective is minimize the costs or maximize profits and keep a balance between: cost of order, cost of scacity and cost of manage the stock.
* The relation between R and Q shows when the situation of the stock is lower that the point when is necesary to make another order.

_**Economic Order Quantity (EOQ):**_ This method takes into acount the deterministic demand of a product (a demand that is known and constant), the cost of manage the stock and the cost or order. It produce the optimize quantity to order in terms of cost of manage the stock.
This method is based on finding the point that makes the cost of order and the cost of manage the stock, equal. It assume the next assumptions:

1. The demand is known, constant and independent.
2. The time of waiting, load and resupply of the supplier is constant and known.
3. The stock is resupplied instantly as soon as it gets to 0, on the next period.
4. There is not discount for volume of order.
5. The total cost is the sum of the following costs: acquisition, manage the stock, order. Besides this, its formulation is constant and known along the considered period.

Consequencies of the assumptions:

1. It won't be shotage of existences.
2. The optimize quantity to order will be constant.

![Formula EOQ# ](https://www.gestiondeoperaciones.net/wp-content/uploads/2015/05/deduccion-formula-eoq.gif)

D= Annual demand for the item

Q= Orden quantity

S= Cost of orden preparation 

H= Inventory carrting cost per unit per year

_**Period Order Quantity (POQ):**_ It considers similar assumptions to the EOQ, but it suggest that the resupplied and consumption is made simultaneosly along a period of time after wich there is only comsumption at a fixed rate.
This technique uses EOQ to calculate a fixed number of period requirements to include in each order.

_**Least Unit Cost (LUC):**_ This is a dinamic technique that adds ordering cost and inventory carrying cost for each trial lot size, then divides it by the number of units in the lot size and finally picks the lot size with the lowest unit cost.

_**Least Total Cost (LTC):**_ This is a dinamic technique that compares the carrying cost and the ordering costs for various lote size and select the lot where these costs are most nearly equal (this is, until the difference between them starts to be bigger than the one before). This is a iterative process.