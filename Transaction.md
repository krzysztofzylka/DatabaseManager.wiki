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

## Begin transaction
```php
$transaction = new \DatabaseManager\Transaction();

$transaction->begin();
```

## Commit transaction
```php
$transaction = new \DatabaseManager\Transaction();

$transaction->commit();
```

## Rollback transaction
```php
$transaction = new \DatabaseManager\Transaction();

$transaction->rollback();
```