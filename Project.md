
***
# Project description
## Problem Statement 
Due to the limited number of guests the restaurant can accommodate， during the peak meal time, customers usually need to wait for the seats, and the restaurant could be very crowded. It not only affects the customers’ dining experience, but also unnecessarily wastes the time of the guests. Customers may not have enough time or patience to wait. It is possible that some customers are willing to  wait for a long time to be served, by then they may already be starving. All these problems may affect the restaurant's rating in the minds of customers, which in turn may cause the restaurant to lose some customers. 

## Account Role-Username/Password

Admin - admin/admin

Customer - alice/alice, bob/bob

Deliver - dan/dan

Employee - charlie/charlie


## Proposed Solution 
The restaurant take-out system can solve the problem of too many people coming to the restaurant at the peak time, and it can allow guests to enjoy delicious food anywhere they like. It is fast and convenient.

## How it works?
A customer view the menu and create an order, then the restaurant employee post the order to all the deliveryman. The deliveryman will decide whether or not to accept the order by checking the distance between customer and themselves. The order stays if nobody accepts it. Once an order is accepted, it will be delivered to the customer. Any user can cancel the order before it’s delivered. 
![](https://github.com/webdev-5610/FoodDelivery/blob/shiqi/wiki-image/Project%20Description.jpg)

_Fig.1 Relationships between roles_

## What can each type of roles do in our website?
### Anonymous users 
Only have access to browse the menu of the restaurant before login
### Registered customers: 

     Login/ logout
     View/ edit profile
     Add dishes in shopping cart
     Check out order
     Check the status of current order
     Cancel a current order
     View order history
### Restaurant employee: 

     Login/ logout
     View/ edit profile
     Edit menu
     Send current order to all deliveryman 
     Cancel current order
     View order history
### Delivery: 

     Login/ logout
     View / edit profile
     Accept order
     Deliver order
     Cancel order
     View the details of current order
     View order history
### Admin: 

     Login/ logout
     Delete / list all the other users

![](https://github.com/webdev-5610/FoodDelivery/blob/shiqi/wiki-image/Project%20Description%20(1).jpg)

_Fig.2 flow chart(customer)_




![](https://github.com/webdev-5610/FoodDelivery/blob/shiqi/wiki-image/Project%20Description%20(2).jpg)

_Fig.3 flow chart(restaurant employee)_




![](https://github.com/webdev-5610/FoodDelivery/blob/shiqi/wiki-image/Project%20Description%20(3).jpg)

_Fig.4 flow chart(deliveryman)_




![](https://github.com/webdev-5610/FoodDelivery/blob/shiqi/wiki-image/Project%20Description%20(4).jpg)

_Fig.5 status of an order_

                           
## What API do we use?
### Frontend
    
   Angular google maps - AgmDirectionModule, AgmCoreModule

    dependencies:
        "@agm/core": "^1.0.0-beta.5",
        "agm-core": "^1.0.0-beta.5",
        "agm-direction": "^0.7.6",
        "@types/googlemaps": "^3.30.19"
    
### Backend

Google distancematrix api (learn more)

https://maps.googleapis.com/maps/api/distancematrix/json

