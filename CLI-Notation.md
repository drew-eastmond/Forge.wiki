CLI Notation is a data exchange format to construct nested JSON object fragments that are parsed by the `CLIArgumentPackage` into `ArgumentPackageComponents` with attributes matching the nested fragment. 

The structure of CLI notation is a sequence of affixed tokens; for example `[key]` or `-key-`. Each token additionally uses dot notation to further identify ancestry. Each token acts like a mount to the previously consumed token to define the ancestry of the final fragment until a flag or string value is consumed. The affixes of each token will define the depth so adding another set of affixes will mount the next token as a child to the previous token in the sequence. Alternatively removing affixes will traverse back up the appropriate ancestry before mounting. 

If parsing the sequence fails it’s assumed the sequence was terminated on purpose and the ancestry will be reset. CLI notation does not have to be exclusively sequential, but pairings DO have to be sequential. This allows data to be interleaved with regular CLI arguments meant for other means. 

Currently CLI does not implement modifiers so all values will default to string values.

For example please refer to the following image:

***

![CLI notation example](https://github.com/drew-eastmond/Forge/blob/main/docs/image/cli-notation-example.png)

