## Trouble Shooting

### Steps to create a new instance (assuming that there are already some indexes in the system)

1. login to virlab.eecis.udel.edu

`ssh youreceusername@virlab.eecis.udel.edu`

2. change to user www

`sudo -iu www`

3. go to `/var/www/html`

4. clone a brandnew virlab

`git clone https://github.com/Peilin-Yang/virlab.git`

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

