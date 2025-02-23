### v2.1.0
#### Frontend:
- В меню добавлена кнопка "Скачать отчёт" на выбранный день.

#### Backend: 
- Создана библиотека TavernHelios.Utils(PdfReportGenerator и т.д.) в папке Common для универсальной выгрузки PDF (и заложена логика для других форматов но без реализации). 
- В BFF создан внутренний сервис ReservationExportService для сбора данных по HTTP у контроллеров Reservation(Lunch) и Menu 
- В ReservationContrller(BFF)  добавлены два Get запрос на выгрузку отчёта в PDF