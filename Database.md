# Database

## MariaDB/MySQL

For this project we used MariaDB but MariaDB and MySQL both use the MySQL drivers for Go, so really either works here.

Make sure to install [MariaDB](https://mariadb.com).

Create a new database and remember it-we need to use this later.

Setup a new user that isn't the root user with permissions to the database within the mysql cli tool.

Now you are generally setup for the Go portion.

## Go setup

Install [Go](https://go.dev) and [Chi](https://github.com/go-chi/chi) if you haven't.  The following assumes you already have.

We'll start by installing the [GORM](https://gorm.io/index.html) module:

```
go get -u gorm.io/gorm
go get -u gorm.io/driver/mysql
```

Google's sign-in is our main means of logging in.  All we'll do is hold the email and name from this to greet and email users.  We'll create a unique ID for every user using [Google's UUID Module](https://github.com/google/uuid).

```
go get github.com/google/uuid
```

## Data model

### User

![user_model drawio (1)](https://user-images.githubusercontent.com/26986801/155641929-cb233fe9-3176-4488-8189-a44e4bc4703c.png)

The Primary Key being ID and email being a Unique Key so that only one account with that email may exist.

If that user exists, we'll throw an error and carry on.

## Running

This code relies on a .env file loaded at start up.  There are several flags you can set there, one might be to test adding a user to the DB and another might be a test to removing a user.

|flags            |options                  |description                                          |
|-----------------|-------------------------|-----------------------------------------------------|
|TEST_USER_ARV    |add, remove, all, or none|Tests add and/or removal of user                     |
|TEST_USER_ARV_WEB|add, remove, all, or none|Tests add and/or removal of user through a controller|
|MIGRATE          |true or false            |Migrates the database from GORM                      |
