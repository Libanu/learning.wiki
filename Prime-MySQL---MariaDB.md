TO create a new user and make adminer happy 

Ofc type those two block INSIDE the prompt of mariadb !!!

`CREATE USER 'libano'@'127.0.0.1' IDENTIFIED BY 'libano';`

`GRANT ALL PRIVILEGES ON *.* TO 'libano'@'127.0.0.1'  WITH GRANT OPTION;`

`flush privileges;`

OFC you will always have some program using the unix socket so do also

`CREATE USER 'libano'@'localhost' IDENTIFIED BY 'libano';`

`GRANT ALL PRIVILEGES ON *.* TO 'libano'@'localhost'  WITH GRANT OPTION;`

`flush privileges;`