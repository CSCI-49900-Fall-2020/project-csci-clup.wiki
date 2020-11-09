# Group Authoring

## Group Members:
Ethan Sam - Front-end 

Kasey Harvey - Front-end 

David Chen - Back-end

Mengzhen Zhao - Back-end

Christos Kamaris - Back-end

## Front - end 
Find a template for website (Skeleton for website)

* Registration 

 1. Customer

            * First Name, Last Name, full address, email, cell number

 1. Business: (put on footer?)

            * Store name, Store address, Store hours, Store capacity, Store contact, Store owners name, Store owners email, Store owners phone number

          * Sign in page - (Is also the homepage)

                     1. Username
                     2. Password
                     3. Forgot Password (Send a verification to your email (API)) 

* Admin Control Panel - Management
           1. Adjust store hours
           2. Change store information
           3. Change contact information
           4. Control store capacity
           5. Stop new clients from reserving - Throttle 
           6. Manually add customer 
           7. List of registered customers
           8. List of reservations 
           9. Send announcement to customers
           10. Set group limits?
* Customer Panel
           1. Look up a store
           2. See store information
           3. Make a reservation (Get a ticket)
           4. Cancel a reservation
           5. Change contact information
           6. Change Password
* Reservation
           1. Store
           2. Time slot
           3. How many people are coming (Group or single reservations)
           4. Get ticket number on confirmation
## Back - end 
           1. Database - MySQL 
           2. Schema - Store
           3. Within the store we have people
           4. Customers - From Registration form (and database)
                      * uniqueID INT DISTINCT AUTOINCREMENT 
                      * firstName varchar(64)
                      * middleName varchar(64)
                      * lastName varchar(64)
                      * address varchar
                      * zipCode varchar(5)
                                 * city varchar
                                 * state varchar
                      * cell (varchar(12)/string)
                      * placeOnLine int //0 if they’re not online. 

 5. Management

# Github projects URL 

https://github.com/CSCI-49900-Fall-2020/project-csci-499-clup/wiki/Group-Authored-Section

 