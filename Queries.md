## Finding a single item by id

```php
$item = $library->find('ekM9AZMIWbkm48hlpRCJO52FVCQSkClL');
```

## All items from the library

```php
$items = $library->all();
```

## Pagination

```php
$items = $library->page($page, $limit);
```

## Counting all items

```php 
$count = $library->count();
```

## Filter the library by type

```php 
$items = $library->type('article')->all();
$items = $library->type('article')->page($page, $limit);
$items = $library->type('article')->count();
```

## Filter the library by status

```php 
$items = $library->status('draft')->all();
$items = $library->status('public')->page($page, $limit);
$items = $library->status('private')->count();
```