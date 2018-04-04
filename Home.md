# type2 api

## Checkable
Checkable is an abstract class from which all the other types inherited

### Checkable::optional()
mark data field as optional that mean data value can be a null/undefined
```javascript
const rule = type2.string().optional()

type.check('type2', rule) // ok
type.check(null, rule) // ok
```

### Checkable::when(condition: (root: any, parent: any, self: any) => boolean)
mark data field as conditional that mean only check data value when some conditions are met
```javascript
const rule = {
    age: type2.number()
    job: type2.oneOf(['designer', 'programer']).when(user => user.age >= 18)
}

type.check({ age: 17 }, rule) // ok
type.check({ age: 18, job: 'designer' }, rule) // ok
``` 

## Primitive
type2 can be used to check whether a data value is a primitive value

### type2.string()
data value is a string