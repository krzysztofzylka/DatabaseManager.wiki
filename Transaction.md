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

## <p style="text-align:left; margin: 0;">Begin transaction<span style="float:right; margin:0;">>= 1.0.0</span></p>

```php
$transaction = new \DatabaseManager\Transaction();

$transaction->begin();
```

## <p style="text-align:left; margin: 0;">Commit transaction<span style="float:right; margin:0;">>= 1.0.0</span></p>

```php
$transaction = new \DatabaseManager\Transaction();

$transaction->commit();
```

## <p style="text-align:left; margin: 0;">Rollback transaction<span style="float:right; margin:0;">>= 1.0.0</span></p>

```php
$transaction = new \DatabaseManager\Transaction();

$transaction->rollback();
```