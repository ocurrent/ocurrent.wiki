The `Current_github` plugin provides integration with GitHub:

- Monitor a repository to track the default branch.
- Monitor a repository to track all branches and open PRs.
- Push build status reports to commits.
- Act as a GitHub app and track all installations of your application.
- Track all repositories configured for an installation.

The API is described by [plugins/github/current_github.mli](https://github.com/ocaml-ci/current/blob/master/plugins/github/current_github.mli).

### Webhooks

You must ensure that webhook events are delivered to the plugin. For plain OAuth access, you must add the webhook to each repository manually. For a GitHub app, you will get the events automatically via your webhook.

At your service, you need to get the HTTP server to forward events to the plugin by using `Current_web.run ~webhooks`.

* [examples/github.ml](https://github.com/ocaml-ci/current/blob/master/examples/github.ml) shows how to use an OAuth token directly.
* [examples/github_app.ml](https://github.com/ocaml-ci/current/blob/master/examples/github_app.ml) shows how to set up a GitHub app.