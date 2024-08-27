Step-by-step documentation for installing MariaDB on both Amazon Linux 2 and Red Hat servers, including PHP and MySQL module installation. 

MariaDB Installation Guide
==========================

Amazon Linux 2 Server
---------------------

1. Update the system:
   ```
   sudo yum update -y
   ```

2. Enable and install MariaDB:
   ```
   sudo amazon-linux-extras enable mariadb10.5
   sudo yum install -y mariadb-server
   ```

3. Start and enable MariaDB service:
   ```
   sudo systemctl start mariadb
   sudo systemctl enable mariadb
   ```

4. Secure the MariaDB installation:
   ```
   sudo mysql_secure_installation
   ```
   - Follow the prompts to set a root password and secure the installation

5. Install PHP and MySQL module:
   ```
   sudo amazon-linux-extras enable php7.4
   sudo yum install -y php php-mysqlnd
   ```

6. Install Apache web server (if not already installed):
   ```
   sudo yum install -y httpd
   sudo systemctl start httpd
   sudo systemctl enable httpd
   ```

7. Restart Apache to apply changes:
   ```
   sudo systemctl restart httpd
   ```

8. Verify MariaDB installation:
   ```
   mysql --version
   ```

9. Test MariaDB connection:
   ```
   sudo mysql -u root -p
   ```
   - Enter the root password you set earlier
   - Type `EXIT;` to leave the MySQL prompt



Red Hat Server
--------------

1. Update the system:
   ```
   sudo dnf update -y
   ```

2. Install MariaDB:
   ```
   sudo dnf install -y mariadb-server
   ```

3. Start, enable, and check status of MariaDB service:
   ```
   sudo systemctl start mariadb
   sudo systemctl enable mariadb
   sudo systemctl status mariadb
   ```

4. Secure the MariaDB installation:
   ```
   sudo mysql_secure_installation
   ```
   - Follow the prompts to set a root password and secure the installation

5. Install PHP and MySQL module:
   ```
   sudo dnf install -y php php-mysqlnd
   ```

6. Install Apache web server (if not already installed):
   ```
   sudo dnf install -y httpd
   sudo systemctl start httpd
   sudo systemctl enable httpd
   sudo systemctl status httpd
   ```

7. Restart Apache to apply changes:
   ```
   sudo systemctl restart httpd
   ```

8. Verify MariaDB installation:
   ```
   mysql --version
   ```

9. Test MariaDB connection: (i set password to “fat”)
   ```
   sudo mysql -u root -p
   ```
   - Enter the root password you set earlier
   - Type `EXIT;` to leave the MySQL prompt

2. Configure security groups in AWS to allow traffic on port 3306 between your servers.

![Picture of Security Group](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%207.44.36%20PM.png)




How to create a mySQL database and give remote access. 

1. Log into MySQL as root:
   ```
   mysql -u root -p
   ```
   When prompted, enter the password: fat

2. Create the HR database:
   ```sql
   CREATE DATABASE hr;
   ```

3. Switch to the HR database:
   ```sql
   USE hr;
   ```

4. Create a table for employees with a single name field:
   ```sql
   CREATE TABLE employees (
     id INT AUTO_INCREMENT PRIMARY KEY,
     full_name VARCHAR(100),
     phone_number VARCHAR(12)
   );
   ```

5. Insert Seinfeld-inspired employee data:
   ```sql
   INSERT INTO employees (full_name, phone_number) VALUES
   ('Jerry Seinfeld', '406-555-1234'),
   ('Elaine Benes', '406-555-5678'),
   ('George Costanza', '406-555-9876'),
   ('Cosmo Kramer', '406-555-4321'),
   ('Newman', '406-555-8765');
   ```

6. Verify the data:
   ```sql
   SELECT * FROM employees;
   ```
7. Grant remote access to the root user:
```sql
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'password';
FLUSH PRIVILEGES;
   ```
8. Exit MySQL:
   ```sql
   EXIT;
   ```
