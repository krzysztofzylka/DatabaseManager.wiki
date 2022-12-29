# <p style="text-align:left; margin: 0;">Column<span style="float:right; margin:0;">>= 1.0.0</span></p>
## Object
```php
$column = new DatabaseManager\Column();
```

## Available methods
| Method                                        | Description                 | Default | Version   |
|-----------------------------------------------|-----------------------------|---------|-----------|
| setName(string $name)                         | Define column name          |         | \>= 1.0.0 |
| setAutoincrement(bool $autoincrement)         | Is auto increment attribute | false   | \>= 1.0.0 |
| setPrimary(bool $primary)                     | Is primary column           | false   | \>= 1.0.0 |
| setNull(bool $null)                           | Is null available           | true    | \>= 1.0.0 |
| setDefault(mixed $default)                    | Default value               |         | \>= 1.0.0 |
| setType(ColumnType $type, mixed $size = null) | Set column type             |         | \>= 1.0.0 |
| setUnsigned(bool $unsigned)                   | Is unsigned                 | false   | \>= 1.0.0 |

## Column types
List is available in **ColumnType** enum