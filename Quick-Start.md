This small example shows you how to create a new [GlassCat](https://github.com/pechemann/jec-glasscat) server instance. You need to have a functional [Node.js](https://nodejs.org/) environment installed.

**We assume that you are familiar with Node.js and npm.**

## Installation

Set up the JEC CLI module with:

```bash
$ [sudo] npm install jec-cli -g
```
Check whether JEC CLI has been installed successfully:

```bash
$ jec version
```

JEC CLI is now available everywhere from your development environment.

## Create a new GlassCat server

Create a new empty folder and move into it:

```bash
$ mkdir classcat-test
$ cd classcat-test
```

Run the install command:

```bash
$ jec glasscat-install
```

Start the server in DEV mode:

```bash
$ glasscat start
```

Your server is now ready for e-business!
