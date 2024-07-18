The package has the following limitations:

## conversion of require to import

### Inaccurate de-structuring

There could be cases of inaccuracy in case of destructuring. 

In particular, it does not check if an es6 module exports a default object or not. Leading to a potential wrong conversion including wrong de-structuring. 

For example:

`const {serial: test} = ava`

should be converted into 

```
// expected conversion
import ava from 'ava'

const {serial: test} = ava
```

while the package converts it to 

```
// wrong conversion
import {serial: test} from 'ava'
```

### Lack of *.js extension

The resulting import statement do not include file extension.

By default, those import will fail, since NodeJS requires the file extensions. 

