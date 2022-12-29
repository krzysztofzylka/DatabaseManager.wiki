# <p style="text-align:left; margin: 0;">Condition<span style="float:right; margin:0;">>= 1.0.0</span></p>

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
* <p style="text-align:left; margin: 0;">Where<span style="float:right; margin:0;">>= 1.0.0</span></p>
* <p style="text-align:left; margin: 0;">orWhere<span style="float:right; margin:0;">>= 1.0.0</span></p>
* <p style="text-align:left; margin: 0;">andWhere<span style="float:right; margin:0;">>= 1.0.0</span></p>