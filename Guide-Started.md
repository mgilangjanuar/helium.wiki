# Guide Started

### Create Controller

``` 
namespace app\controllers;

class SiteController extends \system\BaseController
{
    ...
}
````

### Create Model

```
namespace app\models;

class Example extends \system\BaseModel
{
    ...
}
```

### Create Model Record

```
namespace app\models;

class Example extends \system\BaseRecord
{
    public function tableName()
    {
        return 'table_name';
    }
    ...
}
```

### Route

```
http://yourproject/controller/action/arguments1/arguments2/...
```

For example if you have controller like this

```
class SiteController extends \system\BaseController
{
    public function actionIndex($name)
    {
        echo "Hello, $name!";
    }    
}
```

You can access it through this link

```
http://yourproject/site/index/john
```

Or you can custom it in config.php (Eg. http://yourproject/home/john)

```
'route' => [
    ...
    'routes' => [
        '/home' => '\app\controllers\SiteController:actionIndex'
    ]
],
```

### GET and POST Request

```
use system\App;

App::$request->post();      // same like --- $_POST
App::$request->get();       // same like --- $_GET
App::$request->get('id');   // same like --- $_GET['id']
```

### Working with URL

```
use system\App;

App::$url->activeUrl();
App::$url->baseUrl();
App::$url->urlTo('/site/index');
App::$url->redirect(['/site/index']);
```

### Render View

```
// in a method action in a controller class
return $this->render('site/index', [
    'data' => 'data1',
    ...
]);
```

### Redirect from Controller

```
return $this->redirect(['/site/index']);
```

### Working with Password

```
use system\App;

echo App::$user->setPassword('yourpassword');    // print hash of 'yourpassword'
App::$user->validatePassword('yourpassword', 'yourhashpassword');   // return boolean
```

### User Authentication

```
use system\App;

App::$user->login($model);  // receive User model subclass of \system\BaseRecord and set session
App::$user->logout();   // clear user session
App::$user->isLoggedIn();   // return boolean
App::$user->identity; // get all attributes of a user has been logged in
```

### Setup Assets

```
// in config.php
...
'assets' => [
    'css' => [
        // all css styles you want
        // 'public/assets/css/style.css',
    ],
    'js' => [
        // all js scripts you want
        // 'public/assets/js/script.js',
    ],
],
...
```

### Generate Random String

Print random string with 10 chars

```
use system\App;

echo App::$helper->generateRandomString(10);
```

### Truncate HTML

Print 20 word from html code

```
use system\App;

$html = ...
echo App::$helper->truncateHtml($html, 20);
```

### Working with Query

```
use system\App;

App::$db->query('INSERT INTO ...')->execute();                  // return last id
App::$db->query('UPDATE ...')->execute();                       // update record(s)
App::$db->query('SELECT * FROM ...')->execute()->fetchAll();    // return array of records
App::$db->query('SELECT * FROM ...')->execute()->fetch();       // return a record
App::$db->query('DELETE FROM ...')->execute();                  // delete record(s)
```
