To install this package you need:
- Laravel 5+
- PHP 5.5.9+

To install with composer you can run:
```
$ composer require gearhub/tactician-for-laravel
```

or you can edit your ```composer.json``` with:
```json
"require": {
    "gearhub/tactician-for-laravel": "^1.0.0"
}
```

Once that is finished, you need to add the service provider to your ```providers``` array 
in your ```app.php```:
```php
'GearHub\Tactician\TacticianServiceProvider'
```

Run this in the command line:
```bash
$ php artisan vendor:publish
```