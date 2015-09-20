From default laravel distribution , to make script run , you have to access via public 
example : http://mydomain.com/public 

now , how to remove url public from your url ?
###Root domain
if your sximo installation as your primary site , you just need to put all folder files equal with your **public_html** or **www** folder
```
/home/username/sximo_file_folder/
```
Next , copy all your files folder under directory public into public_html  or www
```
/home/username/public_html/
```
or 
```
/home/username/public_html/
```

###Subdomain
if your installation under root directory then you can create subdomain and arrange your folder path to public

example sub domain 
```
http://sximo.mydomain.com
```
Folder location path 
```
/home/username/public_html/sximo/public
```


