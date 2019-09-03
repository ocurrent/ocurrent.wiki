The `Current_slack` plugin allows you to send status notifications to a Slack channel.

The API is described in [plugins/slack/current_slack.mli](https://github.com/ocaml-ci/current/blob/master/plugins/slack/current_slack.mli).

You will typically want to use this with `Current.catch`, so that you can report failures too. Alternatively, you can also use `Current.state` to report when the build is still running too.

See [docker-base-images/src/pipeline.ml](https://github.com/ocaml-ci/docker-base-images/blob/0ffb9b601decbc48a68fcd4eab96b2a0f6fef157/src/pipeline.ml#L117) for an example.