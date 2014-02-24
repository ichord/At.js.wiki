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

## destroy
destroy it.

#### Parameter
*empty*

#### Example

```javascript
$inputor.atwho('destroy');
```
------

# Just for contentEditable mode

## getInsertedItems

Will return datas which were from `data` setting.

some `at` char is wrong name as a HTML `class` name.  
so it will be batter to set an `alias` name.

#### Parameter
* **key** - [String] - the `at` char or it's `alias`

#### Return
* [Array] - plain objects that were inserted. 

#### Example

```javascript
data = [{a:1},{a:2},{a:3}]
$inputor = $('#inputor').atwho({at: ":", alias: "at-emojis", data: data});
// suppose that we inserted the first two item. {a:1}, {a:2}
items = $inputor.atwho('getInsertedItems', 'at-emojis');
console.log(items);
// items => [{a:1}, {b:2}]
```

## getInsertedIDs
the same as `getInsertedItems` but return ids of items that were inserted.

#### Parameter
* **key** - [String] - the `at` char or it's `alias`

#### Return
* [Array] - IDs of items that were inserted. 

#### Example

```javascript
ids = $inputor.atwho('getInsertedIDs', "at-mentions");
```