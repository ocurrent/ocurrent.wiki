The `Current_git` plugin allows you to:

- Monitor the head of a branch of a local Git repository.
- Clone or fetch remote repositories.

For example, you could have a Git repository on your server with the current configuration.
When you do a `git push` to it from your development machine, your OCurrent pipeline can detect this and deploy the new configuration.

The API is described in [plugins/git/current_git.mli](https://github.com/ocaml-ci/current/blob/master/plugins/git/current_git.mli).

To monitor a remote repository you can pass a `schedule` argument to e.g. poll for updates once a day. 

Note: If you want to monitor a remote GitHub repository and react to changes immediately, use the [[Current_github]] plugin to accept incoming webhook notifications.