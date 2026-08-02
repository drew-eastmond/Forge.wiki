# Introduction
Forge has built-in functionality to watch multiple folders, or multiple instances watching multiple folders when instantiated programmatically. 

When using the CLI to trigger a watch server. You will also need to specify actions to capitalize on each file change event. Currently the built in command protocols implemented are `signal://`, `cli://`, `http://`, `https://`. This approach allows `Forge` to operate as a standalone service to quickly trigger your simple commands or also use the (#Worker-Route)[Worker Route] to write your own logic.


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


## Examples

### CLI
`$: npx @pnyx-ignition/Forge [forge.watch] [[roots]] ./src/ [[actions]] [[[filter]]] .+?\.ts [[[trigger]]] signal://ts-compile`


***

### Programmatic 
````ts

import { Forge, ForgeFileWatcher, ForgeRequest, ForgeResponse } from "@onyx-ignition/Forge";

const forge: Forge = new Forge();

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

````ts

// all signals and routes have at least on universal race timeuot 
    const constraint: SignalConstraint = { race: 1000 };

    const application = new class extends ForgeHost {

        public async $watch(signal: Signal, request: ForgeRequest, response: ForgeResponse): Promise<void> {
            
            // do whatever your heart pleases
            response.headers.add({ watch: true, success: false, total: "anarchy" }, { client: true });

        }

        public async $execute(signal: Signal, request: ForgeRequest, response: ForgeResponse): Promise<void> {

            if (AttributesQuery.Or({ "ts-compile": true }, signal) === false) {


                        response.headers.add({ success: true, signal: true, elapsed:(Date.now() - elapsed) }, { client: true });
            }

        }


    }({ constraint });

    await application.$connect({ hi: "drew", client: true });


````