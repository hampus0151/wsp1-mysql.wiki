Welcome to the wsp1-mysql wiki!

## Starta server

kör igång ubuntu 
kör


##wsp1-mysql
Intro till MYSQL

Starta server




## MYSQL
För att starta mysql

    sudo mysql -u root
ev

    sudo service mysql restart

Ifall apache2 inte fungerar

    sudo apt service apache2 restart
    
För att skapa ny användare

    GRANT ALL PRIVILEGES ON *.* TO 'username'@'localhost' IDENTIFIED BY 'password';

##kommandon

För att skapa ny databas¨

    create database "database name";

För att visa databaser

    show databases;


    id int unsigned auto-increment primary

    create table test (id int unsigned auto_increment, primary key (id)) engine=innodb;

    show tables;

    alter table "table name" add body varchar(255) not null;

   +-------+------------------+------+-----+---------+----------------+
   | Field | Type             | Null | Key | Default | Extra          |
   +-------+------------------+------+-----+---------+----------------+
   | id    | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
   | body  | varchar(255)     | NO   |     | NULL    |                |
   +-------+------------------+------+-----+---------+----------------+

    insert into "table name" (body) values ("jag hoppas att det funkar");

    select * from "table name";
    
    use "database name";

    create table "table name";

    create table "table name" (id int unsigned auto_increment, body varchar(140) not null, primary key(id)) engine=innodb;

    describe "table name";
  
    alter table "table name" add created_at timestamp NULL, add updated_at timestamp NULL;

    alter table "table name" add author varchar(100) not null;

    insert into "table name" (body, created_at, author) values ("hello world", now(), now(), 
    "hampus");

    select * from "table name";





