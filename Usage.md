To dispatch commands you need to use the ```VinceRuby\Tactician\DispatchesCommands``` trait with the class you would like to dispatch them from.

DispatchesCommands has three methods that you can use:
+ dispatch
+ dispatchFrom
+ dispatchFromArray

###Dispatch
To use dispatch, all that is needed to to create a new command object and pass it to the dispatch method.
```php
use App\Http\Controllers\Controller;
use VinceRuby\Tactician\DispatchesCommands;
use App\Commands\AddTaskCommand;

class TaskController extends Controller
{
    use DispatchesCommands;
   
    public function store(Request $request)
    {
        $command = new AddTaskCommand($request->get('task'));
        $this->dispatch($command);
    }
}
```

###DispatchFrom
To use dispatchFrom, it accepts a string of the command class name and an object that implements ```ArrayAccess```. It will then marshal all of the input from the request to the correct command construct arguments.
```php
use App\Http\Controllers\Controller;
use VinceRuby\Tactician\DispatchesCommands;
use App\Commands\AddTaskCommand;

class TaskController extends Controller
{
    use DispatchesCommands;
   
    public function store(Request $request)
    {
        $this->dispatchFrom(AddTaskCommand::class, $request);
    }
}
```
DispatchFrom also accepts a third optional argument that is an array. It can pass in other keyed values to add to the command but it will also override any Request values with the same key.
```php
use App\Http\Controllers\Controller;
use VinceRuby\Tactician\DispatchesCommands;
use App\Commands\AddTaskCommand;

class TaskController extends Controller
{
    use DispatchesCommands;
   
    public function update(Request $request, $id)
    {
        $this->dispatchFrom(AddTaskCommand::class, $request, ['id' => $id]);
    }
}
```

###DispatchFromArray
To use dispatchFromArray, it accepts a string of the command class name and an array.
```php
use App\Http\Controllers\Controller;
use VinceRuby\Tactician\DispatchesCommands;
use App\Commands\AddTaskCommand;

class TaskController extends Controller
{
    use DispatchesCommands;
   
    public function store(Request $request)
    {
        $this->dispatchFromArray(AddTaskCommand::class, ['task' => $request->get('task')]);
    }
}
```