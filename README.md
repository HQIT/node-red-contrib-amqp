# @hqit/node-red-contrib-amqp

HQIT maintains this fork of [@meowwolf/node-red-contrib-amqp 2.4.2](https://github.com/MeowWolf/node-red-contrib-amqp). Version 2.4.3 prevents duplicate publishes when the output node reconnects.

## Installation

Back up your flows and credentials before switching. Remove the original package before installing this fork. Both packages register the same node types.

Install via the Palette Manager or from within your node-red directory (typically `~/.node-red`) run:

```
npm i @hqit/node-red-contrib-amqp
```

## Usage

Provides three standard nodes and an amqp broker config node.  
Please see the `Node Help` section from within node-red for more info

## Development

### Build the project

```
npm run build
```

### Run tests

```
npm test
```

Run coverage:

```
npm run test:cov
```

