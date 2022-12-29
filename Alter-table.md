# Alter table

## <p style="text-align:left; margin: 0;">Add column to table<span style="float:right; margin:0;">>= 1.0.0</span></p>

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

## <p style="text-align:left; margin: 0;">Extend enum values<span style="float:right; margin:0;">>= 1.0.0</span></p>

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