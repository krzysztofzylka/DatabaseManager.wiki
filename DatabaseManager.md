# Types of databases to which you can connect

* MySQL
* SQLite

# How connect to database

## MySQL [>= 1.0.0]

```php
$databaseConnect = (new \krzysztofzylka\DatabaseManager\DatabaseConnect())
        ->setType(\krzysztofzylka\DatabaseManager\Enum\DatabaseType::mysql) //type as mysql
        ->setDatabaseName('name') //database name
        ->setCharset('utf8') //set database charset (default utf8)
        ->setHost('127.0.0.1') //database host (default 127.0.0.1)
        ->setUsername('username') //database username
        ->setPassword('password') //database password (default '')
        ->setDebug(false); //set debug mode

$databaseManager = new \krzysztofzylka\DatabaseManager\krzysztofzylka\DatabaseManager();
$databaseManager->connect($databaseConnect);
```

## SQLite [>= 1.0.0]

```php
$databaseConnect = (new \krzysztofzylka\DatabaseManager\DatabaseConnect())
        ->setType(\krzysztofzylka\DatabaseManager\Enum\DatabaseType::sqlite) //type as sqlite
        ->setSqlitePath('database.sqlite'); //sqlite path (default database.sqlite)

$databaseManager = new \krzysztofzylka\DatabaseManager\krzysztofzylka\DatabaseManager();
$databaseManager->connect($databaseConnect);
```

## Manual setting of the PDO connection [>= 1.0.2]

*This method require set database type

```php
$connection = new PDO(...);

$databaseConnect = (new \krzysztofzylka\DatabaseManager\DatabaseConnect())
        ->setType(\krzysztofzylka\DatabaseManager\Enum\DatabaseType::mysql) //type
        ->setConnection($connection);

$databaseManager = new \krzysztofzylka\DatabaseManager\krzysztofzylka\DatabaseManager();
$databaseManager->connect($databaseConnect);
```

# SQL Query [>= 1.0.0]

```php
$databaseManager = new \krzysztofzylka\DatabaseManager();

# connect to database

$databaseManager->query('sql');
```