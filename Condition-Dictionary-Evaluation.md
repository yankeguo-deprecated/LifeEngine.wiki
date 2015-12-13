`Condition Dictionary` is a Dictionary can be evaluated into `true` or `false` result. If you are familiar with `AWS S3 Bucket Policy`, you know exactly what I'm talking about.

## Combination Operator

Combination Operators can combine multiple Condition Dictionary together, basically `and` and `or` operator.

Combination Operators cannot exist with any other operators, even combination operators.

* `And`

return true only if all sub conditions returns true.

```javascript
{
  "And":[
     {
        // Other condition dictionaries
     }
  ]
}
```

* `Or`

return true if any sub conditions returns true.

```javascript
{
  "Or":[
     {
        // Other condition dictionaries
     }
  ]
}
```

* `Not`

```javascript
{
  "Not":{
      // Other condition dictionary
  }
}
```

## Common Operator

* StringEquals:
* StringEqualsIgnoreCase:
* StringNotEquals:
* StringNotEqualsIgnoreCase:
* StringMatches:
* StringNotMatches:
* NumberEquals:
* NumberNotEquals:
* NumberGreaterThan:
* NumberGreaterThanEquals:
* NumberLessThan:
* NumberLessThanEquals:
* Boolean:
* Null:
