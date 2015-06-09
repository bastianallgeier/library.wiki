## Updating any data

```php 
$item->update(array(
  'title' => 'New title',
  'text' => 'Lorem ipsum dolor sit amet'
));
```

### Magic Setters

```php 
$item->title = 'New title';
$item->text  = 'Lorem ipsum…';

$item->store();
```

### Set method

```php
$item->set('title', 'New title');
$item->set('text', 'Lorem ipsum…');

$item->store();
```

### Setting multiple values

```php
$item->set(array(
  'title' => 'New title',
  'text' => 'Lorem ipsum dolor sit amet'
));

$item->store();
```

## Modifying the type

```php
$item->type('blogpost');
```

## Modifying the creation date

```php
$item->created('2012-12-12 22:33');
```

## Switching the status

```php
$item->status('public');
```