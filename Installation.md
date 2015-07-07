To install this package you need:
- Laravel 5+
- PHP 5.5.9+

To install with composer you can run:
```
$ composer require vinceruby/tactician-for-laravel
```

or you can edit your ```composer.json``` with:
```json
"require": {
    "vinceruby/tactician-for-laravel": "0.1.*"
}
```

Once that is finished, you need to add the service provider to your ```providers``` array 
in your ```app.php```:
```php
'VinceRuby\Tactician\TacticianServiceProvider'
```

Run this in the command line:
```bash
$ php artisan vendor:publish
```