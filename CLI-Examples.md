# CLI Examples

_`Forge` uses [CLI Notation](CLI-Notation) to pass argument. It's best to read up and familiarize yourself first._

## Simple File Server

Starts a basic HTTP server at port 1337 and serve files from ./www/.  
````bash 
$: npx @pnyx-ignition/Forge [forge.serve] [[port]] 1337 [[root]] ./www/
````

| Parameter | Default | Description |
| -------- | -------- | -------- |
| { forge: { http: { port } } } |   | |
| { forge: { http: { root } } } | | Root to  |
 
***
## File Watcher

All the following examples start a file watcher at `./src` in which each Action can intercept, authorize, then dispatch. `Forge` File Water offers 3 dispatch protocols:

***

| Protocol | Description |
| -------- | -------- |
| signal://<key> | dispatches a `{ [key]: true }` signal where the key is the text extracted from the protocol |
| cli://<command> | Spawns a child process using the command extracted from the protocol | 
| http://<url>, https://<url> | Triggers a HTTP request to the URL extracted from the protocol |

Triggers a `{ "ts-compile": true }` signal each time a .ts file changes
````bash 
$: npx @pnyx-ignition/Forge [forge.watch] [[roots]] ./src/ [[actions]] [[[filter]]] .+?\.ts [[[trigger]]] signal://ts-compile
````
---
Compiles the entry file `./src/index.ts` to `./dist/compiled.js` using the `npx @onyx-ignition/Forge-Typescript ...` package
````bash 
$: npx @pnyx-ignition/Forge [forge.watch] [[roots]] ./src/ [[actions]] [[[filter]]] .+?\.ts
    [[[trigger]]] "cli://npx @onyx-ignition/Forge-Typescript [forge] [[bundle [[entry]] ./src/index.ts [[out]] ./dist/compiled.js"
````

Trigger a HTTP request to `http://onyx-ignition.com` each time a .html file changes
````bash 
$: npx @pnyx-ignition/Forge [forge.watch] [[roots]] ./src/ [[actions]] [[[filter]]] .+?\.html [[[trigger]]] http://onyx-ignition.com
````

***

### Pipe parameters using `stdin`

`Forge` will check stdin and if it find data it will try to parse it using Node's `JSON.parse ( ... )` otherwise it support parsing a target using a JSON loader `json://<source>`. Uniquely the JSON loader can also mount the root to any nested value making it possible to share config files.

````JS
// ./config.json
{
   "forge": {


   },
   "worker": {


   }
{
	dfssdfsd
}
}

````

````js
// ./package.json
{
	"dependencies": {
		"@onyx-ignition/Forge": "1.0.1"

	}
}

````


`$: echo json://./config.json | npx @pnyx-ignition/Forge`