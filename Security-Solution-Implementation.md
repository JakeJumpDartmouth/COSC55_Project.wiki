## Step 1: 
Make a proper HTTPS domain using a Amazon Linux 2 instance; we named ours ljpki.duckdns.org. 
We checked its security using the SSL report from Qualys. And we verified the apache was working. 
https://docs.aws.amazon.com/whitepapers/latest/logical-separation/encrypting-data-at-rest-and--in-transit.html

![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%207.45.16%20PM.png)
![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%207.45.33%20PM.png)
![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%207.45.45%20PM.png)

## Step 2:
Then we made a certificate for the website using Lets Encrypt. Then we imported the certificate using the certificate.pem and the privatekey.pem to import the bodies into the AWS Certificate Manager to have AWS have our certificate. 

![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%207.46.07%20PM.png)


## Step 3:
Next we, made the HTML and the PHP files for the website so the users can navigate to their department after inputting their username, password, and department. 
https://www.w3schools.com/html/
https://www.w3schools.com/php/

Start page with login:
![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%207.46.21%20PM.png)

Department page:
![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%207.46.47%20PM.png)

Index.html: This HTML file creates a simple landing page with a form where users can input their username, name, password, and select a department. The form is styled with CSS to be centered on the page and visually appealing. Upon submission, the form data is sent to index.php for processing.
![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%207.47.30%20PM.png)

Index.php: This PHP script handles form submissions from the landing page. It checks the provided username and password against hardcoded credentials, and if correct, redirects the user to a department-specific page. The script includes the user's name in the URL for a personalized greeting on the destination page.
![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%207.47.39%20PM.png)

engineering.php (all department files are very similar): This script connects to the engineering database, retrieves employee data, and displays it in a formatted table on an HTML page.
![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%207.47.50%20PM.png)
![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%207.48.00%20PM.png)

## Next steps:
https://dev.mysql.com/doc/
Install MariaDB on both servers. 
Make a mySQL data base in a redhat instance. 
This is the engineering database for example. 
need comments here
![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%207.48.12%20PM.png)

Accessing the sql database on the redhat instance from the linux 2 instance using the redhat instance private ip address proof:
![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%207.48.24%20PM.png)

Take note of the bind address, it is the private ip of the instance.

![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-28%20at%2012.09.57%20AM.png)

## For detailed documentation on implementing Maria DB please click [here](https://github.com/JakeJumpDartmouth/COSC55_Project/wiki/MariaDB-Installation-Guide)
