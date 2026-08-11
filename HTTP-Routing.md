# Introduction

Forge has a strong routing architecture that revolves around sockets and servers. Setting up an HTTP servlet uses only 2 CLI parameters: a local file location for the root, and an unreserved port.

Extending the routes programmatically is the best options for implementing custom logic. `Forge` uses an simple to paradigm when trying to customize routing system. There's a variety of built in classes discussed later in this section to simply adding your own logic in the [Programmatic Routing](https://github.com/drew-eastmond/Forge/wiki/HTTP-Routing/_edit#programmatic-routing) section.

## CLI Route Parameters

Quick start CLI command to start a local file server.

`$: npx @onyx-ignition/Forge [forge] [[http]] [[[port]]] 1337 [[[root]]] ./www`

| Parameter | Default | Description |
| -------- | -------- | -------- |
| { http: { port } } |   | Port to open HTTP server |
| { http: { root } } | | Root to serve static files from |

## Programmatic Routing

Here's a list of built in classes to help simplify routing.

| Implementation | Description |
| -------- | -------- |
| ForgeRoute | Base class for all routes |
| FileRoute | writes a file's contents to the `response` when authorized |
| FileDirectoryRoute | writes a file's contents to the `response` when the url matches the local file system |
| SignalRoute| Will call's a target's `signal(signal: Signal, request: ForgeRequest, response: ForgeResponse)` |
| SignalRoute| Allow's a socket to remotely authorize, resolve, and reject each request and response |

## ./example.ts

````ts

// ... set up forge instance ...

forge.routes
	// send a { http: true } signal for any action that wants to track each time there a request.
	// this route does not resolve or reject so it's just a passthrough route
	.first(new SignalRoute(forge, { http: true }))
	// custom route is attempted to resolved after first
	.add(new ForgeRoute()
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

			},
			async $reject(signal: Signal, request: ForgeRequest, response: ForgeResponse): Promise<boolean | undefined> {

				console.red("this route was unauthorized or unable to resolve properly");

			}
		
		}))
	// last route to be resolved. If not interecpted by a custom route	
	.last(new FileDirectoryRoute({

			caching: true, // static content, store file in RAM 
			root: "./www",  // root to match urls
			indexes: ["index.html"], // a array of index files to check when a folder is accessed
			$resolve: async function(signal: Signal, request: ForgeRequest, response: ForgeResponse) {
		
				// response already has file contents, but no "content-type"
				response.headers.add({ status: 200 }, { http: true });
				response.end();

				return false;

			}, 
			$reject: async function(signal: Signal, request: ForgeRequest, response: ForgeResponse) {
		
				// no response, but send a 400 status code for browser to decide
				response.headers.add({ status: 400 }, { http: true });
				response.end();

				return false;

			}

	}));

````