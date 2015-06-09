```php
require('library/bootstrap.php');

$library = new Library(__DIR__ . '/library');

$library->create('article', array(
  'title' => 'Hello World',
  'text' => 'Lorem ipsum…'
));

```