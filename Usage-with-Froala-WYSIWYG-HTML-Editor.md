### Froala WYSIWYG HTML Editor V2

You can download Froala Editor from their [official website](https://www.froala.com/wysiwyg-editor).

### Javascript

```javascript
// Define data source for At.JS.
var datasource = ["Jacob", "Isabella", "Ethan", "Emma", "Michael", "Olivia" ];

// Build data to be used in At.JS config.
var names = $.map(datasource, function (value, i) {
  return {
    'id': i, 'name': value, 'email': value + "@email.com"
  };
});

// At.JS config.
var config = {
  at: ``"@",
  data: names,
  displayTpl: '<li>${name} <small>${email}</small></li>',
  limit: 200
}

// Init Editor.
$('#editor')
  .on('froalaEditor.initialized', function (e, editor) {
    // Add At.JS
    editor.$el
      .atwho(config)
      .on('inserted.atwho', function () {
        editor.$el.find('.atwho-inserted').removeAttr('contenteditable');
      })

    editor.events.on('keydown', function (e) {
      if (e.which == $.FroalaEditor.KEYCODE.ENTER && editor.$el.atwho('isSelecting')) {
        return false;
      }
    }, true);
  })
  .froalaEditor()
```

### Live example
Live demo: https://www.froala.com/wysiwyg-editor/docs/examples/at-js.