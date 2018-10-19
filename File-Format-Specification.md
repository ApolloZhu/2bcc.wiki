`bcc` files are really just a JSON files with the following structure: 

```json
{
    "font_size": 0.4,
    "font_color": "#FFFFFF",
    "background_alpha": 0.5,
    "background_color": "#9C27B0",
    "Stroke": "none",
    "body": [
        {
            "from": 0,
            "to": 5,
            "location": 2,
            "content": "asdfasd\\nasdfasdf"
        },
        {
            "from": 6.175000000000001,
            "to": 11.175,
            "location": 2,
            "content": "SJtlkajlkdjlkfasdf\nasdfasd"
        },
        {
            "from": 16.175,
            "to": 21.175,
            "location": 2,
            "content": "asdfasd"
        }
    ]
}
```

The bare minimum looks like this:

```json
{
    "body": [
        {
            "from": 0,
            "to": 5,
            "content": "Hello World"
        }
    ]
}
```
