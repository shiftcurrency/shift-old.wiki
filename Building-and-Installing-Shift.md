# Building from source

Command line examples a provided for convenience have some bits specific to 64bit Linux on AMD64.
Assuming installing into a non privileged user account using the bash shell and that git, wget and probably a few other packages (to be added to the list after trying from a clean install) have already been apt get installed. 

## Install dependancies

`$ sudo apt-get install git wget`

### Golang

Install golang and ensure environment variables need for GO are set. 

* [Installation instructions](https://golang.org/doc/install) at golang.org

```
$ cd
 wget https://storage.googleapis.com/golang/go1.6.2.linux-amd64.tar.gz
    $ tar zxvf go1.6.2.linux-amd64.tar.gz
    $ export PATH="$HOME/go/bin:$PATH"
    $ export GOROOT="$HOME/go"
```

### Godep

Install godep, first make a work directory
```
$ mkdir gowork
$ export GOPATH="$HOME/gowork"
$ go get  github.com/tools/godep
```

## Building gshift

```
$ git clone  https://github.com/shiftcurrency/shift.git
$ cd shift
$ make
....
github.com/shiftcurrency/shift/rpc
github.com/shiftcurrency/shift/cmd/gshift
Done building.
Run "build/bin/gshift" to launch gshift.
```

Why not add it to the path?

`$ export PATH="$HOME/shift/build/bin/gshift:$PATH"`

Or add this bit to the end of your `.profile`

```
export PATH="$HOME/shift/build/bin/gshift:$HOME/go/bin:$PATH"
export GOROOT="$HOME/go"
export GOPATH="$HOME/gowork"
```

## Running gshift

```
$ gshift`
I0522 04:36:28.022469   12444 flags.go:425] WARNING: No shiftbase set and no accounts found as default
I0522 04:36:28.022639   12444 database.go:71] Alloted 16MB cache to /home/shift/.gshift/chaindata
I0522 04:36:28.026500   12444 database.go:71] Alloted 16MB cache to /home/shift/.gshift/dapp
I0522 04:36:28.030441   12444 backend.go:314] Protocol Versions: [63 62 61], Network Id: 1
I0522 04:36:28.030513   12444 backend.go:362] Blockchain DB Version: 3
I0522 04:36:28.064296   12444 blockchain.go:164] WARNING: Wrote default shift genesis block
...
```

It works... probably you want to make an account or two for your shift first...

### Network settings
(To a new page soon as it applies to other installation methods) 

* Port 53900 (TCP and UDP) p2p protocol is used to connect the shift nodes together. 

While it is not necessary to allow inbound connections, allowing them can speed up the time it takes for peers to connect to your node. The more peers, the quicker your blockchain is updates. The p2p port 53900 should be open for  UDP and TCP connections in your firewall and if using NAT router should be configured to forward the ports to your gshift installation or allow uPNP to to automatically configure it.

... command line examples for starting gshift... 

* Port 53901 (TCP, check UDP) RPC 

This port should **NOT** be open to the network. Normally, only mining software, GUI wallets need to connect to this port. This port can be used to make gshift send transactions from your accounts if they are unlocked. Be very careful with what you allow to connect to the RPC port and when making changes to the command line options that affect the RPC port when starting gshift