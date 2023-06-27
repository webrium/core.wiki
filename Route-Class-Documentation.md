
The `Route` class is part of the `Webrium` namespace and is responsible for handling routing in web applications.

## Source Method

```php
Route::source(array $route_file_names): void
```

This method takes an array of route file names and includes them from the `routes` directory. Each route file should contain respective routing code for a specific part of the application.

**Example:**
```php
Route::source(['web.php', 'api.php']);
```
In this example, the `web.php` and `api.php` files will be included from the `routes` directory.

## HTTP Verb Methods

These methods are used to define routes with corresponding HTTP verbs (`GET`, `POST`, `PUT`, `DELETE`). They take the URL path, handler (controller or closure), and optional route name as arguments.

```php
Route::get(string $url, string|callable $handler, string $route_name = ''): void
Route::post(string $url, string|callable $handler, string $route_name = ''): void
Route::put(string $url, string|callable $handler, string $route_name = ''): void
Route::delete(string $url, string|callable $handler, string $route_name = ''): void
```

**Example:**
```php
// route with GET method
Route::get('/users/{id}', function($id){
    // implementation
}, 'user.show');

// route with POST method
Route::post('/users', 'UserController@store');

// route with PUT method
Route::put('/users/{id}', 'UserController@update');

// route with DELETE method
Route::delete('/users/{id}', 'UserController@delete');
```

## Group Method

This method is used to group similar routes together under a common prefix. It takes a prefix string and a callback function as arguments. All routes added inside the callback will have the prefix added to their URL.

```php
Route::group(string $prefix, callable $callback): void
```

**Example:**
```php
Route::group('/admin', function(){
    Route::get('/', 'AdminController@index');
    Route::get('/users', 'AdminController@users');
});
```
All routes inside the `group` will have `/admin` prefixed to their URL.

## getRouteByName Method

This method takes a route name string and returns the URL of the corresponding route. If the route is not found, an error message will be generated.

```php
Route::getRouteByName(string $route_name): string
```

**Example:**
```php
$url = Route::getRouteByName('user.show');
// returns '/users/{id}'
```

## setNotFoundRoutePage Method

This method sets the handler for when a page is not found (404 error). The handler can be a callable function or a string in the format of `ControllerClass->methodName`.

```php
Route::setNotFoundRoutePage(callable|string $handler): void
```

**Example:**
```php
Route::setNotFoundRoutePage(function(){
    echo "404 page not found";
});
```

## runController Method

This method takes a controller handler string and optional parameters, then executes the specified controller method.

```php
Route::runController(string $handler_string, array $params = []): mixed
```

**Example:**
```php
$result = Route::runController('UserController@show', ['id' => 1]);
```

## run Method

This method runs the routing logic by matching the requested URL with defined routes. If a match is found, the corresponding handler is executed. If no match is found, the `pageNotFound` method is called.

```php
Route::run(): void
```