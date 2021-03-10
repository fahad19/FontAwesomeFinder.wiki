# FontAwesomeFinder
Welcome to the FontAwesomeFinder wiki!

## Project Overview

Instantly search for FontAwesome icons through a web interface.

### Live Demo

Visit [https://awesomeiconsearch.com/](https://awesomeiconsearch.com)

## Contributing

Searches are based on [FontAwesome](https://fontawesome.com/)'s [CSS class names](https://fontawesome.com/how-to-use/on-the-web/referencing-icons/basic-use), custom keywords, and related icons \(indexed by their keyword definitions\).   
  
Please feel free to contribute if you feel so inclined! You can help make the searches even better by updating the `data.json` file and adding additional keywords. See below for an example.

### Adding Keywords

Try adding more `keywords` to an icon. An example icon in `data.json` would look like this:


```javascript
"fa-pencil": {
    "name": "fa-pencil",
    "keywords": [
        "utensil",
        "writer",
        "draw",
        "edit",
        "pen",
        "sketch"
    ]
}
```

### Using Inheritance

Try adding icons to the `inherit` property of an icon to inherit the keywords of other icons.

```javascript
"fa-pencil-square-o": {
    "name": "fa-pencil-square-o",
    "inherit": [
        "fa-pencil",
        "fa-square"
    ],
    "keywords": []
}
```

## License

Do whatever you want with this, but credit **me** \([@blizzrdof77](https://github.com/blizzrdof77)\) _and_ the **original author** \([@fahad19](https://github.com/fahad19)\) -- just don't be a turd-splat.

