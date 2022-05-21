_Tips for using the /rsync action_

The parent directory for the _dest_ parameter must exist. Taking the example above, /srv must exist or the rsync will fail.

You must have the destination directory (or parent directory) bind mounted to the Tea Runner container. See the sample [compose.yml](https://github.com/DavesCodeMusings/tea-runner/blob/main/compose.yml) for hints.

