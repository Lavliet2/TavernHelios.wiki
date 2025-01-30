### Frontend and backend
  * HTTP/S - запускает бэк и фронт c горячей перезагрузкой страницы 
  * Container (Dockerfile) - запускаете только бэк. Для запуска фронта необходимо запустить `npm run dev` из папки ~TavernHelios\tavernhelios.client
      Если присутствуют проблемы с доступом к API проверьте файл vite.config.ts там прописаны коннекты 
### MenuService 
Сервис для работы с меню CRUD операциями для блюд, столов и расписания 
  * Для работы требуется запустить контейнер с mongoDB, для удобства создан проект MongoMenuService для запуска ПКМ -> Запустить compose
  * Если требуется работающий сервис для других API то запустите контейнеры через docker-compose ~TavernHelios\MenuService\MenuServiceServer `docker compose up --build`