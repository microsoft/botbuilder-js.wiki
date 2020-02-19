
# Build and Run Bot Builder SDK
If you want to understand how the Bot Builder SDK works or want to debug an issue, you'll want to get the source, build it, and use it locally with a bot project.

## Prerequisites
- [Git](https://git-scm.com/downloads) 
- [Node.js](https://nodejs.org/en/)
- [Lerna](https://lernajs.io/)
- [Nyc](https://www.npmjs.com/package/nyc)
- [Mocha](https://www.npmjs.com/package/mocha)
- [TypeScript](https://www.typescriptlang.org/)
- Your favorite code-editor for example [VS Code](https://code.visualstudio.com/)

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
First, install the prerequisites...
```bash
npm install
```
This will also run the postinstall script (`lerna bootstrap --hoist`).

And now you can build and run the unit tests...
```bash
npm run test
```

The `prep-test.cmd` command is run to install test keys and start the [Azure Storage Emulator](https://docs.microsoft.com/en-us/azure/storage/common/storage-use-emulator) if its installed. Any unit tests needing test keys or the storage emulator are designed to be skipped if their dependencies are missing so most developers won't need to worry about running this command. 

If you have a need to re-generate the LUIS or connector clients using the latest swagger you'll need to install `autorest` (requires Node 7.10.0 or higher):

```bash
npm install --global autorest
```