# API WEB - TFM-AWS

***

## CUSTOMER

_Customer information form._

* ### TEMPLATE: [_customer.html_](https://github.com/ggordo12/AWS-Lambda/blob/main/src/resources/templates/customer.html)

![customer.html](https://github.com/ggordo12/AWS-Lambda/blob/main/documentation/images/webTemplates/customer.png)

***	

## SAVE CUSTOMER INFO

_Saves the information of the form and creates a new Customer._
|Method| URL|
|:----:|:--:|
|POST|{AWS_URL}/api/customer|

***

## COMPANY

_Customers Company information form._

* ### TEMPLATE: [_company.html_](https://github.com/ggordo12/AWS-Lambda/blob/main/src/resources/templates/company.html)

![company.html](https://github.com/ggordo12/AWS-Lambda/blob/main/documentation/images/webTemplates/company.png)

***

## SAVE COMPANY INFO

_Saves the information of the form, creates a new Company and adds the new Company to the Customer._
|Method| URL|
|:----:|:--:|
|POST|{AWS_URL}/api/{customerid}/company |

***

## PRODUCT

_Product selection form._

* ### TEMPLATE: [_product.html_](https://github.com/ggordo12/AWS-Lambda/blob/main/src/resources/templates/product.html)

![product.html](https://github.com/ggordo12/AWS-Lambda/blob/main/documentation/images/webTemplates/product.png)

***

## GET PRODUCTS

_Returns the actual products available to be selected by the Customer._
|Method| URL|
|:----:|:--:|
|GET|{AWS_URL}/api/products|

***

## SAVE NEW BUDGET

_Creates a new budget with the information of the selected products by the Customer._
|Method| URL|
|:----:|:--:|
|POST|{AWS_URL}/api/{customerid}/budget|

***

## BUDGET

_Summary of the Budget._

* ### TEMPLATE: [_budget.html_](https://github.com/ggordo12/AWS-Lambda/blob/main/src/resources/templates/budget.html)

![budget.html](https://github.com/ggordo12/AWS-Lambda/blob/main/documentation/images/webTemplates/budget.png)

***

## GET BUDGET

_Returns the information of the recently created Budget._
|Method| URL|
|:----:|:--:|
|GET|{AWS_URL}/api/budget/{budgetid}|

***