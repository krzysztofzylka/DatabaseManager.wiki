# Condition
## Example condition
```php
use DatabaseManager\Condition;

$condition = (new Condition())
    ->where('user.id', '1');

$condition2 = (new Condition())
    ->where('user.id', '3', '>=');

$conditionNotAllowUser = (new Condition())
    ->orWhere(
        (new Condition())
        ->where(['user.blocked', 0])
        ->where(['user.disabled', 0])
    );
```

## Available method
* Where
* orWhere
* andWhere