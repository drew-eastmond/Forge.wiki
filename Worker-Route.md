# Introduction

`Forge` uses Node workers as an option to provide extensibility. Forge has a strong messaging and routing system, but deconstructing it for your own uses can be a very daunting. As a convivence, subclassing `ForgeHost` acts as simple wrapper to handle to automatic bindings so it can immediately intercept messages. 

## Parameters
| Fragment | Default | Description | 
|----|----|----|
| { workers: { script } } |  | location of worker file |
| { workers: { signals } } | | comma separated list of signals to allow |


## Example

Here's a simple example of a worker that subclasses the `ForgeHost`. The application then override's the `$watch( ... )`,  `$execute( ... )`, and also add a custom route.

### ./worker.ts ( source code )

````ts 

// all signals and routes have at least one universal race timeuot 
const constraint: SignalConstraint = { race: 5000 };

// Application instance 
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

			// pretend were doing something epic
			$Wait(1500);
			
			response.headers.add({ success: true, signal: true, elapsed:(Date.now() - elapsed) }, { client: true });
		
		}

	}

}({ constraint });

// connect and send data to the parent and await the data sent by `parent.$connect( ... )`
const parentData: Serialize = await application.$connect({ client: true });

// create a custom route and resolve callback, there also a reject callback for special considerations like logging
application.routes.add(
	new ForgeRoute()
		.add({

			async $authorize(signal: RouteSignal, request: ForgeRequest, response: ForgeResponse): Promise<boolean | undefined> {

				// authorizes url "http://localhost/worker-api
				return /.\/worker-api\/?$/i.test(new URL(signal.route).pathname);

			},
			async $resolve(signal: Signal, request: ForgeRequest, response: ForgeResponse): Promise<boolean | undefined> {

				// build a response to be read by a browser. 
				response.headers.add({ status: 200, "content-type": "plain/text" }, { http: true });
				response.writes.add(`Just a simple reply`, { http: true });
				response.end(); 

				// stop all further processing of routes
				return false;

			}
		
		}));

````

----

### Interfacing with workers

Both of the following implementations will: 
* Build a HTTP server serve local files from `./www` at port 1337
* Build a watcher at `./src`, filter all `.ts` files and dispatch a `{ "ts-compile": true }` signal. 
* Instantiates 2 worker using the same file with one capturing `{ watch: true }` commands, and another capture the `{ "ts-compile": true }`.

----

### CLI implementation

````bash 
$: npx @onyx-ignition/forge [forge.watch] [[roots]] ./src [[actions]] [[[filter]]] .+?\\.ts$ [[[trigger]]] signal://ts-compile
   [forge.http] [[port]] 1337 [[root]] ./www
   [forge.workers] [[script]] .\\worker.js [[signals]] watch
   [forge.workers] [[script]] .\\worker.js [[signals]] ts-compile
````

### Programmatic implementation
````ts

// workflow orchestration
const forge: Forge = new Forge();

// build a HTTP servlet at http://localhost:1337
const http: ExpressHTTPServer = forge.servlet.http.create(1337);
forge.routes
	.add(new FileDirectoryRoute({ caching: true, root: "./www/", indexes: ["index.html"] })); 

// all requests automatically timeout at 5000ms, its also possible to fine grain race condition to each request
const socket: IForgeSocket = forge.worker("worker example", { command: "./worker", constraint: { race: 5000 } });

// wait for a Serialize response from worker. Maybe make use the data for assigning defaults within this context
const connectData: Serialize = await socket.$connect({ parent: true });

// Build an SignalAction, and configure to filter signals via `QuerySequence.Or` operation
const signalAction: SignalAction = new SignalAction({ name: "worker socket action", enabled: true }, QuerySequence.Or({
	frame: true, // dispatched when a new phase has started
	watch: true, // dispatch each time a file changes within watcher context
	"ts-compile": true, // custom signal from CLI
	flush: true // dispatched when the current phase is going to end
}));

// `SocketTrigger` will handle dispatching the signal to worker
signalAction.add(new SocketTrigger(socket));
forge.add(signalAction, { worker: true, ation: true });

// Requests and responses from servers will be resolved or rejected via `SocketRoute`  
forge.routes
	.add(new SocketRoute(socket));


````

