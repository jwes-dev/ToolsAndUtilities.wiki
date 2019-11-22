# Forms To Object
This JS converts your page inputs to an object which can be posted to your server as a JSON.

Output will look something like this

```js
{
    'form-1' : {
        'field-1' : 'value',
        'field-2' : 'value',
    },
    'form-2' : {
        'field-1' : 'value',
        'field-2' : 'value',
        'field-3' : 'value',
    }
}
```

## USAGE

1. ```submit-object``` tells that this field should be considered in the Submit Object
2. ```form-name='some-form-name'``` tells that this field should go under the said form
3. ```name='some-name'``` sets the property name in the form object and sets the respective value from the field value