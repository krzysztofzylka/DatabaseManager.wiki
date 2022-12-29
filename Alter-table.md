# Alter table
## Add column to table [>= 1.0.0]
```php
# connect to database

$updateTable = (new \DatabaseManager\AlterTable())
    ->setName('user') //set table name
    ->addColumn(
        (new DatabaseManager\Column())
            ->setName('permission') //column name
            ->setType(\DatabaseManager\Enum\ColumnType::varchar, 255)
    ); //add custom column
);

$updateTable->execute(); //create table
```
## Extend enum values [>= 1.0.0]
```php
$updateTable = (new \DatabaseManager\AlterTable())
    ->extendEnum(
        'column', //colum name
        'newEnumValue', //extend name value
        true //sort enum, default true
    );
);

$updateTable->execute(); //create table
```