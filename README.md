
### Задание 1
1.1. Поднимите чистый инстанс MySQL версии 8.0+. Можно использовать локальный сервер или контейнер Docker.

1.2. Создайте учётную запись sys_temp.

1.3. Выполните запрос на получение списка пользователей в базе данных. (скриншот)

1.4. Дайте все права для пользователя sys_temp.

1.5. Выполните запрос на получение списка прав для пользователя sys_temp. (скриншот)

1.6. Переподключитесь к базе данных от имени sys_temp.

Для смены типа аутентификации с sha2 используйте запрос:

ALTER USER 'sys_test'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';

1.6. По ссылке https://downloads.mysql.com/docs/sakila-db.zip скачайте дамп базы данных.

1.7. Восстановите дамп в базу данных.

1.8. При работе в IDE сформируйте ER-диаграмму получившейся базы данных. При работе в командной строке используйте команду для получения всех таблиц базы данных. (скриншот)

#### Решение 1

```
...
....
....
docker run --name mysql-sys-temp -e MYSQL_ROOT_PASSWORD=rootpassword -d f5f171121fa3
docker exec -it mysql-sys-temp mysql -uroot -prootpassword
CREATE USER 'sys_temp'@'%' IDENTIFIED BY 'PassSQL1!';
SELECT user, host FROM mysql.user;
GRANT ALL PRIVILEGES ON *.* TO 'sys_temp'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
SHOW GRANTS FOR 'sys_temp'@'%';
exit;
docker exec -it mysql-sys-temp mysql -usys_temp -p'PassSQL1!'
exit;
wget https://downloads.mysql.com/docs/sakila-db.zip
unzip sakila-db.zip
docker cp sakila-db/sakila-schema.sql mysql-sys-temp:/tmp/
docker cp sakila-db/sakila-data.sql mysql-sys-temp:/tmp/
docker exec -it mysql-sys-temp mysql -usys_temp -p'PassSQL1!'
SOURCE /tmp/sakila-schema.sql;
SOURCE /tmp/sakila-data.sql;
SHOW TABLES FROM sakila;
....
....
```
![1.png](img/1.png)
![1.1.png](img/1.1.png)
![1.2.png](img/1.2.png)
---

### Задание 2
Составьте таблицу, используя любой текстовый редактор или Excel, в которой должно быть два столбца: в первом должны быть названия таблиц восстановленной базы, во втором названия первичных ключей этих таблиц.
#### Решение 2
![2.png](img/2.png)

