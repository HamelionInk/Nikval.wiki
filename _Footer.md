Команды управления Nginx:
* systemctl stop nginx - остановить веб-сервер 
* systemctl start nginx - запустить остановленный веб-сервер 
* systemctl restart nginx - остановить и снова запустить службу 
* systemctl reload nginx - перезагрузка без отключения соединения 
* systemctl disable nginx - отключить автоматический запуск при загрузки сервера 
* systemctl enable nginx - включить автоматический запуск при загрузки сервера

Команды управления Docker:
* docker search <Название образа> - найти образ в Docker Hub
* docker pull <Название образа> - загрузить образ из Docker Hub
* docker images - просмотреть загруженные образы
* docker run -it <Название образа> - запустить контейнер
* docker ps - просмотреть запущенные контейнеры
* docker ps -a - просмотреть активные и неактивные контейнеры
* docker ps -l - просмотреть последний созданный контейнер
* docker start <ID контейнера> - запустить остановленный контейнер
* docker stop <Имя контейнера> - остановить запущенный контейнер
* docker rm <Название контейнера> - удалить контейнер по его названию
* docker login -u <Имя пользователя> - войти в аккаунт Docker Hub
* docker tag <Имя пользователя локально>/ubuntu-nodejs <Имя пользователя Docker Hub>/ubuntu-nodejs - если имя пользователя локально и в Docker Hub отличаются
* docker push <Имя пользователя>/<Название образа> - загрузить в Docker Hub пользователя

Команды управления Docker-compose:
* docker-compose up - запустить описанные контейнеры
* docker-compose down - остановить описанные контейнеры

Команды управления Postgresql:
* systemctl enable postgresql - автоматический запуск postgresql при загрузки системы
* systemctl start postgresql - запустить postgresql

