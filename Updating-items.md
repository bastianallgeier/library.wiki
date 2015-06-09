## Updating any data

```php 
$item->update(array(
  'text' => 'Lorem ipsum dolor sit amet'
));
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