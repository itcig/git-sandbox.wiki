We're using [Prettier](https://github.com/prettier/prettier) to format our PHP, JS, CSS, HTML, and MD files

This will happen upon creating a commit with a file that matches one of the above types

You may also setup PHPStorm to format the files as soon as the file is saved

## Setup

1. Add the [Prettier Plugin](https://plugins.jetbrains.com/plugin/10456-prettier) to PHPStorm
   1. Open PHPStorm's preferences (Cmd-, on macOS)
   1. Click **Plugins**
   1. Select **Marketplace** and type "Prettier" into the search
   1. Click **Install**

   _note: PHPStorm may need to be restarted for the plugin to be active_
1. If a restart was required reopen PHPStorm's preferences
1. Click **Language & Frameworks**
1. Click **Javascript**
1. Click **Prettier**
1. Make sure the **Node interpreter:** field is properly set
1. Make sure the **Prettier package:** field has the path to the prettier packager ie. `.../git-sandbox/node_modules/prettier`
1. In the **Run for files:** field add the following between the curly braces `css,scss,sass,json,php` 
1. Check the box next to **On code reformat** and **On save**
1. Click **Apply** at the bottom of the preferences window

## Use
- On macOS: reformat with prettier by pressing _Opt-Shift-Cmd-P_
- On Windows/Linux: reformat with prettier by pressing _Alt-Shift-Ctrl-P_