Welcome to the joe-editor wiki!

Firstly, building the binary:

`./autojoe`
`./configure`
`make`
`sudo make install`

Then test it out:

`joe`

If you already have a `~/.joerc` file, it might warn you that the version in `/usr/local/etc/joe/joerc` is newer. This file did have a few characters in the statusline that couldn't be rendered (on Ubuntu LTS 14.04 at least) but they can easily be edited.

The INSTALL file suggests a few tests. ^K ' didn't open a shell prompt in a terminal under tmux, but it did in a plain terminal window (but the color codes showed and didn't work). Same on a console. Not sure how to proceed.
