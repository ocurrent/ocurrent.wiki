### Example 1 : `docker_build_local.ml`

[docker_build_local.ml][] contains a simple example pipeline:

```ocaml
(* Run "docker build" on the latest commit in Git repository [repo]. *)
let pipeline ~repo () =
  let src = Git.Local.head_commit repo in
  let image = Docker.build ~pull:false (`Git src) in
  Docker.run image ~args:["dune"; "exec"; "--";
                          "examples/docker_build_local.exe"; "--help"]
```

This monitors a local Git repository (`repo`), from which it gets the current head commit.
It copies it to a temporary clone and builds it with `docker build /path/to/clone`, then
executes the example with `--help` to check that it runs.

You can test it using a clone of the OCurrent repository itself:

```bash
$ git clone https://github.com/ocurrent/ocurrent.git
$ cd ocurrent/
$ opam install --deps-only -t .
$ dune exec -- ./examples/docker_build_local.exe .
[...]
    current [INFO] Evaluation complete:
                     Result: Pending
                     Watching: [/home/user/ocurrent/#refs/heads/master;
                                HEAD(/home/user/ocurrent/)]
[...]
current.docker [INFO] Build of docker image "build-of-d75e33fd875d80cd8e0cddf83904dd6d7aea12d3" succeeded
[...]
    current [INFO] Evaluation complete:
                     Result: Ok ()
                     Watching: [/home/user/ocurrent/#refs/heads/master;
                                HEAD(/home/user/ocurrent/)]
```

If you make a new commit or change branch (e.g. `git checkout -b test HEAD~1`) then OCurrent will
notice and build it again.

The example code above works mostly with values of type `'a Current.t`.
For example, `Docker.build` takes a source current and returns a Docker image current.
If you have a function that works on concrete values then you can use `Current.map`
(or the `let+` syntax) to make it work on currents instead.

You can also use `Current.bind` (or the `let*` syntax) if you can only decide
what the next part of the pipeline should be by looking at a concrete input.
However, using `bind` limits OCurrent's ability to analyse the pipeline,
because it must wait for the input to be ready before knowing what happens
next.

OCurrent has a small core language (in `lib` and `lib_term`), but most
functionality is added by external libraries. See the [plugins][] directory for
some examples.

The example also runs a minimal web UI on port 8080 (use `--port=...` to change it),
showing the state of the system. You will need to have [graphviz][] installed in order
to see the diagrams.

<p align='center'>
  <img src="https://raw.githubusercontent.com/ocaml-ci/current/master/doc/example1.svg"/>
</p>

A green box indicates a pipeline stage that succeeded, orange means
in-progress, grey means cannot be started yet (inputs not ready),
yellow means queued or waiting for permission to start, and red means failed.

Clicking on a box shows the log for that operation (though not all operations
have logs; `head commit` doesn't, for example).

### Example 2 : `build_matrix.ml`

[build_matrix.ml][] contains a slightly more advanced pipeline:

<p align='center'>
  <img src="https://raw.githubusercontent.com/ocaml-ci/current/master/doc/example2.svg"/>
</p>

```ocaml
let weekly = Current_cache.Schedule.v ~valid_for:(Duration.of_day 7) ()

(* Run "docker build" on the latest commit in Git repository [repo]. *)
let pipeline ~repo () =
  let src = Git.Local.head_commit repo in
  let base = Docker.pull ~schedule:weekly "ocaml/opam2" in
  let build ocaml_version =
    let dockerfile =
      let+ base = base in
      dockerfile ~base ~ocaml_version
    in
    Docker.build ~label:ocaml_version ~pull:false ~dockerfile src |>
    Docker.tag ~tag:(Fmt.strf "example-%s" ocaml_version)
  in
  Current.all [
    build "4.07";
    build "4.08"
  ]
```

The `Docker.pull` step shows the use of a *schedule*. In this case, we consider
a pulled image to be valid for one week; after that OCurrent will automatically
run the `docker pull` again to check for newer versions.

It uses `Current.all` to build against different versions of OCaml, generating
a suitable Dockerfile for each version (the `ocaml/opam2` image contains multiple
versions of the compiler and the Dockerfile just selects one of them).

The generated images are then tagged with the compiler version used to build them.

[build_matrix.ml]: https://github.com/ocurrent/ocurrent/blob/master/examples/build_matrix.ml
[docker_build_local.ml]: https://github.com/ocurrent/ocurrent/blob/master/examples/docker_build_local.ml
[plugins]: https://github.com/ocurrent/ocurrent/blob/master/plugins
[graphviz]: https://graphviz.org/