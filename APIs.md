## init
The default API to init this plugin.

#### Parameter

* **options** - [Object] - Settings for At.js

#### Example

```javascript
$('.input').atwho({at: "@", data: []});
// Or you can call it in this way:
$('.input').atwho('init', {at: "@", data: []});
```

## load
You can invoke this method to load `data` when `data` is empty.  
It wouldn't reload data if they are already exists.

#### Parameter
* **flag** - [String] - the `at` char
* **data** - [Array] - data to storage 

#### Example

```javascript
$inputor.atwho('load', '@', [{name: 'one'}, {nick: 'two'}]);
```

## run
Run it!

#### Parameter
*empty*

#### Example

```javascript
$.getJSON(url, params, function(data) {
    $inputor.atwho('load',':', data).atwho('run');
});
```