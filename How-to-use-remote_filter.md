### Normal Usage

If `remote_filter` be set as a function, At.js will invoke it **if local filter can not find any data**
so, At.js will always invoke `remote_filter` with `matched string` and then you can use it to fetch data from
server by the `matched string`:

```javascript
$('#inputor').atwho({
  at: "@",
  callbacks: {
    /*
     It function is given, At.js will invoke it if local filter can not find any data
     @param query [String] matched query
     @param callback [Function] callback to render page.
    */
    remote_filter: function(query, callback) {
      $.getJSON("/users.json", {q: query}, function(data) {
        callback(data.usernames)
      });
    }
  }
});
```

### Caching example

Here is an example how I implement caching with this plugin. Hope its useful for folks here... 

```javascript
    var cachequeryMentions = [], itemsMentions,
    searchmentions = $('textarea').atwho({
        at: "@",
        callbacks: {
                remote_filter: function (query, render_view) {
                    var thisVal = query,
                    self = $(this);
                    if( !self.data('active') && thisVal.length >= 2 ){
                        self.data('active', true);                            
                        itemsMentions = cachequeryMentions[thisVal]
                        if(typeof itemsMentions == "object"){
                            render_view(itemsMentions);
                        }else
                        {                            
                            if (self.xhr) {
                                self.xhr.abort();
                            }
                            self.xhr = $.getJSON("/getmentions",{
                                term: thisVal
                            }, function(data) {
                                cachequeryMentions[thisVal] = data
                                render_view(data);
                            });
                        }                            
                        self.data('active', false);                            
                    }                    
                }
            }
        });
    });
```
Hope it helps!