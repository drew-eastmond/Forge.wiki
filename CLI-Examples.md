# CLI Examples

## Local File Server

Start a HTTP server as port 1337 and serve files from ./www/
````bash 
$: npx @pnyx-ignition/Forge [forge.serve] [[port]] 1337 [[root]] ./www/
````

***
## File Watcher

All the following examples start a file watcher at `./src` in which each Action can intercept, filter, trigger a protocol. `Forge` File Water offers 3 protocols:


| Protocol | Description |
| -------- | -------- |
| signal://<key> | dispatches a `{ [key]: true }` signal where the key is the text extracted from the protocol provided |
| cli://<command> | dfsfsdfd | 
| http://<url>, https://<url> | dsfsd |

Triggers a `{ "ts-compile": true }` signal each time a .ts file changes
````bash 
$: npx @pnyx-ignition/Forge [forge.watch] [[roots]] ./src/ [[actions]] [[[filter]]] .+?\.ts [[[trigger]]] signal://ts-compile
````

Spawns a child process using the command `npx @onyx-ignition/Forge-Typescript ...` to compile `./src/index.ts` to `./dist/compiled.js`
````bash 
$: npx @pnyx-ignition/Forge [forge.watch] [[roots]] ./src/ [[actions]] [[[filter]]] .+?\.ts
    [[[trigger]]] "cli://npx @onyx-ignition/Forge-Typescript [forge] [[bundle [[entry]] ./src/index.ts [[out]] ./dist/compiled.js"
````

Trigger a HTTP request to `http://onyx-ignition.com` each time a .html file changes
````bash 
$: npx @pnyx-ignition/Forge [forge.watch] [[roots]] ./src/ [[actions]] [[[filter]]] .+?\.html [[[trigger]]] http://onyx-ignition.com
````

***

### Pipe Parameters

Forge has built in functionality to check if any 


* [Installation](Installation-Guide)
* [Quick Start](Quick-Start)

### 📘 Documentation
* [API Reference](API-Reference)
* [Configuration](Configuration-Options)

### 🤝 Contributing
* [Contribution Guidelines](Contributing)
* [Code of Conduct](Code-of-Conduct)