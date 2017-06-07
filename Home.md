## Trouble Shooting

### Steps to create a new instance (assuming that there are already some indexes in the system)

1. login to virlab.eecis.udel.edu

`ssh youreceusername@virlab.eecis.udel.edu`

2. change to user www

`sudo -iu www`

3. go to `/var/www/html`

4. clone a brandnew virlab

`git clone https://github.com/Peilin-Yang/virlab.git`

5. change the users group in `conf/conf.php`.

6. create a symbolink for the indexes.

`ln -s /var/www/html/UDEXT17/index /var/www/html/virlab/index`

7. sync users folder.

```
rsync -az /var/www/html/UDSummer17/users/0 /var/www/html/virlab/users/
rsync -az /var/www/html/UDSummer17/users/1 /var/www/html/virlab/users/
```

8. Write permission change.

`chmod -R g+w /var/www/html/virlab`


### Ownerships 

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

