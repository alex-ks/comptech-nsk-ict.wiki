# 0. Ликбез

## Коротко о HTTP и REST
https://habrahabr.ru/post/50147/

## Ликбез по Git

https://proglib.io/p/git-for-half-an-hour/

Небольшие комментарии для прочитавших: 
- Для работы с нашим репозиторием его нужно склонировать (Удалённые репозитории -> п.3)
- То, что в статье называется подготовкой файлов, имеет вполне устоявшийся термин - индексирование, или добавление в индекс

## Unit-тесты

- [Большая статья про мотивацию unit-тестирования](https://habrahabr.ru/post/169381/) (для сильных духом)
- [Getting started по xUnit](http://xunit.github.io/docs/getting-started-dotnet-core.html)

[Проект с unit-тестами](https://github.com/alex-ks/comptech-nsk-ict/tree/master/CompTech.Ict/test/CompTech.Ict.ExecutorTest) в репозитории уже настроен на использование xUnit.

## Всё остальное

Все другие непонятные слова из текста ниже - обязательно гуглить!

# 1. Установка .NET Core

Для Windows желательно установить Visual Studio 2017 (Community) и .NET Core SDK. Для Linux - только SDK, редактирование кода - в любом текстовом редакторе (рекомендуется [Visual Studio Code](https://code.visualstudio.com/)).

Установка .NET Core достаточно подробно расписана как для [Windows](https://www.microsoft.com/net/learn/get-started/windows), так и для [Linux](https://www.microsoft.com/net/learn/get-started/linuxubuntu) на сайте Microsoft.

# 2. Установка REST-клиента

Для тестирования сервиса пригодится приложение, способное отправлять HTTP-запросы. Для Chrome есть приложение [Postman](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop), для Firefox - расширение [HttpRequester](https://addons.mozilla.org/ru/firefox/addon/httprequester/), но можно пользоваться любым инструментом.

# 3. Сборка и запуск sample

## Сборка и запуск из командной строки

```bash
cd CompTech.Ict/src/CompTech.Ict.Sample      # go to project directory
dotnet run                                   # build and run sample
```

## Сборка и запуск в Visual Studio

При открытии решения в Visual Studio восстановление зависимостей будет произведено автоматически.
Для сборки проекта используйте `Ctrl+Shift+B`.

Для запуска есть две опции: с помощью IIS Express (встроен в Visual Studio) в качестве сервера, и непосредственно сам сервис (приложения ASP.NET Core являются self-hosted и содержат в себе сервер Kestrel).

## Проверка работоспособности

### Добавление значения

С помощью ранее установленного REST-клиента отправьте POST-запрос на адрес `http://localhost:5000/api/values` (при запуске из Visual Studio порт может быть другим) со следующим телом:

```HTTP
POST /api/values HTTP/1.1
Content-Type: application/json

"Hello, world!"
```

В случае ответа `200 ОК` строка успешно добавлена в базу данных, а в теле ответа содержится её id. Иначе - читайте сообщение об ошибке.

### Получение значений

Для получения всех значений отправьте следующий запрос:

```HTTP
GET /api/values HTTP/1.1
Host: localhost:5000
```

Ответ будет содержать все имеющиеся в базе строки. Для получения строки с id = 1 выполните следующий запрос:

```HTTP
GET /api/values/1 HTTP/1.1
Host: localhost:5000
```

### Обновление значения

Для изменения уже сохранённой строки с id = 1 на новую (например, на `"Hello, .Net Core!"`) введите следующий запрос:

```HTTP
PUT /api/values/1 HTTP/1.1
Content-Type: application/json

"Hello, .Net Core!"
```

### Удаление значения

Для удаления существующего значения (опять же, с id = 1) отправьте следующий запрос:

```HTTP
DELETE /api/values/1 HTTP/1.1
Host: localhost:5000
```

# 4. Структура Sample

Какой код стоит посмотреть (и почитать про его содержимое):
* [`Controllers/ValueController.cs`](https://github.com/alex-ks/comptech-nsk-ict/blob/master/CompTech.Ict/src/CompTech.Ict.Sample/Controllers/ValuesController.cs) - контроллер ASP.NET Core, который непосредственно реализует все вышеприведённые методы
* [`Data/ApplicationContext.cs`](https://github.com/alex-ks/comptech-nsk-ict/blob/master/CompTech.Ict/src/CompTech.Ict.Sample/Data/ApplicationContext.cs) - класс для доступа к базе данных (в примере база данных содержится в памяти) фреймворка EntityFramework Core
* [`Models/ValueModel.cs`](https://github.com/alex-ks/comptech-nsk-ict/blob/master/CompTech.Ict/src/CompTech.Ict.Sample/Models/ValueModel.cs) - класс, который представляет запись строки таблицы базы данных
* [`Startup.cs`](https://github.com/alex-ks/comptech-nsk-ict/blob/master/CompTech.Ict/src/CompTech.Ict.Sample/Startup.cs) - содержит различные настройки веб-сервиса. В частности, там настраивается Dependency Injection (который, к примеру, подставляет экземпляр класса ApplicationContext в конструктор контроллера)

# 5. Ссылки по ASP.NET Core

[Building your first ASP.NET Core MVC app with Visual Studio](https://docs.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/)

[Handling requests with controllers in ASP.NET MVC Core](https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/actions)

[Dependency injection into controllers](https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/dependency-injection)

[ASP.NET Core class reference](https://docs.microsoft.com/en-us/aspnet/core/api/)
