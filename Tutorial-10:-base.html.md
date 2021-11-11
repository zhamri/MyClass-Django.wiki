## Create App_Customer/templates/App_Customer/`base.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>{% block title %}{% endblock %}</title>
</head>
<body>
This will be your main menu later on
{% block content %}
{% endblock %}
</body>
</html>
``` 