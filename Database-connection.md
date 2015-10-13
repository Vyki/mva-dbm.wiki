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

