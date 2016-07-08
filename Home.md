# Using `lockscreen()` with ES5
When you reading this you maybe want use `lockscreen()` in your ES5 Code.
It's no big deal - just check this out:

```javascript
// Load script, the `default` is important
var lockscreen = require('lockscreen').default;

// just lock the screen
lockscreen();

// callback, good to catch errors - maybe you need the stdout - so the callback also passes this
lockscreen(function(err, stdout) {
  if(err) {
    console.log('there was some error', err);
  }
});

// custom command for custom OS
lockscreen(function(){}, {
  myCoolOS: 'the command which will be executed when "process.platform" is "myCoolOS"'
})
```