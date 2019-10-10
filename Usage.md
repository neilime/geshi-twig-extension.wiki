## Features 

### Filter support

#### Highlight PHP
```twig
{{ '<?php\necho \'test\';\n?>' | geshi('php') }}
```

#### Highlight PHP & use classes
```twig
{{ '<?php\necho \'test\';\n?>' | geshi('php', true) }}
```

### Tag support

#### Highlight Javascript :
```twig
{% geshi 'javascript' %}
    {"data": "test"}
{% endgeshi %}
```

#### Highlight Javascript & display line numbers & use classes :
```twig
{% geshi 'javascript' line_numbers use_classes %}
    {"data": "test"}
{% endgeshi %}
```

## Twig Extension

The Twig extension provides the `geshi` tag and filter support.

Assumed that you are using  autoloading.

Adds the extension to the Twig environment:
```php
$twig->addExtension(new \Twig\Extension\GeshiExtension());
```
## Twig Token Parser

The Twig token parser provides the `geshi` tag :
```php
$twig->addTokenParser(new \Twig\TokenParser\GeshiTokenParser());
```