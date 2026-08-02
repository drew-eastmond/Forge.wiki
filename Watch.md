
## Parameters
| Fragment | Default | Description | 
|----|----|----|
| { forge: { watch: { debounce } } } | 500 | Minimum time to wait before allowing the next action |
| { forge: { watch: { threshold } } } | 125 | Timeout to confirm a event ( higher for slower file systems ) |
| { forge: { watch: { ignores[] } } } |  | Array of `Globs` of files and folders to ignore |
| { forge: { watch: { actions[] } } } |  | Array of objects of type `WatchAction` |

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

### Import
````ts

import { Forge, ForgeFileWatcher } from "@onyx-ignition/Forge";

const forge: Forge = new Forge();

const debounce: number = 500; 
const threshold: number = 125; // the same 
const ignores: string[] = [];

const roots: string[] = ["./src/"];

const watcher: ForgeWatcher = await forge.$watch(root, { ignores, debounce, threshold });
(async function () {

	for await (const entries of watcher) {

		// consolidation all the { entries } into a array of files
		const files: string[] = entries.map(({ file, event }: { file: string, event: string }) => file);

		// trigger some action based on file changes...

	}

}());


````