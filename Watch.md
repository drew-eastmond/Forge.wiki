| Parameter | Default | Description | 
|----|----|----|
| { forge: { watch: { debounce } } } | 500 | Minimum time to before resolving the next WatchAction |
| { forge: { watch: { threshold } } } | 125 | Timeout to confirm a event |
| { forge: { watch: { actions[] } } } | | Array of WatchAction objects () |

### WatchAction
| Parameter | Description | 
|----|----|
| { filter } | RegExp to match against each file |
| { command } | Command to dispatch when authorized |
| { headers[] } | Headers used in Signal |
| { read[] } | Use exclusively for HTTP:// & HTTPS:// as the request body |

## Examples

### CLI
`$: npx @pnyx-ignition/Forge [forge.watch] [[roots]] ./src/ [[actions]] [[[filter]]] .+?\.ts [[[trigger]]] signal://ts-compile`

### Import
````ts

var hahpoy

````