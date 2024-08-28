# Overview of Security and Web Systems Implementation
This document outlines the key steps and components involved in the implementation of a secure web system using Amazon Web Services (AWS). The solution is designed to provide a robust infrastructure for a web application with secure data handling and database management.

## 1. Domain and SSL Configuration
A proper HTTPS domain was established using an Amazon Linux 2 instance, with the domain named ljpki.duckdns.org. The security of the HTTPS configuration was validated using the SSL report from Qualys, ensuring that the Apache web server was correctly configured and operational. The use of HTTPS ensures encrypted communication between the client and server, safeguarding data in transit.

## 2. SSL Certificate Management
A certificate for the website was generated using Let’s Encrypt, a recognized Certificate Authority (CA). The certificate files (certificate.pem and privatekey.pem) were imported into the AWS Certificate Manager. This integration ensures that the website's SSL certificates are properly managed and automatically renewed, providing ongoing security for the domain.

## 3. Website Development
The development of the website involved creating both front-end and back-end components to enable user interaction and dynamic content delivery based on the user’s department. The website is designed to authenticate users, capture their input, and route them to the appropriate departmental resources based on their credentials.

### *index.html* - User Login and Department Selection:

*The index.html file serves as the entry point to the website, presenting a login form for users. This form captures the username, name, password, and department information from the user. The form is contained within a ``<div>`` with the class container, ensuring it is centered and styled appropriately. Each input field (Username, Name, Password) is wrapped in a ``<div>`` with the class form-group to maintain consistent styling. The department is selected via a dropdown <select> element, with options for Sales, Engineering, HR, and IT. The form data is submitted via the POST method to index.php, where it is processed for authentication and routing.*

### *index.php* - User Authentication and Redirection:

*The index.php file processes the form data submitted from index.html. It handles user authentication and redirects users to their respective department pages. The script begins by defining the correct username (LJ26) and password (Goldstein). It checks whether the form was submitted via a POST request and then retrieves the submitted data (username, name, password, and department). If the submitted username and password match the predefined correct values, the script proceeds to redirect the user based on their department. Redirection is handled by a switch statement that checks the department value. Depending on the department, the user is redirected to the corresponding departmental page (sales.php, engineering.php, hr.php, or it.php), with their name passed as a URL parameter.*

### *engineering.php* - Department-Specific Content Delivery:

*The engineering.php file is an example of a departmental page that displays resources related to the Engineering department.
The script begins by establishing a connection to the MySQL database. It uses the server’s private IP address, along with the database credentials (root user and fat password), and connects to the engineering database. The connection is checked for errors, and the script terminates with an error message if the connection fails. A SQL query is executed to select all records from the employees table within the engineering database. The query results are stored in the $result variable.The script checks if there are any rows returned by the query. If so, it loops through each row and outputs the data (ID, Name, Job Title) in an HTML table format. If no records are found, a message indicating "No results found" is displayed. At the top of the page, the user is greeted with a personalized message that includes their name, which was passed as a parameter in the URL. This development approach ensures that users can securely log in, are authenticated, and then are provided with the correct departmental resources based on their input. The use of PHP for back-end processing and MySQL for data management allows for a dynamic and interactive user experience.*

## 4. Database Infrastructure
The database infrastructure was implemented using MariaDB, with databases set up on both Amazon Linux 2 and Red Hat servers. Each department has a dedicated MySQL database, hosted on a separate EC2 instance within the same subnet. These databases are accessed using private IP addresses, ensuring that data remains secure within the internal network.

Database Setup: MariaDB was installed on all EC2 instances, with MySQL databases configured for each department.
Remote Access Configuration: Remote access to the databases was configured, allowing secure communication between the web server and backend databases.

## 5. Future Steps
To enhance the system's reliability, cron jobs can be scheduled on the backend EC2 instances to automatically back up SQL databases to an Amazon S3 bucket. This automated backup process ensures that data is regularly saved, protecting against data loss in the event of a failure.



