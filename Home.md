Welcome to the joe-editor wiki!

Firstly, building the binary:

`./autojoe`
`./configure`
`make`
`sudo make install`

Then test it out:

`joe`

If you already have a `~/.joerc` file, it might warn you that the version in `/usr/local/etc/joe/joerc` is newer. This file did have a few characters in the statusline that couldn't be rendered (on Ubuntu LTS 14.04 at least) but they can easily be edited. But this repo doesn't allow Issues to be reported, but it does allow creation of a wiki page..!

The INSTALL file suggests a few tests. ^K ' didn't open a shell prompt, which means you have to mess with the $ifdefs in tty.c and send a bug report.
