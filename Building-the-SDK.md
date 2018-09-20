
# Build and Run Bot Builder SDK
If you want to understand how the Bot Builder SDK works or want to debug an issue, you'll want to get the source, build it, and use it locally with a bot project.

## Prerequisites
- [Git](https://git-scm.com/downloads) 
- [Node.js](https://nodejs.org/en/)
- [Lerna](https://lernajs.io/)
- Your favoriate code-editor we recommend [VS Code](https://code.visualstudio.com/)

## Clone
Clone a copy of the repo:

```bash
git clone https://github.com/Microsoft/botbuilder-js.git
```

Change to the SDK's directory:

```bash
cd botbuilder-js
```

## Build and test locally
Install [Lerna](https://lernajs.io/) and dev dependencies:
```bash
npm install --global lerna@3.2.1 nyc mocha typescript@2.7.2
cd tools
npm install
cd ..
```

Run lerna bootstrap, this will link all the SDK packages locally so you can easily debug:

```bash
lerna bootstrap --hoist
```

Verify your installation, this will build, run all the tests and give you a coverage report:

```bash
npm test
```

You can also use lerna to run the various scripts across all the SDK packages:

```
lerna run build       # Build all of the SDK packages.
lerna run clean       # Delete all built files for SDK packages.
lerna run test        # Execute all unit tests for SDK packages.
lerna run build-docs  # Generate all documentation for SDK packages.    
```

The `prep-test.cmd` command is run to install test keys and start the [Azure Storage Emulator](https://docs.microsoft.com/en-us/azure/storage/common/storage-use-emulator) if its installed. Any unit tests needing test keys or the storage emulator are designed to be skipped if their dependencies are missing so most developers won't need to worry about running this command. 

If you have a need to re-generate the LUIS or connector clients using the latest swagger you'll need to install `autorest` (requires Node 7.10.0 or higher):

```bash
npm install --global autorest
```