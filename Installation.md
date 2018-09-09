## Production Installation

Should it ever be necessary to re-install the site from scratch, here's how.

1.  Start with an Apache web server configured as follows:

  * http://scholacantorum.org is redirected to https://scholacantorum.org.  (Force SSL.)
  * http(s)://www.scholacantorum.org is redirected to https://scholacantorum.org.  (Remove www prefix.)
  * Local root for scholacantorum.org is /home/scholacantorum/scholacantorum.org/public.  (If it's something else, you'll need to update the various places where that's hard-coded.)
  * http://new.scholacantorum.org is redirected to https://new.scholacantorum.org.  (Force SSL.)
  * Local root for new.scholacantorum.org is /home/scholacantorum/new.scholacantorum.org.  (If it's something else, you'll need to update the various places where that's hard-coded.)

2.  Git is probably already installed, but if not, install it.
3.  Install [Go](https://golang.org/dl/), version 1.11 or any later 1.x version.  Set your GOPATH environment variable to /home/scholacantorum, in your login script and in your current session.
4.  Install [Hugo](https://github.com/gohugoio/hugo/releases), version 0.48 or later, extended edition.
5.  Install [Mage](https://magefile.org/).
6.  Git clone the public-site-framework repo at $HOME/schola6p.
7.  Git clone the public-site repo at $HOME/schola6p/content.
8.  Git clone the public-site-backend repo at $HOME/src/github.com/scholacantorum/public-site-backend.
9.  Manually install the private.go file at $HOME/src/github.com/scholacantorum/public-site-backend/private/private.go.  (This is the file with all of the passwords and API keys.  It isn't in source control, for obvious reasons.)
10.  Copy or symlink the magefile.go file in public-site-backend to the home directory.
11.  Create a file $HOME/order-number containing the highest order number assigned to any previous production order.  Create a file $HOME/test-order-number containing the highest order number assigned to any previous sandbox order.
12.  Run "mage sandbox".
13.  Run "mage production".

If you have to rebuild the site in this way, you haven't actually lost anything other than log files.  There are no crucial data stored on the web server.

## Developer Installation

If you'd like to build and run the web server on your local machine, that's pretty easy to do.  Follow steps 2, 3, 4, 6, and 7 above.  You can clone the public-site-framework repo to any convenient directory, but make sure to clone the public-site repo in the "content" subdirectory underneath that.  Then, in the directory where you cloned the framework, run "hugo server".  You can then browse to the local copy of your site on localhost:1313.  Note, this includes none of the back end, so ordering and mailing list requests won't work.
