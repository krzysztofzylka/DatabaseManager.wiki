# Transaction
## Example
```php
$transaction = new \DatabaseManager\Transaction();

$transaction->begin();

try {
    #sql
    
    $transaction->commit();
} catch (Exception) {
    $transaction->rollback();
}
```

## Begin transaction [>= 1.0.0]

```php
$transaction = new \DatabaseManager\Transaction();

$transaction->begin();
```

## Commit transaction [>= 1.0.0]

```php
$transaction = new \DatabaseManager\Transaction();

$transaction->commit();
```

## Rollback transaction [>= 1.0.0]

```php
$transaction = new \DatabaseManager\Transaction();

$transaction->rollback();
```