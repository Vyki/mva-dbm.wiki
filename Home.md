# Mva\Dbm - MongoDB Layer for PHP
Mva\Dbm is a library provides a powerful layer for accessing MongoDB easily.

The main features of this library are:
* easier definition of conditions, syntax is closer to SQL frameworks
* data typing of conditions and data to save by modifiers `%i, %s, ...`
* data types of 

## Create connection instance
```php
$connection = new Mva\Dbm\Connection([
	'driver' => 'Mongo',
	'database' => 'mva_test',
	'client' => new MongoClient()
]);
$connection->connect();
```
## Query API
**Select documents**
```php
## Reads all documents from the book collection where price is lower or equal to 20:
$books = $connection->query->select('book', ['title', 'author'], ['price <= %i' => 20]);

## Iterates over all records:
foreach ($result as $book) {
	echo 'title:      ' . $book['title'];
	echo 'written by: ' . $book['author'];
} 

## Fetches single record:
$book1 = $books->fetch();
$book2 = $books->fetch();

## Fetches record pairs ['author' => 'title', ...]:
$pairs = $books->fetchPairs('author', 'title')
```
**Insert new document**
```php
## Inserts new document to the book collection
$book = $connection->query->insert('book', [
	'author' => 'Shakespeare'
	'title' => 'Othello',
	'price%i' => '20', ## %i modifier - price will be saved as integer
	'tags' => ['tragedy', 'drama']
]);
```
**Update existing documents**
```php
## Updates price to 22 where title is Othello
$updated = $connection->query->update('book', ['price' => 22], ['title' => 'Othello']);
```
**Delete existing documents**
```php
$updated = $connection->query->delete('book', ['author' => 'Shakespeare']);
```

## Collection selection
**Select documents**
```php
$books = $connection->selection('book');

foreach ($books as $book) {
	echo 'title:      ' . $book->title;
	echo 'written by: ' . $book->author;
} 

$pairs = $books->where(['price <= %i' => 20])->fetchPairs('title', 'author');
```
**Insert new document**
```php
$books = $connection->selection('book');

$book = $books->insert([
	'author' => 'Shakespeare'
	'title' => 'Othello',
	'price' => 20,
	'tags' => ['tragedy', 'drama']
]);
```
**Update existing documents**
```php
$books = $connection->selection('book');

$books->where(['title' => 'Othello'])->update(['price' => 22]);
```
**Delete existing documents**
```php
$books = $connection->selection('book');

$books->where(['author' => 'Shakespeare'])->delete();
```