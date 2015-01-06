## Translate
Translating FireJamendo is very easy.
The `data` folder contains the available languages. In order to add another location you need to create another file named `*.properties`, where `*` is the code for each language (`es` for Spanish, `en` for English, and so on), or open an existing file as a template.

The text after **=** is the string to translate. For example:

> stream_error = An error occurred while getting the stream.

Its equivalent Spanish translation would be:

> stream_error = Ocurrió un error al obtener la transmisión

## Submit a translation
To submit a new translation (or update a existing one), you need to fork the project, add or edit location, pull changes and send pull merge. If you know how to do it, read [this guide](https://help.github.com/articles/merging-a-pull-request/).