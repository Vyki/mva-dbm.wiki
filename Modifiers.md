# Modifiers

Mva\Dbm library defines following modifiers for data typing:

| Modifier | MongoDB type|
|---|---|
| %s  | string  |
| %i  | integer |
| %f  | float   |
| %b  | bool    |
| %dt | MongoDate |
| %ts | MongoTimestamp |
| %re | MongoRegex |
| %oid | MongoId |

## Modifiers in conditions
```php
$offers = $connection->query->select('offer', ['id', 'dealer'], [
	'type = %s' => 'car',
	'price > %f' => '4500', 
	'rank IN %i[]' => ['1', 12.4, '26.3']
]);
## condition is translated to:
$cond = ['$and' => [
		'type' => 'car', 
		'price' => ['$gt' => 4500.0], 
		'rank' => ['$in' => [1, 12, 26]
	]
];
```
## Modifiers in data manipulation
```php
$offer = $connection->query->insert('offer', [
	'type' => 'car', 
	'price%f' => '4500', ## save as float
	'rank%i' => 12.6, ## save as int
	'dealer' => 'ABC Auto ltd',
	'inserted%ts' => new DateTime('2000-01-01 01:02:03'), ## save as timestamp
	'places%i[]' => ['11.2', 22, 34.6] ## save array of ints
]);

## saved record in $offer looks like:
[
	'_id' => new MongoId(/*unique ID of inserted document*/)
	'type' => 'car', 
	'price' => 4500.0,
	'rank' => 12
	'dealer' => 'ABC Auto ltd',
	'inserted' => new MongoTimestamp('946684923'), ## timestamp of 2000-01-01 01:02:03
	'places' => [11, 22, 34]
]
```

