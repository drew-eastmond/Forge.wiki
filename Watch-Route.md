# Introduction
Forge has built-in functionality to watch multiple folders, or multiple instances watching multiple folders when instantiated programmatically. 

When using the CLI to trigger a watch server. You will also need to specify actions to capitalize on each file change event. Currently the built in command protocols implemented are `signal://`, `cli://`, `http://`, `https://`. This approach allows `Forge` to operate as a standalone service to quickly trigger your simple commands or also use the [Worker Route](Worker-Route) to write your own logic.

## Parameters
| Fragment | Default | Description | 
|----|----|----|
| { watch: { roots[] } } |  | Array of root locations to recursively watch the local files system |
| { watch: { debounce } } | 500 | Minimum time to wait before allowing the next action |
| { watch: { threshold } } | 125 | Timeout to confirm a event ( higher for slower file systems ) |
| { watch: { ignores[] } } |  | Array of `Globs` of files and folders to ignore |
| { watch: { actions[] } } |  | Array of objects of type `WatchAction` |

## WatchAction
| Member | Description | 
|----|----|
| { filter } | RegExp to match against each file |
| { command } | Command to dispatch when authorized |
| { headers[] } | Headers used in Signal |
| { reads[] } | Use exclusively for HTTP:// & HTTPS:// as the request body |

## CLI Command Protocols
| Protocol | Description |
| -------- | -------- |
| signal://<key> | dispatches a `{ [key]: true }` signal where the key is the text extracted from the protocol |
| cli://<command> | Spawns a child process using the command extracted from the protocol | 
| http://<url>, https://<url> | Triggers a HTTP request to the URL extracted from the protocol |

# Examples

## CLI Execution

This example will execute the `python do-something.py` ( yes you can expand beyond Node ) using the command line each time a .py file is modified under the root `./src/python`. If multiple files are saved resulting in a queue of dispatches then all are further requests are rejected until the instance is has completed the last dispatch.

`$: npx @pnyx-ignition/Forge [forge.watch] [[roots]] ./src/python [[actions]] [[[filter]]] .+?\.py [[[trigger]]] cli://python do-something.py`

## Programmatic Execution

Here's a programmatic example that uses a entry file and worker file both as typescript files. To convert them to .js files you can use the [@onyx-ignition/Forge-Typescript](https://www.npmjs.com/package/@onyx-ignition/forge-typescript) package or any of your own workflows to compile.

`Forge` was built with special consideration to be extensible as possible with minimal effort. By subclassing the `ForgeHost` class the architecture will look for default connection routes to auto-connect itself to a main host. From here you have access to the messaging and can intercept requests.

`$: npx @onyx-ignition/forge [forge.workers] [[script]] ./worker.js [[signals]] watch [forge.watch] [[roots]] ./src/ts/ [[actions]] [[[filter]]] .+?\\.ts$ [[[trigger]]] signal://watch`

### ./index.ts
````ts

import { Forge, ForgeFileWatcher, ForgeRequest, ForgeResponse, IForgeSocket, Intersects, Serialize, SignalAction, SocketTrigger, QuerySequence } from "@onyx-ignition/Forge";

// The main star of the show
const forge: Forge = new Forge();

//
// attach ./worker.js through a `ForgeSocket`
//
const socket: IForgeSocket = forge.worker(name, { command: "./worker.js", constraint: { race } }); // "bin.js::worker"
const connectData: Serialize = await socket.$connect({ parent: "./index.js", greetings: "hi" });

// build SignalAction around the socket previously constructed. 
const signalAction: SignalAction = new SignalAction({ name: "./worker.js socket", enabled: true }, QuerySequence.Or({ watch: Intersects }));
signalAction.add(new SocketTrigger(socket));
forge.add(signalAction, { worker: true, action: true });


//
// 
//
const debounce: number = 500; 
const threshold: number = 125;
const ignores: string[] = [];

const roots: string[] = ["./src/"];

const watcher: ForgeWatcher = await forge.$watch(root, { ignores, debounce, threshold });
// run it's code in it's own non-blocking async context/thread
(async function () {

	for await (const entries of watcher) {

		// consolidation all the { entries } into a array of files
		const files: string[] = entries.map(({ file, event }: { file: string, event: string }) => file);
		
		// 
		const request: ForgeRequest = new ForgeRequest();
		const response: ForgeResponse = new ForgeResponse();

		// use forge message bus to send a signal, let each action can 
		await forge.$frame({});
		await forge.$signal({ "ts-compile": true, files }, request, response);
		await forge.$flush({});

		// response has all the output processed during the forge.signal( ... ) call

	}

}());
````

***

### ./worker.ts
````ts

import { Forge, ForgeHost, ForgeRequest, ForgeResponse, Serialize, Signal, SignalConstraint, $Wait } from "@onyx-ignition/Forge";

// all signals and routes have at least one universal race timeuot 
const constraint: SignalConstraint = { race: 5000 };

// Define application class and instantiate
const application = new class extends ForgeHost {

	// Captures all { watch: true } signals generated from the parent Forge instance
	public async $watch(signal: Signal, request: ForgeRequest, response: ForgeResponse): Promise<void> {
		
		// pretend were doing something epic
		$Wait(1500);

		// do whatever your heart please
		response.headers.add({ watch: true, success: true }, { client: true });

	}

	// Captures any signals not captured by built in members
	public async $execute(signal: Signal, request: ForgeRequest, response: ForgeResponse): Promise<void> {

		// only handle { "ts-compile": true } signal
		if (AttributesQuery.Or({ "ts-compile": true }, signal) === false) {

			// renew the session expiry to 10000ms so it won't timeout.
			request.expiry(10000);

			// pretend were doing something for 8500ms
			$Wait(10000);
			
			response.headers.add({ success: true, signal: true, elapsed:(Date.now() - elapsed) }, { client: true });
		
		}

	}

}({ constraint });

// connect and send data to the parent and await the data sent by `parent.$connect( ... )`
const parentData: Serialize = await application.$connect({ client: true });

````