# Column
## Object
```php
$column = new DatabaseManager\Column();
```

## Available methods
| Method                                        | Description                 | Default |
|-----------------------------------------------|-----------------------------|---------|
| setName(string $name)                         | Define column name          |         |
| setAutoincrement(bool $autoincrement)         | Is auto increment attribute | false   |
| setPrimary(bool $primary)                     | Is primary column           | false   |
| setNull(bool $null)                           | Is null available           | true    |
| setDefault(mixed $default)                    | Default value               |         |
| setType(ColumnType $type, mixed $size = null) | Set column type             |         |
| setUnsigned(bool $unsigned)                   | Is unsigned                 | false   |

## Column types
List is available in **ColumnType** enum