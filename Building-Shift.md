# Building from source

Command line examples a provided for convenience have some bits specific to 64bit Linux on AMD64.
Assuming installing into a non privileged user account and that git, wget ... have been apt get installed. 

## Install dependancies
### Golang

Install golang and ensure environment variables need for GO are set. 

* [Installation instructions](https://golang.org/doc/install) at golang.org

`
$ cd 
$ wget https://storage.googleapis.com/golang/go1.6.2.linux-amd64.tar.gz
$ tar zxvf go1.6.2.linux-amd64.tar.gz
$ export PATH="$HOME/go/bin:$PATH" 
$ export GOROOT="$HOME/go"
`

### Godep

Install godep, first make a work directory

`
$ mkdir gowork
$ export GOPATH="$HOME/gowork"
$ go get  github.com/tools/godep
`

## Building gshift

`
$ git clone  https://github.com/shiftcurrency/shift.git

`