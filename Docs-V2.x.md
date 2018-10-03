## Installation

> npm install file-regex -S

## Usage

Assume the below folder structure:
```
  - test1.txt
  - test2.js
  - test3.ts
  + dir1
    - test1.txt
    - test2.js
  + dir2
    - test1.js
    + dir3
      + dir4
        test1.txt

```


```javascript
  let findFiles = require('file-regex')
  let pattern = 'test.*\.t.*' // Can also be /^test.*\.t.*/


  findFiles(__dirname, pattern, (err, files) => {  
    console.log(files);
  })
  
  ///=> Output
  [{
    dir: CURR_DIR,
    file: "test1.txt"
  }, {
    dir: CURR_DIR,
    file: "test1.ts"
  }]

  OR

  findFiles(__dirname, pattern, true, 2, function(err, files) {
    console.log(files);
  })
  ///=> Output
  [{
    dir: 'CURR_DIR',
    file: "test1.txt"
  }, {
    dir: 'CURR_DIR',
    file: "test1.ts"
  }, { 
    dir: 'CURR_DIR/dir1',
    file: 'test1.txt' 
  }]

```

## Constructor

### **findFiles(path, pattern ,recursive = false, depth = 1, callback)**

**path** *string* - the path in which you want to perform file search  
**pattern** *string|RegExp* - regex pattern to search the files  
**recursive** *boolean* - if true, then a recursive search is performed for the depth mentioned. *default* is false  
**depth** *number* - the recursive depth upto which the file shall be searched.  
**callback(err, files)** *Function* - if recursive is false, then the files array will contain only the string of filenames, else it will contain an array of Objects which would provide information regarding the directory in which the matched file was found.
