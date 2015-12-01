# Querying Conditions

# Modifiers

Mva\Dbm library defines following operators which are translated to standard MongoDB operators:

| Comparison operators | Mongo operator |
|---|---|
| =  | $eq  |
| >  | $gt  |
| <  | $lt |
| >=  | $gte  |
| <=  | $lte |
| !=  | $ne   |
| <>  | $ne    |
| LIKE | MongoRegex |
| IN | $in |
| NOT_IN | $nin |