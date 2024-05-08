Welcome to the MadeEasyPHPBackend wiki!

Made Easy is an application that brings artisans with expertise in a particular field, and 
individuals who need services from a particular field together.
Whereby clients can search for artisans of their own interest, with skills the client is in need 
of. A client can request services from one artisan at a time and an artisan can provide 
services to one client at a time. 
Every new artisan registers with their email address and creates their own password to 
access their account. The artisan will disclose their skills, contact details, city which they 
reside in and a picture of themselves. 
Every new client registers with their email address and creates their own password to access
their account. The clients will disclose their contact details, city which they reside in and a 
picture of themselves.
Clients are able to provide ratings and comments for the services provided by the respective 
artisan. Artisans are also able to provide ratings and comments on the experience they had 
in providing services to the respective client. Each rating along with its comment is made by 
a client/artisan to an artisan/client. An artisan can get and make many ratings and 
comments and a client and make and get many ratings and comments. 

### The sql queries to create tables...

#### Create mc_user_customer table
mysql> CREATE TABLE mc_user_customer(user_id INT AUTO_INCREMENT , 
->email VARCHAR(200), 
-> username VARCHAR(50), profile_pic VARCHAR(250), password VARCHAR(100), 
->city VARCHAR(50), 
 -> phone_number VARCHAR(15), PRIMARY KEY(user_id , email));

Query OK, 0 rows affected (0.05 sec)


#### Create mc_user_artisan table
mysql> CREATE TABLE mc_user_artisan(user_id INT AUTO_INCREMENT , 
-> email VARCHAR(200), 
-> username VARCHAR(50), profile_pic VARCHAR(250), password VARCHAR(100), 
-> city VARCHAR(50), 
-> phone_number VARCHAR(15), skills LONGTEXT,PRIMARY KEY(user_id , email));

Query OK, 0 rows affected (0.07 sec)


#### Create mc_user_comments table
mysql> CREATE TABLE mc_user_comments(com_id INT AUTO_INCREMENT, 
 -> com_from_user_email VARCHAR(100), com_to_user_email VARCHAR(100), 
 -> com_rating FLOAT , com_message LONGTEXT, com_date TIMESTAMP, 
 -> PRIMARY KEY(com_id, com_from_user_email, com_to_user_email) );

Query OK, 0 rows affected (0.09 sec)


#### Create mc_user_rating table
mysql> CREATE TABLE mc_user_rating(rating_id INT AUTO_INCREMENT, 
 ->rating_user_email VARCHAR(100), high_rating INT , low_rating INT , 
 -> total_rating FLOAT, PRIMARY KEY(rating_id, rating_user_email) );

Query OK, 0 rows affected (0.07 sec)

[REPORT_MC&DBF_APP.pdf](https://github.com/Fankholor-sudo/MadeEasyPHPBackend/files/15249733/REPORT_MC.DBF_APP.pdf)

