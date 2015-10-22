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
## Data manipulation
```php
## Inserts new document to the book collection
$connection->query->insert('book', [
	'author' => 'Shakespeare'
	'title' => 'Othello',
	'price%i' => '20', ## %i modifier - saves price as integer
	'tags' => ['tragedy', 'drama']
);
```


