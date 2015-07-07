####Commands Location - ```command_namespace```
This is where you specify the base namespace of all your command objects.

####Command Handlers Location - ```handler_namespace```
This is where you specify the base namespace of all your command handler objects.

####Command Name Extractor - ```extractor```
This is where you specify the the command name extractor used in the project. This works by default, however if you wish to create your own extractor, it must implement the interface:
```php
'League\Tactician\Handler\CommandNameExtractor\CommandNameExtractor'
```

####Method Name Inflector - ```inflector```
This is where you specify the the method name inflector used in the project. This works by default, however if you wish to create your own inflector, it must implement the interface:
```php
'League\Tactician\Handler\MethodNameInflector\MethodNameInflector'
```

####Handler Locator - ```locator```
This is where you specify the handler locator used in the project. The default for this class was created for this package to utilize Laravel's IoC Container. This works by default, however if you wish to create your own locator, it must implement the interface:
```php
'League\Tactician\Handler\Locator\HandlerLocator'
```

####Middleware - ```middleware```
This is where any additional middleware is to be added to the command bus. The execution of the middleware will happen in the order of the array provided. Any middleware created must implement the interface:
```php
'League\Tactician\Middleware'
```