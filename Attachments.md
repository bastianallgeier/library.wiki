## Attaching a file via URL

```php
$item->attach('http://example.com/image.jpg');
```

## Attaching a file from the file system

```php
$item->attach('/some/path/image.jpg');
```

## Setting a custom filename

```php
$item->attach('/some/path/image.jpg', 'myimage.jpg');
```

## Deleting an attachment

```php
$item->detach('myimage.jpg);
```