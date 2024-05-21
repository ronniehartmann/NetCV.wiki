## Repository
To start developing locally, you can clone this repository using the following url:
```
https://github.com/ronniehartmann/CV.git
```

## Docker Container
Afterwards you need to setup the database. Use this command to create a docker container with the mariadb database:
```
docker run --name ronniecv_dev_mariadb -e MYSQL_ROOT_PASSWORD=ronniecv$ -e MYSQL_DATABASE=ronniecv -p 3306:3306 -d mariadb:10.5.23
```

## Migrations
Finally, you can run the migrations using the command `Update-Database` in the Package Manager Console. Make sure the selected project is "Infrastructure".