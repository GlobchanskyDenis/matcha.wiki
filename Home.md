# Matcha wiki!

## Что такое Matcha?

Matcha это учебный проект - соц сеть, сайт знакомств. Функционал - регистрация пользователей, их общение, лайки, коментарии, возможность поиска друг друга по заданным критериям, возможность поиска по геолокации.

## Как пользоваться?

Я реализовывал бэкенд часть проекта. Для запуска нужно установить golang компилятор, установить для него драйвер базы данных postgreSQL.

* `sudo apt-get install golang-src`
* `sudo apt-get install golang-go`
* `go get github.com/lib/pq`
* `go get github.com/gorilla/websocket`

Установить сервер базы данных postgreSQL.

* `sudo apt-get install postgresql`
* `sudo apt-get install php7.4-pgsql` (для работы с php нужно установить)
