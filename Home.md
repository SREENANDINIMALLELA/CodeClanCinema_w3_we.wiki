Welcome to the CodeClanCinema_w3_we wiki!
firstly created the design and setup my local environment
created local db and ran the code clan_cinema.sql to create the database 

### createdb clan_cinema.sql### 
### psql -f codeclan_cinema -f db/codeclan_cinema.sql ### 
this command is used in the terminal to connect db first and given the path to create tables by using the  codeclan_cinema.sql

## challenging part of it is 
writing the sql queries by using group by in one of the methods like busy_screening_hours 
I was trying to use group by but I didn't used the aggregate function which is big trash so we need to use 
GROUP BY statement used with aggregate functions (COUNT, MAX, MIN, SUM, AVG)
