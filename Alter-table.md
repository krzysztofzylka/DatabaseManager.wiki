# Alter table
## Add column to table [>= 1.0.0]
```php
# connect to database

$updateTable = (new \krzysztofzylka\DatabaseManager\AlterTable())
    ->setName('user') //set table name
    ->addColumn(
        (new \krzysztofzylka\DatabaseManager\Column())
            ->setName('permission') //column name
            ->setType(\krzysztofzylka\DatabaseManager\Enum\ColumnType::varchar, 255)
    ); //add custom column
);

$updateTable->execute(); //create table
```
## Extend enum values [>= 1.0.0]
```php
$updateTable = (new \krzysztofzylka\DatabaseManager\AlterTable())
    ->extendEnum(
        'column', //colum name
        'newEnumValue', //extend name value
        true //sort enum, default true
    );
);

$updateTable->execute(); //create table
```