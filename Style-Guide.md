# Challenge Platform Style Guide

We wish to keep this project maintainable and easy to understand for all developers who are familiar with Ruby, JavaScript, Rails, and Angular.  To that end, we have a set of style guidelines which must be adhered to for a successful pull request.

## Global Style and Conventions

 - All code is to be indented **2 spaces**.
 - All strings are to be used through I18n.  Any new strings introduced must live here as well.
 - Do not comment out code.  Code that is not being used or code that is not used now but _might_ be later can be revived through our VCS.

## JavaScript Style and Conventions

 - All Angular code must be wrapped inside of an [IIFE](https://github.com/johnpapa/angular-styleguide/blob/master/a1/README.md#iife).
 - All non-Angular JavaScript which utilizes `$(document).ready()` or a variant thereof must expose hooks which allow the code to be tested.  These hooks must live inside of the `challenge_platform_js` namespace.
  Example:
  ```
  // untestable; avoid
  (function() {
    'use strict';
    $(function() {
      $('[data-popover="true"]').popover();
    });
  })();

  // testable; prefer
  var challenge_platform_js = challenge_platform_js || {};

  (function() {
    'use strict';
    $(function() {
      challenge_platform_js.invokePopover();
    });
    
    challenge_platform_js.invokePopover = function invokePopover() 
      $('[data-popover="true"]').popover();
    }
  })();
  
  ```
 - All JavaScript files must have associated tests with them, where practical.
 - Use single-quotes instead of double-quotes when creating strings.  We reserve double quotes for HTML entities.
 - Use `===` and others like it instead of `==` for comparisons.
 - Discourage the use of IDs to perform jQuery searches.
        
   Example:
   ```
   // avoid
   $('#id').jQueryMethod();

   // prefer
   $('.class-identifier').jQueryMethod();

   // acceptable, but less preferred
   $('[data-method="value"]').jQueryMethod();
   ```

## HTML Style and Conventions

 - All HTML attributes which take a value will use double quotes.

 Example:

    // avoid
    <div class='style1'></div>

    //prefer
    <div class="style1"></div>

## Rails Style and Conventions

 - Follow the guidelines specified by the community-curated [Rails Style Guide](https://github.com/bbatsov/rails-style-guide).

## Sass Style and Conventions

 - Follow the guidelines specified at [sass-guidelin.es](https://sass-guidelin.es/#too-long-didnt-read).  Note that we prefer upper-case hexadecimal to HSL.