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

## Filtering the library by type

```php 
$items = $library->type('article')->all();
$items = $library->type('article')->page($page, $limit);
$count = $library->type('article')->count();
```

## Filtering the library by status

```php 
$items = $library->status('draft')->all();
$items = $library->status('public')->page($page, $limit);
$count = $library->status('private')->count();
```

## Filtering the library by year

```php 
$items = $library->year('2015')->all();
$items = $library->year('2015')->page($page, $limit);
$count = $library->year('2015')->count();
```

## Filtering the library by month

```php 
$items = $library->month('2015-06')->all();
$items = $library->month('2015-06')->page($page, $limit);
$count = $library->month('2015-06')->count();
```

## Filtering the library by day

```php 
$items = $library->day('2015-06-10')->all();
$items = $library->day('2015-06-10')->page($page, $limit);
$count = $library->day('2015-06-10')->count();
```

## Searching the library

```php 
$items = $library->search($query)->all();
$items = $library->search($query)->page($page, $limit);
$count = $library->search($query)->count();
```

## Combining filters

```php 
$items = $library->year('2015')->type('article')->status('public')->search($query)->all();
$items = $library->year('2015')->type('article')->status('public')->search($query)->page($page, $limit);
$count = $library->year('2015')->type('article')->status('public')->search($query)->count();
```


