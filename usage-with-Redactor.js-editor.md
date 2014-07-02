When using At.js with Redactor, Redactors initCallback is what you need:

```javascript    
    $('#redactor-item').redactor({

        initCallback: function()
        {
          $(this.$editor).atwho({
              at: "@",
              data: names
          });
        }
    });
```