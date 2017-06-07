## Trouble Shooting

1. www

`sudo -iu www`

2. Ownerships 

Change `demo` to the real name of the system
```
mkdir -p /var/www/html/demo/index/ 
chown -R www-data /var/www/html/demo/index/ 
chmod -R 755 /var/www/html/demo/index/ 

mkdir -p /var/www/html/demo/upload/ 
chown -R www-data /var/www/html/demo/upload/ 
chmod -R 755 /var/www/html/demo/upload/ 

mkdir -p /var/www/html/demo/users/ 
chown -R www-data /var/www/html/demo/users/ 
chmod -R 755 /var/www/html/demo/users/ 

mkdir -p /var/www/html/demo/out/ 
chown -R www-data /var/www/html/demo/out/ 
chmod -R 755 /var/www/html/demo/out/
```

