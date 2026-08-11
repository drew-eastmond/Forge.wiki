# CLI Examples

_`Forge` uses [CLI Notation](CLI-Notation) to pass argument. It's best to read up and familiarize yourself first._

## Simple File Server

Starts a basic HTTP server at port 1337 and serve files from ./www/.  
````bash 
$: npx @pnyx-ignition/Forge [forge.serve] [[port]] 1337 [[root]] ./www/
````

## File Watcher

All the following examples start a file watcher at `./src` in which each Action can intercept, authorize, then dispatch. `Forge` File Water offers 3 dispatch protocols:

Triggers a `{ "ts-compile": true }` signal each time a `.ts` file changes
````bash 
$: npx @pnyx-ignition/Forge [forge.watch] [[roots]] ./src/ [[actions]] [[[filter]]] .+?\.ts [[[trigger]]] signal://ts-compile
````

Execute `python compile-sass.py` as a child process using Node's `exec( ... )`
````bash 
$: npx @pnyx-ignition/Forge [forge.watch] [[roots]] ./src/ [[actions]] [[[filter]]] .+?\.sass [[[trigger]]] "cli://python compile-sass.py"
````
Compiles the entry file `./src/index.ts` to `./dist/compiled.js` using the `npx @onyx-ignition/Forge-Typescript ...` package
````bash 
$: npx @pnyx-ignition/Forge [forge.watch] [[roots]] ./src/ [[actions]] [[[filter]]] .+?\.ts
    [[[trigger]]] "cli://npx @onyx-ignition/Forge-Typescript [forge] [[bundle [[entry]] ./src/index.ts [[out]] ./dist/compiled.js"
````

Trigger a HTTP request to `http://onyx-ignition.com` each time a `.html file` changes
````bash 
$: npx @pnyx-ignition/Forge [forge.watch] [[roots]] ./src/ [[actions]] [[[filter]]] .+?\.html [[[trigger]]] http://onyx-ignition.com
````

## Pipe parameters using `stdin`

`Forge` will check stdin and if it find data it will try to parse it using Node's `JSON.parse ( ... )` otherwise it support parsing a target using a JSON loader `json://<source>`. Uniquely the JSON loader can also mount the root to any nested value making it possible to share config files instead of multiple files.

Loads the `./config.json` file. Then `{ forge }` is parsed

````bash
$: echo json://./config.json | npx @pnyx-ignition/Forge`
````
Loads the `./config.json` file. Then `{ "config-alternative": { forge } }` is parsed instead

````bash
$: echo json(config-alternative)://./config.json | npx @pnyx-ignition/Forge`
````

#### ./config.json
````JS
{	
	"forge": {
		"http": {
			"port": 1337, 
			"root": "./www/"
		},
		"watch": {
			"threshold": 125, 
			"debounce": 500,
			"actions": [
				{
					"filter": "+.?\.data$", 			// Regex to filter files
					"trigger": "signal://build",		//
					"data": { "greetings": "hello" }	// optional:
				},
				{
					"filter": "+.?\.yaml$",
					"trigger": "cli://python do-ai-thingie.py", //
					"data": {} 						// optional: added as Enviroment Variables
				}
			]
		}
	},
   	"config-alternative": {
		"forge": {
			"http": {
				"port": 1234, 
				"root": "./alt/www"
			}

		}

   	}
}

````

## Import Parameters

When using the CLI the `ForgePackage` implements [forge.imports] in which each entry uses a loader to load and parse data.

Using the previous `./config.json` file here an example where the same file is loaded twice with the second loader overwriting the http parameters.

````bash
$: npx @pnyx-ignition/Forge [forge] [[imports]] json://./config.json [[imports]] json(config-alternative)://./config.json
````