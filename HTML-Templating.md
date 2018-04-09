The HTML templating is currently powered by this plugin: https://github.com/coderhaoxin/gulp-file-include

## Including content from another file

You can include the content of another file directly like this:

```
@@include('./includes/view.html')
```


## Combining with inline JSON data

Or you can pass JSON data along to it:

```
@@include('./includes/var.html', {
  "name": "haoxin",
  "age": 12345,
  "socials": {
    "fb": "facebook.com/include",
    "tw": "twitter.com/include"
  }
})
```

And then inject those variables (within var.html) like this:

```
<label>@@age</label>
<strong>@@socials.fb</strong>
```


## Combining with JSON data from an external file

Annoyingly you **can't** do this:

```
@@include('./includes/var.html', './data/content.json')
```

But you can achieve the same result by misusing the loop function:

```
@@loop('./includes/var.html', './data/content.json')
```

It does expect to receive an array from the JSON file though, so you will need to do this:

```
[
{
  "name": "haoxin",
  "age": 12345,
  "socials": {
    "fb": "facebook.com/include",
    "tw": "twitter.com/include"
  }
}
]
```

## Other logic

The HTML templating can handle "if" and "for" statements too:

```
@@if (name === 'test') {
  <strong>Testing</strong>
}
```

```
<ul>
  @@for (var i = 0; i < arr.length; i++) {
    <li>`+arr[i]+`</li>
  }
</ul>
```