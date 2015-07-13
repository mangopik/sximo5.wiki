To make Sximo Builder running on your end, you need to make sure your server match with minimum requirment

- Apache, nginx, or another compatible web server.
- PPHP >= 5.5.9 
- OpenSSL PHP Extension
- Mbstring PHP Extension
- Tokenizer PHP Extension
- MySQL Database server
- Module Re_write server
- PHP_CURL Module Enable
- Realtime Internet Connection ( Module Management )

<hr />
**Preparing Installation**

- Download ZIP package and unzip it. 
- In unzipped folder you will find folder directory like bellow. 
  - sximo51
  - database
  - documentation
- Create app directory on your web directory server 
- Simply put all files inside directory sximo51 to your app folder.


**Create new database installation** 

You need to create new database , you can use phpmyadmin or any mysql databse tools such maestro , sqlyog etc

After new database created , now import database/database.sql file into your new database 

**Configuration Installation**

- Open app/config/app.php file using your favorite php editor

  ```
  'url' => 'http://127.0.0.1/myapp/public',
  ```
- Setting Database Info 
  
  Open  .env file using your favorite php editor 
  
   ```
    DB_HOST=localhost
    DB_DATABASE=dbname
    DB_USERNAME=dbuser
    DB_PASSWORD=dbpassword

   ```

- Access your application
  
  Now access your application via your favorite browser<br />
  http://127.0.0.1/myapp/public

  **Default Login** : <br />
  **Email Address** : superadmin@mail.com<br />
  **Password** : password 


- Files Folder permission 
  please make sure to set permission to 0775 at following file and folder

    - app/Http/Controllers/
    - app/Http/Controllers/
    - app/Http/Controllers/
    - setting.php
    - storage/logs/
    - storage/views/
    - storage/views/

<hr />
