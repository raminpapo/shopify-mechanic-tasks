# online_store_javascript.js.liquid

## File Metadata

- **Path**: `docs/tag-orders-by-locksmith-secret-link/online_store_javascript.js.liquid`
- **Type**: Liquid Template
- **Size**: 1515 bytes (46 lines, ~144 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
// https://gist.github.com/bronson/6707533
var cookie = function(name, value, ms) {
    if(arguments.length < 2) {
        // read cookie
        var cookies = document.cookie.split(';')
        for(var i=0; i < cookies.length; i++) {
            var c = cookies[i].replace(/^\s+/, '')
            if(c.indexOf(name+'=') == 0) {
                return decodeURIComponent(c.substring(name.length+1).split('+').join(' '))    
            }
        }
        return null
    }

    // write cookie
    var date = new Date()
    date.setTime(date.getTime()+ms)
    document.cookie = name+"=" + encodeURIComponent(value) + (ms ? ";expires="+date.toGMTString() : '') + ";path=/"
}

var parameterName = {{ options.query_parameter_name__required | json }};

var valueKeyval = window.location.search.split(/[?&]/).filter(function (keyval) {
  return keyval.slice(0, parameterName.length) === parameterName;
})[0];

var valueFromCookie = cookie(parameterName);

if (valueFromCookie || valueKeyval) {
  var value = decodeURIComponent(valueKeyval.split('=')[1]) || valueFromCookie;

  if (!valueFromCookie) {
    cookie(parameterName, value, 1000*60*60*24*365);
  }

  var xhr = new XMLHttpRequest();
  xhr.open('POST', '/cart/update.json', true);

  //Send the proper header information along with the request
  xhr.setRequestHeader('Content-Type', 'application/json');

  var attributes = {};
  attributes[{{ options.cart_attribute_name__required | json }}] = value;
  xhr.send(JSON.stringify({ attributes: attributes }));
}

```

## High-Level Overview

Source file containing 46 lines of code.

## Detailed Analysis

Detailed analysis varies by file type. See source code above for full content.

## Key Components

See detailed analysis above for component breakdown.

## Usage and Examples

Usage depends on the project context. See related files for integration examples.

## Dependencies and Related Files

No explicit dependencies detected.

## Security and Performance Notes

No obvious security concerns detected in automated scan.

## Testing and Validation

Testing should be performed according to project standards.
