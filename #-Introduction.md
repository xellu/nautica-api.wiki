# Installation
> Nautica does not have any official PyPI package. To install, firstly download the [latest release](https://github.com/xellu/nautica-api/releases/latest) (or whichever version you need).


1. Paste the "nautica" directory/folder into the root of your project.
2. After, run `python3 -m nautica` (or `py -m nautica`, if you are on Windows), on your first start-up it should generate project files.
3. When project files have been generated, stop the server usingg CTRL+C or by writing "stop" into the terminal

Your project directory should look something like this:
```js
├───.logs //all log files will be found here
├───src 
│   ├───assets //for config templates, favicons, etc.
│   ├───lib //libraries and shared code
│   └───routes //actual code for each server, auto-loads on startup
│       ├───http
│       └───ws
└───nautica.config.json //your main config file
```

