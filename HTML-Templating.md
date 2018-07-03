HTML templating was **previously** powered by [gulp-file-include](https://github.com/coderhaoxin/gulp-file-include) but we have since switched to using [gulp-nunjucks](https://github.com/sindresorhus/gulp-nunjucks) as it better supported and more fully featured.

## Including content from another file

You can include the content of another file directly like this:

```
{% include "./includes/sample.html" %}
```


## Combining with JSON data

Everything in the /data folder will be combined into a single JSON object that you import from into your markup:

```
<label>{{ title }}</label>
<strong>{{ intro.text }}</strong>
```

## Other logic

Nunjucks can handle "if" and "for" statements too:

```
{% if name === 'test' %}
  <strong>Testing</strong>
{% endif %}
```

```
<ul>
  {% for item in items %}
    <li>{{ item.title }}</li>
  {% endfor %}
</ul>
```