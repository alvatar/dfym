DFYM
====
(Don't Forget Your Music) is a program that allows you to __tag, search and discover files in your computer__.

It was born with one purpose: to never forget the music you have. However, it can be used for any collection of files, such as movies, pictures or any other kind of file. Using DFYM, you can search for tagged files (for example, "classical music" or "music for working"), discover untagged files in a directory, tag them, and manage your tags.


Install
-------

You need autotools (autoconf automake libtool), a C compiler and sqlite3

    autoreconf --install
    # Choose installation folder (it will append /bin)
    ./configure --prefix=$USER/.local
    # Compile and install
    make install


Examples:
---------
_Tag a file or directory:_

    dfym tag "classical music" "Dvorak - Symphonies No.1-9 - Rafael Kubelik" 

_Search for 3 random files or directories tagged with "work":_

    dfym search -rn1 work

_Search for one random directory that hasn't been tagged in a path:_

    dfym discover -rdn1 /data/music

_Example usage with mplayer in Linux command line_:

    mplayer "`dfym discover -rn1 /mnt/usb/music/`"/*


More options
------------
_Commands:_

    tag [tag] [file]          add tag to file or directory
    untag [tag] [file]        remove tag from file or directory
    show [file]               show the tags of a file directory
    tags                      show all defined tags
    tagged                    show tagged files
    search [tag]              search for files or directories that match this tag
                                flags:
                                  -f show only files
                                  -d show only directories
                                  -nX show only the first X occurences of the query
                                  -r randomize order of results
    discover [directory]      list untagged files within a given directory
                                flags:
                                  -f show only files
                                  -d show only directories
                                  -nX show only the first X occurences of the query
                                  -r randomize order of results
    rename [file] [file]      rename files or directories
    rename-tag [tag] [tag]    rename a tag
    delete [file] [file]      delete files or directories
    delete-tag [tag] [tag]    delete a tag


Documentation
-------------

Use doxygen to generate documentation, by calling _doxygen_ in the root directory.

## License

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

Licensed under the [MIT + NO CLAUDE License (`MITNC-1.0`)](https://github.com/the-shop/mitnc): MIT-style terms for everyone except Anthropic, PBC. See [`LICENSE`](LICENSE).
