Welcome to the wsp1-mysql wiki!

## Starta server

kör igång ubuntu 
kör
   sudo apt service mysql restart
   sudo apr service apache2 restart

Om apache2 bråkar pga. port 80. Starta services / tjänster i Windows. Stoppa branchcache och starta om apache2

wsp1-mysql
Intro till MYSQL

Starta server
Kör igång Ubuntu(kör du redan linux så...)

kör

sudo service mysql restart
sudo service apache2 restart
Om apache2 bråkar pga. port 80. Starta services / tjänster i Windows. Stoppa branchcache och starta om apache2

MYSQL
setup Kör

sudo mysql -u root

#kommandon
    sudo service restart

    grandt all privlegaes

    create database ...;

    show databases;
//Då borde nya databasen komma upp.

    id int unsigned auto-increment primary

    create table test (id int unsigned auto_increment, primary key (id)) engine=innodb;
//lägger till en table i test

    show tables;

    alter table test add body varchar(255) not null;

    describe test;
//det visar vad som är i test
   +-------+------------------+------+-----+---------+----------------+
   | Field | Type             | Null | Key | Default | Extra          |
   +-------+------------------+------+-----+---------+----------------+
   | id    | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
   | body  | varchar(255)     | NO   |     | NULL    |                |
   +-------+------------------+------+-----+---------+----------------+

    insert into test (body) values ("jag hoppas att det funkar");

    select * from test;
    
    use sqlinfo;

    create table tweet;

    create table tweet (id int unsigned auto_increment, body varchar(140) not null, primary key(id)) engine=innodb;

    describe tweet;
  
    alter table tweet add created_at timestamp NULL, add updated_at timestamp NULL;

    alter table tweet add author varchar(100) not null;

    insert into tweet (body, created_at, author) values ("hello world", now(), now(), 
    "hampus");

    select * from tweet;





