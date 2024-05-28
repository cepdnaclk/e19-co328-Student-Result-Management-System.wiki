# Setup Springboot Application

1. Make sure JDK 21 is installed. To install it via IntelliJ go to File -> Project Structure -> Project under Project Settings -> SDK -> Download JDK... -> Select Version (21) and Vendor (Oracle OpenJDK)
2. Make sure Maven is installed and to download dependencies via IntelliJ Right click on the pom.xml file in the root directory -> Maven -> Reload project
3. Install node dependencies
```bash
cd path/to/project
npm i
```

# Setup Database

1. Create the MySQL database
```mysql
CREATE DATABASE academetrics; 
```
2. Create user credentials for the springboot application
```mysql
CREATE USER 'academetrics-spring'@'localhost' IDENTIFIED BY '123';
GRANT ALL PRIVILEGES ON academetrics.* TO 'academetrics-spring'@'localhost' WITH GRANT OPTION;
``` 
3. Make sure the MySQL server is running on port 3306

# Running Application
1. Make sure there is no processes on ports 8080 and 3000
2. Start application from IntelliJ. Run -> Run 'AcademetricsApplication'
3. Enable tailwind hot reloading (More info at: https://www.wimdeblauwe.com/blog/2022/07/03/thymeleaf-live-reload-with-npm-scripts/)
```bash
npm run build && npm run watch
```
4. Application should now be running on port 3000