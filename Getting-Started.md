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

## Administrator
This web application uses [ASP.NET Core Identity](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/identity?view=aspnetcore-8.0) to authenticate the user. Only one user exists, which is configured in the appsettings. To open the admin panel you can navigate to `/Admin` and enter the following credentials:
```
Username: admin
Password: ronniecv$
```

To update the credentials, you can edit the appsettings.json file. If you wanna update the password, you have to hash it first. This code might help generating a hash for your password:
```
using System;
using Microsoft.AspNetCore.Identity;

public class Program
{
    public static void Main(string[] args)
    {
        var passwordHasher = new PasswordHasher<IdentityUser>();
        var user = new IdentityUser { UserName = "newUsername" };
        string hashedPassword = passwordHasher.HashPassword(user, "newPassword");

        Console.WriteLine($"Hashed Password: {hashedPassword}");
    }
}
```