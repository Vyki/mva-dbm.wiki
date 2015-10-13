## Create connection instance
```php
$connection = new Mva\Dbm\Connection([
	'driver' => 'Mongo',
	'database' => 'mva_test',
	'client' => new MongoClient()
]);
```

## Connect
```php
$connection->connect();
```

