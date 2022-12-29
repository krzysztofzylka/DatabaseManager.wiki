# Types of databases to which you can connect

* MySQL
* SQLite

# How connect to database

## <p style="text-align:left; margin: 0;">MySQL<span style="float:right; margin:0;">>= 1.0.0</span></p>

```php
$databaseConnect = (new \DatabaseManager\DatabaseConnect())
        ->setType(\DatabaseManager\Enum\DatabaseType::mysql) //type as mysql
        ->setDatabaseName('name') //database name
        ->setCharset('utf8') //set database charset (default utf8)
        ->setHost('127.0.0.1') //database host (default 127.0.0.1)
        ->setUsername('username') //database username
        ->setPassword('password') //database password (default '')
        ->setDebug(false); //set debug mode

$databaseManager = new \DatabaseManager\DatabaseManager();
$databaseManager->connect($databaseConnect);
```

## <p style="text-align:left; margin: 0;">SQLite<span style="float:right; margin:0;">>= 1.0.0</span></p>

```php
$databaseConnect = (new \DatabaseManager\DatabaseConnect())
        ->setType(\DatabaseManager\Enum\DatabaseType::sqlite) //type as sqlite
        ->setSqlitePath('database.sqlite'); //sqlite path (default database.sqlite)

$databaseManager = new \DatabaseManager\DatabaseManager();
$databaseManager->connect($databaseConnect);
```

## <p style="text-align:left; margin: 0;">Manual setting of the PDO connection<span style="float:right; margin:0;">>= 1.0.2</span></p>

*This method require set database type

```php
$connection = new PDO(...);

$databaseConnect = (new \DatabaseManager\DatabaseConnect())
        ->setType(\DatabaseManager\Enum\DatabaseType::mysql) //type
        ->setConnection($connection);

$databaseManager = new \DatabaseManager\DatabaseManager();
$databaseManager->connect($databaseConnect);
```

# <p style="text-align:left; margin: 0;">SQL Query<span style="float:right; margin:0;">>= 1.0.0</span></p>

```php
$databaseManager = new DatabaseManager();

# connect to database

$databaseManager->query('sql');
```