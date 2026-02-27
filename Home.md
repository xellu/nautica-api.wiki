# What is Nautica?
Nautica is a full backend platform for Python. It comes with an HTTP and WebSocket server, config system, logging, database support (MongoDB+custom), and other built-in tools all in one framework. Routes are based on file and function names, similar to SvelteKit, with shared code folder (src/lib) for reusable code.

I made it to get rid of boilerplate and make shipping code more efficient and faster, while also allowing for updates to the code, without any changes to the server itself (which wasn't the case for my other projects).

# Installation
> Nautica does not have any official PyPI package. To install, firstly download the [latest release](https://github.com/xellu/nautica-api/releases/latest) (or whichever version you need).
- From release 2.2.0 we're using FastAPI. If you wish to use Flask, download a prior version - But be aware, that these docs may not cover pre v2.2.0 features, or be wrong. 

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

