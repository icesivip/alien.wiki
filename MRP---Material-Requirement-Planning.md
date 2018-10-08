# **MRP**

MRP is a simple system of calculating arithmetically the requirements of the input materials at different points of time based on actual production plan. MRP can also be defined as a planning and scheduling system to meet time-phased materials requirements for production operations.

MRP is applicable in situations of multiple items with complex bills of materials. MRP is not useful for job shops or for continuous processes that are tightly linked.

## **Objectives**

* ### _Determine the quantity and timing of material requirements_: 
You can use MRP to determine what to order (it checks the BOM), how much to order (it uses the lot size rule for the specific item), when to place the order (it looks at when the material is needed and backward-schedules to account for lead time), and when to schedule delivery (it schedules the material to arrive just as it is needed).

* ### _Reduction in Inventory Cost_: 
By providing the right quantity of material at right time to meet master production schedule, MRP tries to avoid the cost of excessive inventory.

* ### _Inventory Management_:
Ensure that materials are available at a moments notice. This eliminates the need for manual-entered data and is able to carry out material orders with ease. It also is able to alert the facility when products are ready to be delivered.


## **The Dependent and Independent Demand**

MRP is especially suited to manufacturing settings where the demand of many of the components and subassemblies depend on the demands of items that face external demands.  

![](https://www.asprova.jp/mrp/glossary/en/fig/mrp_109.jpg)

Demand for end items are independent. In contrast, demand for components used to manufacture end items depend on the demands for the end items. The distinctions between independent and dependent demands are important in classifying inventory items and in developing systems to manage items within each demand classification. MRP systems were developed to cope better with dependent demand items.

## **MRP System**
![](https://nptel.ac.in/courses/112107142/part3/mrp/image/fig1.jpg)

### MRP Inputs:

### _Master Production Schedule (MPS)_

The master production schedule expresses how much of each item is wanted and when it is wanted.

MPS is designed to meet the market demand (both the firm orders and forecasted demand) in future in the taken planning horizon. MPS mainly depicts the detailed delivery schedule of the end products. However, orders for replacement components can also be included in it to make it more comprehensive. 

MRP takes the master schedule for end items and translates it into individual time-phased component requirements.

### _Inventory Status Record_

The inventory status records contain the status of all items in inventory, including on hand inventory and scheduled receipts. These records must be kept up to date, with each receipt, disbursement, or withdrawal documented to maintain record integrity.

MRP will determine from the master production schedule and the product structure records the gross component requirements; the gross component requirements will be reduced by the available inventory as indicated in the inventory status records.


### _Bill Of Material (BOM)_
The product structure records, also known as bill of material records (BOM), contain information on every item or assembly required to produce end items. 
Information on each item, such as part number, description, quantity per assembly, next higher assembly, lead times, and quantity per end item, must be available.

### MRP Outputs:

MRP logic processes the available information and gives information about the following:

_Planned Orders Receipts_: This is the order quantity of an item that is planned to be ordered so that it is received at the beginning of the period under consideration to meet the net requirements of that period. This order has not yet been placed and will be placed in future.

_Planned Order Release_: This is the order quantity of an item that is planned to be ordered in the planned time period for this order that will ensure that the item is received when needed. Planned order release is determined by offsetting the planned order receipt by procurement lead time of that item.

_Order Rescheduling_: This highlight the need of any expediting, de-expediting, and cancellation of open orders etc. in case of unexpected situations.

### Level of an Item

The level of an item is the maximum number of stages of assembly required to get the item into an end product.



## **MRP Extensions **

### **MRP II - Planning of Manufacturing Resources**

The MRP II connects the data thrown by the MRP with the financial system of the company.

The report issued by the MRP II not only shows the planning of material resources but also allows to visualize monetary data of the raw material and labor required.

### **Closed cycle MRP**

MRP system that feeds back the programming from the inventory control system. Provides information to the capacity plan, master production schedule and production plan.

### **Capacity planning**

Feedback about the workloads of a certain area in order to balance accomplish all the tasks that have been assigned.






> Gallego G., Material Requirement Planning, Columbia University, Obtained from: http://www.columbia.edu/~gmg2/4000/pdf/lect_06.pdf

> Heizer J. & Redner B., Principles of Operations Management, Chapter 14

> National Programme on Technology Enchanced Learning, MRP Objectives, Obtained from: https://nptel.ac.in/courses/112107142/34