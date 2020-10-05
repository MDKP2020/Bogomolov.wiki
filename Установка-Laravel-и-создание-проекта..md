## Скачиваем PHP.

[PHP for Windows.](https://windows.php.net/download#php-7.4)

### Скачиваем версию, указанную на скриншоте.
![PHP for Windows](https://i.ibb.co/dbM5k9K/php-screenshot.png|width=100)

### После того, как скачали архив с PHP, следует распаковать его содержимое в любую удобную вам папку. Для удобства распакуем в 'C:\php\'.

### Вот так выглядит папка с PHP:

![PHP folder](https://i.ibb.co/ZLXLrVZ/php-place.jpg)

### После распаковки нужно прописать путь к папке с PHP в PATH.

### Открываем свойства системы.

![Open system properties](https://i.ibb.co/wMqP4d6/Screenshot-5.png)

### Переходим в пункт "Дополнительные параметры системы".

![System properties](https://i.ibb.co/3pxxcJ3/Screenshot-1.png)

### Нажимаем на кнопку "Переменные среды..."

![Additional system properties](https://i.ibb.co/5v5SqZ9/Screenshot-2.png)

### Под списком "Системные переменные" нажимаем на "Создать..."

![Environment variables](https://i.ibb.co/Jpb1jF5/Screenshot-3.png)

### Пишем имя для переменной и путь к папке, где лежат файлы PHP. В нашем случае это 'C:\php'.

![Add environment variable](https://i.ibb.co/gW8q2sD/Screenshot-4.png)

## Скачиваем программу для написания кода. В нашем случае это PhpStorm.

[PhpStorm for Windows](https://www.jetbrains.com/ru-ru/phpstorm/download/#section=windows)

## Скачиваем Composer для создания Laravel-проекта и установки зависимостей.

[Composer](https://getcomposer.org/Composer-Setup.exe)

## Создаем проект в PhpStorm.

![Create Project Pic 1](https://i.ibb.co/hDH2GRx/create-project1.jpg)

![Create Project pic 2](https://i.ibb.co/pxmcDPm/create-project2.jpg)

### Устанавливаем Laravel через Composer.
### После установки Composer нужно выполнить установку Laravel. Для этого зайдите в проект и откройте терминал. В терминале пропишите команду:
`php composer.phar global require laravel/installer`
<br/>

_Эта команда позволит установить Laravel глобально в систему. Выполните её лишь один раз и при создании будущих проектов игнорируйте данную команду, не устанавливая Laravel повторно._

### Далее необходимо установить Laravel локально внутрь какого-либо проекта. Для этого в терминале пропишите команду:
`php composer.phar create-project --prefer-dist laravel/laravel APP_NAME`
<br/>

_Здесь APP_NAME это название вашего будущего проекта. (В нашем случае на месте APP_NAME будет Laravel)_

### После установки Laravel будет добавлен к вам в проект и вы уже сможете им пользоваться.







