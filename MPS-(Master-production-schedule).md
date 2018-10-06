# Master Production schedule (MPS).
The master production program details how many final elements will be produced within specific periods. That is, answer the questions:
**How many final elements must be produced?** and **when?**.

Before knowing the method to make the master production program, you need to take into account certain aspects:

**1**. The sum of the amounts in the one included in the MPS must be equal to those of the sales and operations plan,
because the MPS must be designed taking into account the production and sales capabilities of the company.

**2.** Production quantities must be allocated efficiently over time. The planner must select lot sizes for each reference or SKU (**Stock-keeping unit**, which is the identification of the product in legible codes for computerized inventory control systems), considering various economic factors, such as preparation costs and inventory maintenance costs.

**3.** The capacity limitations of the company, which is closely related to point 1. For example: The capacity of machines or labor, storage space or working capital, are some of the limitations that can determine the dates and amounts of the MPS.


For all the above, we can generalize certain steps of how to build an MPS, through a logical flow diagram, specifying the people responsible for each step.

![](https://github.com/icesivip/qsb/blob/master/MPS.png)

## Development of an MPS

The development of an MPS consists of basically two steps:

**1.** Calculate projected inventory available.

**2.** Determine the dates and magnitude of the production quantities of specific products.

**Projected available inventory** is an estimate of the quantity of inventory available at the end of each period, once the demand has been satisfied.

**Formula:**
![](https://github.com/icesivip/qsb/blob/master/Captura.PNG)

In the formula, the highest factor between **orders** and **forecast** is taken as the value of **requirements for the period**, because if the highest factor is the orders, we will not produce less than what we already have in charge for the period, and if the factor high is the forecast, we will have reserve units in case something unexpected happens.

Having the above clear, we will proceed to calculate the available inventory projected for the period, and once obtained the data, we will evaluate it with a simple decision: if my projected available inventory is greater than zero, I continue with the calculation of the next period, if is less than zero, an amount of MPS will be budgeted for that period (that is, a batch of finished product), and so on with the other weeks until the entire specified time horizon is completed (one week, one month, one quarter, one year).

The purpose of this is to maintain the non-negative balance of the projected inventory available, because when missing inventory is detected, it will be necessary to program adequate amounts in the MPS to compensate it.

## Available to promise inventors (ATP)

It is the amount of final elements that marketing can promise to deliver on specific dates. So, it is the difference between what is budgeted to produce and the sum of the orders of the clients until a period n-1 from which it is expected to receive another quantity of MPS (another batch of finished product).

**Formula:**
![](https://github.com/icesivip/qsb/blob/master/ATP.PNG)








