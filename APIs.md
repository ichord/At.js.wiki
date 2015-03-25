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

## setIframe
To set iframe element which the text field belongs to.

#### Parameter
* **iframe** - [DOM] - iframe element

#### Example

```javascript
$textField.atwho('setIframe', iframe);
$textField.atwho({at: '@', data: ['Peter', 'Anne']});
```

## isSelecting
Check if the dropdown menu is showing, which means there is a suggestions for you.
Examine the example in [`examples/tinyMCE.html`](../../blob/master/examples/tinyMCE.html) to see how to use it.

#### Parameter
*empty*

#### Return

true | false

#### Example

```javascript
$inputor.atwho('isSelecting');
```

## hide
hide the view

#### Parameter
*empty*


#### Example

```javascript
$inputor.atwho('hide');
```

