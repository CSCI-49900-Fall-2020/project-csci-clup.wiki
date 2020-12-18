# Final Written Report
Ethan Sam, Kasey Harvey, David Chen, Mengzhen Zhao Christos Kamaris


## Abstract: 
**CustomerLineup** is a web application that modulates the influx of customers for registered stores. Our service offers a safe and efficient method to monitor customers in-store and those on line with an innovative ticketing system. We understand that **COVID-19** has made shopping stressful and uncertain. We strive to return in-store shopping to its former glory by creating an easy and intuitive step-based system of lining up, shopping, and exiting a given store reflected in an easy-to-use customer queue.              
##  Introduction:
Currently, during the COVID-19 Pandemic, stores and facilities have the inherent issue of having a long query of customers line up, sometimes in inclement weather. We are living in a time where the simple act of going outside is a risk that can negatively impact our health and the health of those around us. This, overall, has put a strain on communities. Stores now are enforcing strict guidelines like six-foot distance restrictions, and contactless payment options. Therefore, customers need to be able to enter a store with minimal wait times and to exit promptly after shopping.

Suppose you want to go in-store to buy groceries, perhaps to pick up bread, milk, and toiletries, and other goods. Everyone else wishes to do the same in order to minimize human interaction to avoid spreading the virus, however, you can’t leave your son at home alone. With CustomerLineup, you can line up virtually for a store of your choice, and leave without having to wait in a long line.

The contributions of this project are that it creates a simple and efficient method to line up for a store virtually while you can do other things. This web application was developed with the COVID-19 pandemic in mind and allows businesses to modulate customer influx by setting store hours, group limits, and limits for those who can be in line at a given time. The core of the CustomerLineup project is the innovative ticketing system which leverages a generated QR code for customers to enter and exit the queue efficiently in order to minimize interaction and to streamline the process of shopping.

##  Main Content:
  * Recap problem, this time with details. (0.5 pages)
  *  The idea (1 page)

CustomerLineup is a novel project in the sense that it is the first web-based application that attempts to minimize the length of time that a customer waits in line for a store. It also allows for the modulation of customers in line, meaning that when a user signs up for a store, it enables the user to be able to line up virtually for a store, given that the store has also registered to be a business. The web application does this by scheduling registered customers on a query. When this query fills and reaches the given ceiling value, a notice is given to the respective business saying that the queue is full. For customers, it will say that the line is full and will have to wait. Optimally, there should be a steady stream of people entering the queue and an equally steady amount of people leaving the queue.

For unique situations like bursts of people who wish to enter the queue, group size and line size limit buffers probabilistic traffic like this. The point of this queue is to buffer the number of people that can be in a store at any given time and to prevent over-crowdedness. For instance, restaurants and other businesses understand what times of the day there is most likely to be a burst or a large sum of people coming to the store. To hedge for this, businesses can reduce group size limits based on the rate of people arriving at the store per hour. A reminder on the web application reminds you to wear a mask, to stay at least six feet from others, and when to enter the store once space becomes available. These messages are sent to clients who have successfully entered the queue and

Our ticketing system allows people to sign up online, over the phone, or in person. Tickets are given on a first-come, first-serve basis. A business view capacity monitor gives the store personnel a way to visualize the number of people in their store, and when the number of people in store can potentially become dangerous. Customers also have an “I’m nearby button,” which indicates to the businesses which customers most likely need to be served first.

Besides the Business-customer style of relationship, businesses can also act as a customer. By this, I mean that registered businesses can also enter the queue for another business. This may indicate a priority for this type of customers as their services are also valued.

## Technical Details   
    
#### Ethan
AJAX was used to create a data flow for the Business Control 	Panel and Customer Queue view. We needed to first understand the stateless nature of http requests, meaning that there isn’t memory held in an HTTP request, and instead, that HTTP has Cookies that allow the server to track and read the user’s state. This also keeps track of user connections. AJAX stands for Asynchronous JavaScript and XML. By design, it exchanges small amounts of data with the server under-the-hood, therefore we used a JavaScript function to simultaneously make a GET request to the database to retrieve the number of customers current In store and update the current value of in-store customers on a portion of the view, asynchronously. To do this, a callback function was triggered to increment or decrement the database’s instore value, while also sending back an HTTP Response to reflect that newly updated value on the front-end.

To fulfill the webservices portion of the project, the team used Azure to connect a MySQL database for our backend and PythonAnywhere’s web-hosting service to deploy our web-application with SSL encryption. Our use-case of the MySQL relational database was to log customer and business data. This server-side service supports fast writes for customer and business registration and can take the load of many read/writes for entering and leaving the queue.

The team fulfilled the native client requirement by using the MySQL Workbench client. In Django, the creation of models written in python describes the structure of data reflected in the backend tables. With the commands, ``python manage.py makemigrations`` and ``python manage.py migrate``, we were able to translate models written in python to raw SQL data which could be read by the MySQL Workbench Client and be manipulated by user-created queries.

Customer Lineup’s security is handled by Django’s onboard middleware. Django’s Cross-site scripting (XSS) protection leverages Django templating to mitigate these types of attacks. Its Cross-site request forgery (CSRF) protection is built into the framework and checks for a secret when POST requests are made. This helps to mitigate malicious users from “replaying” requests made to compromise potentially sensitive information.


#### David
The way our algorithm works is that first, a business needs to sign up for our web app and enter their business hours. Then the business can tell customers to use our web app to join the line. New MySQL tables (model) were created for customers and businesses. The customer uses the auth_user table, posts_profile table, and posts_customer table. The business uses all of that and an additional table named posts_business. posts_profile is an extension of the auth_user table and allows us to have extra fields such as phone numbers. Posts_business was made to hold the businesses' information which includes the store's address, the store's hours of operations, and the store's phone number.

After the user signs up for an account, they are automatically authenticated and logged in. Once logged in, the user will be redirected to another page. If they are a customer, they will be redirected to "Enter The Line" page where they can find a list of business and be able to go on line for that business. 
	
###### Business Users: 
If the user is a business, they are redirected to the "control panel page" where they can see how many people are signed up for their business. If they click on "scheduled" or the number that appears scheduled, they can see a list of users that signed up for their store.

"Scheduled" shows the customers that signed up for their store using our web app. "In-Line" means the user has already been notified that their turn is coming up, they've clicked the "I'm near the vicinity" button and they're outside the store in line waiting to scan their QR code. "In-Store" shows a list of people that have already scanned their QR code and are currently shopping in the store. When the customer is ready to leave, the same person who scanned their QR code to let them into the store scans them out. 
###### Customers on Line:
When the user leaves the line, it will remove the user from the customer queue. Our algorithm has a variable named total_people_to_email_line which is the number of groups to notify when their turn is about to come up. For example, if total_people_to_email_line = 2, then it will email the first two people on line that their turn is coming up. It will not email people who are ahead of the person that left the line. For example, if the position numbers are 1,2,3. If the user with position number 2 leaves the line, only the person in position 3 will be emailed, because the person in position 1 has been notified already. 

#### Kasey Harvey
Starting off this project, we all needed to learn all our used languages from scratch. We took a poll of popular programming languages and decided to use Python, which meant creating a Python web application. After deciding that, we needed to decide on a framework. At first, our main two picks were React and Express. However, after consulting with our professor, we decided Django would be our best option. Django is a full-stack Python web framework, therefore it provided everything we needed for our web application, we just needed to learn more to figure out how to use them. After a solid week and a half of research, we met up with our gained knowledge and started our Django application. We split the team into two parts Ethan and I at the front-end, and David, Christos, and Mengzhen at the backend. We decided to use bootstrap for the design of the front-end and MySQL for the backend. Although the teams were readjusted a bit, our goals were still being accomplished. Everyone in the front-end was required to learn BootStrap4, HTML, and CSS in order to construct our site a beautifully as we wanted. It took plenty of trial and error, but we decided on a purple and white theme, that would remain for the entirety of the project. From having our theme, creating the looks for each page was just a matter of organizing containers and rows to fulfill our needs. As for the backend, we discovered Django has its own form of tables for the database called Django “model”. Although we had already manually written MySQL tables, we decided it would be best to Django’s models rather than to manually code. The models were fairly easy to implement, so setting up all the models we needed was a breeze. The trouble came when we needed to manipulate or iterate over the tables. We found quite some difficulty learning the limitations and functions of the models. Since it was easy to set up, it was assumed that it would be easy to maneuver as well. With time and research, we found our way around it, and from there dealing with models were black and white. 

To create the signup and login pages, we used Django “forms”. With the forms, we were able to label fields, grab and clean data, and were able to set if a field was required. From getting this data with the request “GET” or “POST”, we were able to create users and authorize them in the backend. Django also has a built-in function that creates new users to the database and stores only certain information about the user, so we could not find a way to differentiate a business from a customer. So, we then created models for both businesses and customers that stores all necessary information, such as contact information and store information, as well as a Boolean indicator to tell if the user is a business or customer. With this implementation, we were able to use one HTML page but display different objects depending on if they were a business or customer. This mainly impacted the home page and profile settings. In addition, we were also able to set limits on what page can be viewed depending on the type of user as well. For example, a customer would not be able to see the ‘control panel’ page, a page to check-in and out customers out of a business. 

Additional functions that are vital to our project are “please_login_view “, “user_must_login” and “login_excluded” which helps to secure the integrity of our website. This first function “please_login_view”, will ask the user to enter their login information if they are trying to access any pages that need user information. The second function “user_must_login”, requires users to login before they are allowed to go certain pages, else it redirects them to another page, mainly the home page. The last function “login_excluded” does the opposite. It requires a user to be logged out to see certain pages, for example, resetting their password. 

#### Mengzhen
Although different types of users have limited accessibility to pages. Business users have the same access of the pages as customer users, meaning the business can become a customer and lineup for other stores. Both customer and business users can edit their profiles by clicking on their username on the navigation bar after login. On the profile page, customer users can change their username, contact information including the password of their account. Business users can change their store address, store name, contact information, business operating hours, store capacity, account password, and customer group limit for entering their store. For the operating hours, a business user can set different business times on different days of the week. All users have access to the “enter the line” page, which displays brief information of those businesses who signed up on our app. On the “enter the line” page, store name, address, and storage capacity, and a number of people already in the store are listed as a table form where store name and address are clickable links. More sufficient information of each store such as store phone number, address, operating hours, maximum group size to enter the store will be shown on the page when clicking on the store name. Customers can sign up to enter the line from there for that specific store by just simply enter a number that does not exceed the maximum group size business users had set for their store. The store address and the store phone number are listed as hyperlinks on the store_details page. For example, if a customer wants to contact “7/11”, that customer can just click on the phone number provided, and it will show in a window ask permission to deal that number using the keypad on your phone. And when clicked on the address of a store, it will direct to a google map link of that address with pictures of street views and directions. With the details provided, customer users can easily contact a store and get directions to that store address instead of googling it. And they can choose whichever store is close to their location or the store that suits their sense of security best.

After signing up for store visits, customers can simply find out which store they signed up for on the “my Schedule” page. it shows the name of the store user signed up for, the user’s group size, ticket number, and the total number of people on line. The ticket number there somewhat indicates where the customer is on the line but the number is not changeable like the number of total people on line do. Total number on line keep track of people entering and leaving the queue but the ticket number only tells you, you are that number of the group signed up for their store. However, if the customer checked the box to receive a text when signing up for a store, they will be notified next is their turn after people in front of them leave or check out. Also if customers signs up for a store by mistake they can just click on the leave line for the store and have to click on the confirm button if leaving for sure instead of leaving it by accident. 

##  Conclusions and further work 
This app is designed not just to protect people’s safety under current circumstances (COVID-19), but also to help business users to better manage their business and provide customers with various choices of which store to go to depend on their needs and locations. 

In addition, we might automated COVID Requirements, add reservation functionality and customer vicinity to the store, and extend the features such as adding a list of available items of each store in the future.  

##  References
> “Django Documentation” Django, docs.djangoproject.com/. 

> “Python Django Web Framework - Full Course for Beginners.” YouTube, YouTube, 2 Jan. 2019, www.youtube.com/watch?v=F5mRW0jo-U4. 

> “Django Bootstrap: An Essential Framework to Beat Your Competitors!” DataFlair, 17 June 2019, data-flair.training/blogs/django-bootstrap/. 

> Fiona. “Django: Switch from sqlite3 to Mysql.” DEV Community, DEV Community, 4 Aug. 2020, dev.to/chanyayun/django-switch-from-sqlite3-to-mysql-2i6o. 

>Drake, Victoria. “How to Write Efficient Views, Models, and Queries in Django.” FreeCodeCamp.org, FreeCodeCamp.org, 27 July 2020, www.freecodecamp.org/news/how-to-write-efficient-views-models-and-queries-in-django/. 

>“MySQL Connector/Python Developer Guide :: 5.1 Connecting to MySQL Using Connector/Python.” MySQL, dev.mysql.com/doc/connector-python/en/connector-python-example-connecting.html. 

>“Learn Web Development.” Learn Web Development | MDN, developer.mozilla.org/en-US/docs/Learn/Server-side/Django/Home_page. 

>Vitorfs. “How to Use Bootstrap 4 Forms With Django.” Simple Is Better Than Complex, Simple Is Better Than Complex, 13 Aug. 2018, simpleisbetterthancomplex.com/tutorial/2018/08/13/how-to-use-bootstrap-4-forms-with-django.html. 

> Vitorfs. “How to Create User Sign Up View.” Simple Is Better Than Complex, Simple Is Better Than Complex, 18 Feb. 2017, simpleisbetterthancomplex.com/tutorial/2017/02/18/how-to-create-user-sign-up-view.html. 

>“Django Create Table Dynamically In MySQL PhpMyAdmin Database.” YouTube, YouTube, 3 May 2020, www.youtube.com/watch?v=4DmiwDWs6hs. 

>“Filter Form Table Search | Django (3.0) Crash Course Tutorials (Pt 12).” YouTube, YouTube, 13 Dec. 2019, www.youtube.com/watch?v=G-Rct7Na0UQ. 

>“Qrcode.” PyPI, pypi.org/project/qrcode/. 

>“Django Static Files Handling Made Simple - Even Your Kids Can Do It!” DataFlair, 3 June 2019, data-flair.training/blogs/django-static-files-handling/. 

>“Understanding Django In 30 Minutes | Eduonix.” YouTube, YouTube, 6 July 2018, www.youtube.com/watch?v=IMG4r03G6g8. 

>“Deploy a Django App to Python Anywhere.” YouTube, YouTube, 12 Jan. 2018,www.youtube.com/watch?v=Y4c4ickks2A. 

>Ling, Xiao. “Building Django Barcode Scanning App.” Dynamsoft Developers, 30 Oct. 2019, www.dynamsoft.com/codepool/django-barcode-scanning-app.html. 

>Sanket. “Django Async: What's New and What's next?” DeepSource, DeepSource, 14 Aug. 2020, deepsource.io/blog/django-async-support/. 

>schafer5. “Python Django Tutorial: Deploying Your Application (Option #2) - Deploy Using Heroku.” YouTube, YouTube, 19 Feb. 2019, www.youtube.com/watch?v=6DI_7Zja8Zc.

>“Where Developers Learn, Share, &amp; Build Careers.” Stack Overflow, stackoverflow.com/.  