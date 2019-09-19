[Cap'n Proto](https://capnproto.org/) is an efficient binary RPC protocol with support for many programming languages.

The [schema.capnp](https://github.com/ocaml-ci/current/blob/master/lib_rpc/schema.capnp) file describes the OCurrent API. This can be used to generate bindings for various languages. An OCaml API is provided in [lib_rpc/current_rpc.mli](https://github.com/ocaml-ci/current/blob/master/lib_rpc/current_rpc.mli).

## Example server

There is an example server with RPC enabled in [examples/rpc_server.ml](https://github.com/ocaml-ci/current/blob/master/examples/rpc_server.ml). You can run it like this:

```
dune exec -- rpc_server \
  --capnp-secret-key-file=secret-key.pem \
  --capnp-listen-address=unix:/tmp/ocurrent.sock
```

**Note:** This example uses the option names for the Git version of [capnp-rpc][]. The release version's options don't have the `capnp-` prefix. Use `--help` if unsure.

This command will run an OCurrent engine and web server as usual, but it will also accept Cap'n Proto connections. On start-up, it will write out two files:

- `engine.capnp` is a capability file that gives the server's address, public key fingerprint, and authorisation secret. This is what you give to a client to allow them to connect.
- `secret-key.pem` is the server's private key. It will automatically generate a new one if the file doesn't exist.

The example listens for connections on a local Unix domain socket. For TCP, use e.g.

```
--capnp-listen-address=tcp:0.0.0.0:9000
--capnp-public-address=tcp:example.com:9000
```

This says to listen on all interfaces (`0.0.0.0`) and that clients can use `example.com` to connect.

## Example client

There is an example client in [examples/rpc_client.ml](https://github.com/ocaml-ci/current/blob/master/examples/rpc_client.ml).

The first argument is the path to the `engine.capnp` file written by the server.
This file tells the client how to connect and gives it the secret token to allow access.

If run without further arguments, it queries the server and displays a list of active jobs, e.g.

```shell
$ dune exec -- rpc_client ./engine.capnp
2019-09-19/103850-docker-build-11b894
2019-09-19/104747-docker-run-01a31e
```

With a job ID, it shows information about that job:

```shell
$ dune exec -- rpc_client ./engine.capnp 2019-09-19/103850-docker-build-11b894
Job "2019-09-19/103850-docker-build-11b894":
  Description: docker build {
                              "commit": "946ce0334a15251459d1821c2b63e240d2760106",
                              "dockerfile": null,
                              "docker_context": null,
                              "squash": false
                            } (completed)
  Can cancel: false
  Can rebuild: true
```

You can also pass the method as a further argument, e.g.

```shell
$ dune exec -- rpc_client ./engine.capnp 2019-09-19/103850-docker-build-11b894 rebuild
Rebuild scheduled
```

For more information about using Cap'n Proto RPC in OCaml, see [capnp-rpc][].

[capnp-rpc]: https://github.com/mirage/capnp-rpc