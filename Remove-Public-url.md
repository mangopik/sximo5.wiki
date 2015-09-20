From default laravel distribution , to nake script run , we have to access via public 
example : http://mydomain.com/public 

now , how to remove url public from your url ?
###Root domain
if your sximo installation as your primary site , then you just need to put all folder files before **public_html** folder
```
/home/username/sximo_file_folder/
```
Next , copy all your files folder under directory public into public_html  or www
```
/home/username/public_html/
```
###Subdomain
if your installation under root directory then you can create subdomain and arrange your folder path to public
```
/home/username/public_html/sximo/public
```


