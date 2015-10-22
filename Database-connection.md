## Create connection instance
You can use MongoClient instance:
```php
$connection = new Mva\Dbm\Connection([
	'driver' => 'Mongo',
	'database' => 'mva_test',
	'client' => new MongoClient()
]);
```
or specify connection options:
```php
$connection = new Mva\Dbm\Connection([
	'driver' => 'Mongo',
	'user' => 'test',
	'password' => 'testpass',
	'server' => 'localhost',
	'port' => 27017,
	'database' => 'mva_test'
]);
```
```php
$connection->connect();
```
## Queries
This example reads records from the book collection where price is lower or equal to 20.
```php
$books = $connection->query->select('book', ['title', 'author'], ['price <= %i' => 20]);

## iterate over all records
foreach ($result as $book) {
	echo 'title:      ' . $book['title'];
	echo 'written by: ' . $book['author'];
} 

## fetch single record ['author' => 'title', ...]
$first = $books->fetch();
$second = $books->fetch();

## fetch record pairs
$pairs = $books->fetchPairs('author', 'title')
```


