Installation: 

This is currently being tested on a Mac, so to install the dependencies for this I used macports.

1. Enabled apache to test from the browser.

2. PECL and installing OAUTH onto my server is SUCH a pain…I had to do the following:

1. Install XCode Command-Line Tools Xcode 4.6
  2. Install Macports 
  3. Install autoconf via Macports
  4. Install pcre via Macports
  5. Copy the pcre.h header into a local director for php_pcre.h:
> sudo cp /opt/local/include/pcre.h /usr/include/php/ext/pcre/.

  6. Install oauth
> sudo pecl install oauth

3. NetBeans with PHP extensions for debugging and testing.