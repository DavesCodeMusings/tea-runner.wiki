You can copy the contents of a Gitea repository to a directory on a host by setting up a Gitea webhook like this: http://destination.host:1706/rsync?dest=%2Fsrv%2Fwww

Here's what happens on the host where Tea Runner is running:
1. The Gitea repository is cloned into a temporary directory.
2. The contents of the temporary directory (minus the .git subdirectory) are copied to the path given in the dest parameter (/srv/www in the example.)

Here are a few things to keep in mind:

* The directory for the _dest_ parameter must exist. Taking the example above, /srv must exist or the rsync will fail.
* You must have the destination directory (or parent directory) bind mounted to the Tea Runner container. See the sample [compose.yml](https://github.com/DavesCodeMusings/tea-runner/blob/main/compose.yml) for hints.

## Security Considerations
If you're looking at the _dest_ parameter and screaming, "but that's unsanitized user input!" congratulations, you passed web security 101. So how do you deal with this risk?

1. Use the containerized version of Tea Runner and only bind mount the paths you need. For example, if you're planning to rsync web content, only bind mount /srv/www.
2. Use the RSYNC_ROOT option in Tea Runner's config.ini. Consider the example below. This will prepend /srv to any path specified with the _dest_ parameter. It will also limit what can be passed with _dest_. See RSYNC_ROOT below for more on that.

```
[rsync]
RSYNC_ROOT=/srv
```

## RSYNC_ROOT
There are some things to be aware of if you use RSYNC_ROOT to restrict directories where content can go.

1. The value of RSYNC_ROOT is prepended to any paths specified with the _dest_ parameter.
2. The _dest_ parameter is restricted to a single subdirectory level.
3. The _dest_ parameter will be mangled if it contains unsafe characters. (See [werkzeug.utils.secure_filename](https://werkzeug.palletsprojects.com/en/2.1.x/utils/#werkzeug.utils.secure_filename) for more.)

