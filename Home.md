## Trouble Shooting

1. Ownerships

```
mkdir -p /var/www/html/index/ 
chown -R www-data /var/www/html/index/ 
chmod -R 755 /var/www/html/index/ 

mkdir -p /var/www/html/upload/ 
chown -R www-data /var/www/html/upload/ 
chmod -R 755 /var/www/html/upload/ 

mkdir -p /var/www/html/users/ 
chown -R www-data /var/www/html/users/ 
chmod -R 755 /var/www/html/users/ 

mkdir -p /var/www/html/out/ 
chown -R www-data /var/www/html/out/ 
chmod -R 755 /var/www/html/out/ 
```

