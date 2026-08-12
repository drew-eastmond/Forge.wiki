# Overview

Welcome to the Forge wiki!

Forge is one of the Premier products offered from Onyx Ignition and is in need of community exposure and funding. Documentation and examples are pending but will be provided as funding progresses.

Forge is currently built around Node and NPM because of the simplicity, flexibility, and portability. Forge is best utilized as a harness for sequencing your own CI/CD workflows. 

By automating your own development environments by using a variety of built in triggers to instantiate workflows. You can then package those tools into modular components and share it between teams and community members. 

## Features
* Library files are also atomized for efficient tree shaking, including:
* Universal messaging bus for Signals
* Separate routing architecture
* local servlets to serve UX interfaces
* Models to save data and retrieve
lexical parsers for custom 

Forge also has a special extension onyx-ignition/Forge-Typescript to help with typescript tooling like bundling, typedefs, NPM packaging, and building library packages for exporting. 

Integration

Integration into is trivial since all classes are included as a library of files. 

Forge offer multiple ways to integrate into your projects: 
A persistent standalone service 
Integrate your own logic routed into worker script
Launch directly from the CLI using parameters or stdin piped any source
Use NPM and then Import code directly into yours own scripts from `@onyx-ingition/Forge`



Standalone

When a Forge instance is launched as a persistent service it'll resolve Signals to determine which `ForgeAction` to dispatch. `ForgeAction` will resolve to reject each Signal

The two main triggers supported are File Watch and HTTP requests. More triggers will be implemented in future releases or can be implemented using 
HTTP request trigger
File Watcher Triggers


