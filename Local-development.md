Запуск приложения! 
### Frontend and backend
  * HTTP/S - запускает бэк и фронт c горячей перезагрузкой страницы 
  * Container (Dockerfile) - запускаете только бэк. Для запуска фронта необходимо запустить `npm run dev` из папки ~TavernHelios\tavernhelios.client
### MenuService 
Сервис для работы с меню CRUD операциями для блюд, столов и расписания 
  * Для работы требуется запустить контейнер с mongoDB, для удобства создан проект MongoMenuService для запуска ПКМ -> Запустить compose
