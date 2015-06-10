The Library is a searchable, file-based, NoSQLish storage solution written in PHP. It's super easy to setup and use. It's intended for cheap shared hosting, small virtual servers, your NAS or RaspberryPi and similar thingies where a node.js or Rails based solution is too much or simply not installable. 

It can handle a couple thousand entries without any problems. It's perfect for small personal single-user applications: self-hosted publishing solutions, self-hosted photo albums, online diaries, blogs, todo apps — you name it. 

The Library is also a perfect combination of any kind of text-based data combined with attached files. Each stored item can have any number of additional images, documents, videos, etc. attached. 

## Folder structure

The Library stores each item in its own folder. The folder structure follows the creation date of the item:

```
- 2015
-- 06
--- 10
---- 32-char-item-id
----- item.yaml
----- attachment-1.jpg
----- attachment-2.pdf
----- attachment-3.zip
etc. 
```

## SQLite Index

The Library uses a simple SQLite database as a searchable index and builds on the database class of the Kirby toolkit to provide a nice and clean query api. 

The index is stored in the main directory of the library and can be removed at any time. The Library will take care of rebuilding the index once it's gone. The folder structure, attachments and yaml files are always the original data source, which makes this solution very robust. 

## Documentation

- [Getting started](getting-started)
- [Items](items)
- [Creating items](creating-items)
- [Updating items](updating-items)
- [Attaching files](attachments)
- [Deleting items](deleting-items)
