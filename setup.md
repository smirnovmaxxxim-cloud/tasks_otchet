# Локальный стенд Kanboard

1. Скачайте Kanboard 1.2.58 с https://kanboard.org/releases.html. Распакуйте в каталог kanboard-1.2.58.
2. Загрузите PHP для Windows x64 NTS с https://windows.php.net/download/. Распакуйте в каталог php и проверьте `php.exe -v`.
3. Создайте соседний доступный для записи каталог kan-data с подпапкой sessions. Добавьте в config.php приложения строки:

```php
<?php
define('DATA_DIR', dirname(__DIR__) . '/kan-data');
define('ENABLE_URL_REWRITE', false);
define('SESSION_HANDLER', 'files');
ini_set('session.save_path', DATA_DIR . '/sessions');
```

4. Запустите PowerShell в каталоге, содержащем php и kanboard-1.2.58:

```powershell
$ext = (Resolve-Path .\php\ext).Path
.\php\php.exe -d "extension_dir=$ext" -d extension=pdo_sqlite -d extension=mbstring -d extension=gd -d extension=openssl -d display_errors=0 -d log_errors=1 -S 127.0.0.1:8124 -t .\kanboard-1.2.58
```

5. Откройте http://127.0.0.1:8124/. Войдите согласно официальной инструкции, смените начальный пароль, создайте проект и сохраните стандартные колонки.
6. Для копии остановите PHP, скопируйте kan-data и сохраните сведения о версиях. Проверяйте восстановление в отдельном каталоге.

Источник: https://docs.kanboard.org/v1/admin/installation/
