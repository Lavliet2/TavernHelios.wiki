
### Изменения:
#### Prod
- После множества манипуляций удалось запустить прод. Теперь конфигурации едины.

#### Local
- Docker-compose теперь запускает все сервисы. Для этого необходимо сначала создать external сеть в Docker: 
  `docker network create --driver bridge --attachable app_network`
- В центральном сервисе для работы через HTTPS нужно изменить IP на `host.docker.internal` в appsettings. он запускается вместе с фронтом автоматически.
- Для работы центрального сервиса в контейнере из Visual Studio, после поднятия контейнера, нужно подключить к внутренней сети приложения из Docker Compose:
  `docker network connect app_network TavernHelios.Server_X` (где TavernHelios.Server_X — имя контейнера, созданного студией).
- Настроено так, что локально:
  - Центральный бэк работает на https://localhost:5555/swagger
  - Фронт работает на https://localhost:8888



### Полный функционал (бэк + фронт) с возможностью доработки:
* Запустите docker-compose up --build -d из корня проекта. Для этого необходимо сначала создать external сеть в Docker: `docker network create --driver bridge --attachable app_network`
* Остановите TavernHelios.Server и tavernhelios.client.
* Запустите TavernHelios.Server через Visual Studio (Container (DockerFile)). После поднятия контейнера, нужно подключить к внутренней сети приложения из Docker Compose: `docker network connect app_network TavernHelios.Server_X` (где TavernHelios.Server_X — имя контейнера, созданного студией).
* В папке ~\tavernhelios.client выполните `npm run dev`. P.S. если проект скачен в первые то необходимо установить пакеты `npm install`
Теперь можно дебажить и бэк, и фронт.

### Запуск только центрального сервиса с фронтом:
* Можно поднять только нужные сервисы, но часть функционала в приложении будет недоступна.

### Гибкая настройка:
* Можно запустить весь docker-compose, а затем остановить ненужные контейнеры.
* Например, если оставить только Mongo и сервис меню, вкладка с меню в приложении будет работать.

##### Центральный бэк работает на https://localhost:5555/swagger
##### Фронт работает на https://localhost:8888