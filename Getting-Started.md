# Installation

```
git clone https://github.com/bastianallgeier/library.git
```

# Initializing the library

```php
require('library/bootstrap.php');

$library = new Library(__DIR__ . '/mylibrary');

$item = $library->create('article', array(
  'title' => 'Hello world',
  'text'  => 'Lorem ipsum…'
));

$item->attach('/some/path/photo.jpg');
$item->attach('http://example.com/another-image.jpg');

```