# Table
## <p style="text-align:left; margin: 0;">Set table name (for select etc.)<span style="float:right; margin:0;">>= 1.0.0</span></p>

```php
$table = (new Table())->setName('table_name');
```

## <p style="text-align:left; margin: 0;">Get / Set ID<span style="float:right; margin:0;">>= 1.0.0</span></p>

```php
$table = (new Table())->setName('table_name');

$id = $table->getId(); //get id (insert)
$table->setId('int'); //set id (update)
```

# Select

## <p style="text-align:left; margin: 0;">Find<span style="float:right; margin:0;">>= 1.0.0</span></p>
See [Condition](Condition.md)

```php
use DatabaseManager\Condition;

$table = (new Table())->setName('table_name');

$conditions = new Condition(); //conditions not required
$find = $table->find($conditions);

/**
 * example find
 * [
 *   'table_name' => [
 *     'id' => 1,
 *     'name' => 'string'
 *   ]
 * ]
 */
```

## <p style="text-align:left; margin: 0;">Find all<span style="float:right; margin:0;">>= 1.0.0</span></p>
See [Condition](Condition.md)

```php
use DatabaseManager\Condition;

$table = (new Table())->setName('table_name');

$conditions = new Condition(); //conditions not required
$find = $table->findAll($conditions);

/**
 * example findAll
 * [
 *   0 => [
 *     'table_name' => [
 *       'id' => 1,
 *       'name' => 'string'
 *     ]
 *   ]
 * ]
 */
```

## <p style="text-align:left; margin: 0;">Find count<span style="float:right; margin:0;">>= 1.0.0</span></p>
See [Condition](Condition.md)

```php
use DatabaseManager\Condition;

$table = (new Table())->setName('table_name');

$condition = new Condition();
$count = $table->findCount($condition); // int, condition is not required
```

## <p style="text-align:left; margin: 0;">Find isset<span style="float:right; margin:0;">>= 1.0.0</span></p>
See [Condition](Condition.md)

```php
use DatabaseManager\Condition;

$table = (new Table())->setName('table_name');

$condition = (new Condition())->where('login', 'admin'); //isset user in database
$isset = $table->findCount($condition); // bool, condition is not required
```

## <p style="text-align:left; margin: 0;">Insert<span style="float:right; margin:0;">>= 1.0.0</span></p>
See [Condition](Condition.md)

```php
$table = (new Table())->setName('table_name');

$table->insert([
    'column1' => 'value1',
    'column2' => 'value2'
]); //return true or false

$insertId = $table->getId(); //insert ID
```

# Update

## <p style="text-align:left; margin: 0;">Standard<span style="float:right; margin:0;">>= 1.0.0</span></p>

```php
$table = (new Table())->setName('table_name')->setId(1);

$table->update([
    'column1' => 'updated column1',
    'column2' => 'updated column2'
]); //return true or false
```

## <p style="text-align:left; margin: 0;">Single column<span style="float:right; margin:0;">>= 1.0.0</span></p>

```php
$table = (new Table())->setName('table_name')->setId(1);

$table->updateValue('column1', 'new value'); //return bool
```

# <p style="text-align:left; margin: 0;">Delete<span style="float:right; margin:0;">>= 1.0.0</span></p>

```php
$table = (new Table())->setName('table_name');

$table->setId(2)->delete(); // delete item id=2
$table->delete(6); //delete item id=6
```

# <p style="text-align:left; margin: 0;">Get columns list<span style="float:right; margin:0;">>= 1.0.0</span></p>

```php
$columnName = null; //get single column data, default null
$table = (new Table())->setName('table_name')->columnList($columnName);
```
Response value (for MySQL and SQLite): [https://dev.mysql.com/doc/refman/8.0/en/show-columns.html](https://dev.mysql.com/doc/refman/8.0/en/show-columns.html)