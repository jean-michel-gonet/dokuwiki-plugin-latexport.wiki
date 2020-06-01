NB: Instructions updated for Catalina 1.15.4

Following [GETRAV]:

1. Install brew.
2. Uninstall the official Apache shipped with Catalina, as it will be in the way when installing other tools with brew.
3. Install Apache with brew.
4. Install PHP.
5. Verify that the system works.

# Install *Brew*

To install *brew* I've followed the procedure described in [BREW]:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
brew --version
brew update
brew doctor
```

If you already had *brew* installed, you may want to update it. I routinely execute the following three commands each time I use brew:

```
brew update
brew upgrade
brew cleanup
brew doctor
```

Blindly following [GETGRAV], I've also installed some libraries:

```
brew install openldap libiconv
```

# Uninstall official *Apache*, and install the *brew* one.

To uninstall the *Apache* shipped with *Catalina*, and install one from brew, I've followed [GETGRAV]:

```
sudo apachectl stop
sudo launchctl unload -w /System/Library/LaunchDaemons/org.apache.httpd.plist 2>/dev/null
brew install httpd
brew services start httpd
```

To verify that *Apache* is indeed working, go and visit [http://localhost:8080/](http://localhost:8080/), and you should see a reassuring message **It works**.

# Text editor

You need a good text editor to configure *Apache*. If you're daring, use *vi*. If you're not that hard-code, then you have some good options like:

* Atom - https://atom.io/ - My current favorite.
* TextMate - https://macromates.com/ -  My previous favorite
* TextWrangler - https://www.barebones.com/products/textwrangler/ - Used it for years and also very nice.

# Configuring *Apache*

NB: The following configuration is good for a development environment, where you don't have very big security considerations, and you probably need multiple sites to coexist. Don't use that configuration in a production environment. Or even a test environment, which should be almost identical to production.

The *Apache* main configuration file is at:

* ``/usr/local/etc/httpd/httpd.conf``
* There are other configuration files in that folder.

Contrary to [GETGRAV], I believe that using 8080 port is perfectly good for development environment, and I left it just like that.

* Look for ``#ServerName www.example.com:8080``
  * Change to ``ServerName localhost:8080``
  * Why? So *Apache* won't handover all requests to the first ``VirtualHost`` defined (see [SOSN]).
* Look for ``DocumentRoot "/usr/local/var/www"``
  * Change to ``DocumentRoot /Users/your_user/Documents``
  * Why? So *Apache* will look in the folder set in ``DocumentRoot`` for content to serve. Using a folder that is easily located within your user's home folder is convenient, as long as you're the only user in your computer.
  * Other suggestions for the root document could be: ``/Users/your_user/Sites`` or ``/Users/your_user/Documents/Sites``.
* Also change ``<Directory /Users/your_user/Documents>``
  * Why? For the same reason as above.
* Look for ``AllowOverride``
  * Set it to ``AllowOverride All``
  * Why? This setting lets ``All`` configuration to be overridden by a ``.htaccess`` file placed in any folder or subfolder, which is very convenient as the ``.htaccess`` is often part of the installation procedure of any *Wordpress*, *Joomla*, *Dokuwiki* website.
* Look for ``LoadModule rewrite_module lib/httpd/modules/mod_rewrite.so``
  * Uncomment it, or add it if missing.
  * Why? This module allows to catch and modify the path in the request and map it to somewhere else. Once the module is active, you can configure it in ``.htaccess`. This is required by some frameworks like *Dokuwiki* or *Wordpress*.
* Look for ``User`` and ``Group``
  * Change to ``User your_user``
  * Change to ``Group staff``
  * Why? By letting *Apache* run using your own user, it will have access to all resources you can access. This is one thing you don't want to do in a production environment.

Add a basic ``index.html`` file on your new document root folder:
* Using your favorite text editor, create a new file called: ``/Users/your_user/Sites/index.html``
* Paste something like this

```
<html>
        <head>
                <title>Users/jmgonet/Sites/index.html</title>
        </head>
        <body>
                <h1>Users/jmgonet/Sites/index.html</h1>
                <p>Looks like working</p>
        </body>
</html>
```

Now you can restart *Apache* with the following command:

* ``sudo apachectl -k restart``

To verify that everything is all right, use your browser to navigate to:

* http://localhost:8080

And you should see the content of your basic ``index.html`` created just a moment ago.

# Installing multiple versions of PHP

Versions prior to 7.2 are deprecated, but you may want to test your application with them. Those are installed from a different *tap* that is not available by default. To download it, use the following command:

```
brew tap exolnet/homebrew-deprecated
```

I've installed *PHP5.6*, because this is the minimal requirement for *dokuwiki*, and also *PHP7.4* because it is the latest (as of today, at least)

```
brew install php@5.6
brew install php@7.4
```

The configuration files are located at:

* ``/usr/local/etc/php/`` + version number  + ``/php.ini``

Let's activate the older *PHP5.6*, which is always a bit problematic. Use the following command:
* ``brew unlink php@7.4 && brew link --force php@5.6``
* Every time you install PHP via brew, you better close all terminal windows, and open a new one.
* ``php -v``

If you've got no errors, lucky you. If you've got missing libraries, look at the troubleshooting section.

# Configure Apache to use PHP
Open again ``/usr/local/etc/httpd/httpd.conf``, and change the folowing:

* Look for the last ``LoadModule`` entry.
  * Add the following below
  * Why? Because this makes *Apache* loading the *PHP* library that allows it to interpret the *php* pages.
  * And why the commented lines? Because later we will install a script that makes it easy to switch on the different versions of *PHP*.
```
LoadModule php5_module /usr/local/opt/php@5.6/lib/httpd/modules/libphp5.so
#LoadModule php7_module /usr/local/opt/php@7.0/lib/httpd/modules/libphp7.so
#LoadModule php7_module /usr/local/opt/php@7.1/lib/httpd/modules/libphp7.so
#LoadModule php7_module /usr/local/opt/php@7.2/lib/httpd/modules/libphp7.so
#LoadModule php7_module /usr/local/opt/php@7.3/lib/httpd/modules/libphp7.so
#LoadModule php7_module /usr/local/opt/php@7.4/lib/httpd/modules/libphp7.so
```
* Look for ``<IfModule dir_module>``
  * Add the ``index.php`` to the list of default pages in ``DirectoryIndex``.
  * Add the ``application/x-httpd-php`` handler to the ``php`` extension by creating a new ``FilesMatch`` entry.
  * Why? Because we want that, when requesting for a folder, the default page can be ``index.php``.
  * And also because need to specify what handler to use for the ``php`` extension.

```
<IfModule dir_module>
    DirectoryIndex index.php index.html
</IfModule>

<FilesMatch \.php$>
    SetHandler application/x-httpd-php
</FilesMatch>
```

For the new configuration to take effect, you need to stop and start *Apache*:
```
sudo apachectl -k stop
sudo apachectl -k start
```

If you've got error messages, look in the troubleshooting section.

Finally, add a ``index.php`` page in folder ``/Users/your_user/Sites`` with the following content:
```
<html>
        <head>
                <title>Users/jmgonet/Sites/index.php</title>
        </head>
        <body>
                <h1>Users/jmgonet/Sites/index.php</h1>
                <p><?php phpinfo();?></p>
        </body>
</html>
```

If everything is correct, you can visit now http://localhost:8080 and see a dump of the *PHP* configuration that mention your active PHP version, among a thousand of other details.

# Switch PHP version.
You can do the switching by executing the *brew* link and unlink as above, and then commenting / uncommenting the appropriate ``LoadModule`` in the apache configuration. Or, you can use this very handy script by [Mr Andy Miller, aka rhukster](https://gist.github.com/rhukster/f4c04f1bf59e0b74e335ee5d186a98e2):

```
curl -L https://gist.githubusercontent.com/rhukster/f4c04f1bf59e0b74e335ee5d186a98e2/raw > /usr/local/bin/sphp
chmod +x /usr/local/bin/sphp 
sphp 7.4
```

If you visit again http://localhost:8080, you should see the PHP version has changed.
# Troubleshooting

## ``dyld: Library not loaded: /usr/local/opt/openssl/lib/libcrypto.1.0.0.dylib `` when executing PHP in command line.

After activating an older *PHP* version, you get an error message similar to the following (the exact library name could be different):

```
php -version
dyld: Library not loaded: /usr/local/opt/openssl/lib/libcrypto.1.0.0.dylib
  Referenced from: /usr/local/bin/php
  Reason: image not found
zsh: abort      php -version
```

Typically, older *PHP* versions are dependent of libraries now deprecated. For example, *PHP5.6* is dependent on this two deprecated libraries:
* openssl 1.0.x
* icu4c 64.x

By default, *brew* will only install the latest version of the libraries, so if you already have *openssl 1.1.1*, then it won't install a previous version. And *PHP5.6* will complain because it is not compatible with those newer versions.

To solve the problem you need:
1. Check what versions of the libraries are available.
2. If needed, to download the older versions of the libraries.
3. To link *PHP5.6* to the older versions.

To verify about older versions, you can explore the ``/usr/local/Cellar`` folder. For example, this is the command to list all available versions of *openssl* and *icu4c* libraries:

* ``ls -al /usr/local/Cellar/openssl*``
* ``ls -al /usr/local/Cellar/icu4c*``

If you're having this error message, chances are that you've only got the ``1.1.1`` version. But you can install the older one without removing the new. For this I followed the comment from [hasahmad](https://disqus.com/by/ahmadhas/).

You can install old library versions adapted for your Mac OS version downloading them directly from [Homebrew's bintray](https://bintray.com/homebrew/bottles) and looking them by name:
* https://bintray.com/homebrew/bottles/icu4c#files
* https://bintray.com/homebrew/bottles/openssl#files

Identify the link corresponding to your Mac OS X and the version that PHP needs, and download it with the following commands (those the ones that *PHP5.6* requires):

```
brew install https://bintray.com/homebrew/bottles/download_file\?file_path\=openssl-1.0.2t.catalina.bottle.tar.gz
brew uninstall icu4c # Version 64 won't install if 66 is present.
brew install https://bintray.com/homebrew/bottles/download_file\?file_path\=icu4c-64.2.catalina.bottle.tar.gz
```

Now you can check again that you have all required versions:

* ``ls -al /usr/local/Cellar/openssl*``
* ``ls -al /usr/local/Cellar/icu4c*``

Finally, you need to link the PHP to the older libraries. The recommended way is the ``install_name_tool`` command. It takes three parameters:
1. The library file that is not found - You obtain it from the error message
2. Where the library file actually is - You obtain it from exploring the ``/usr/local/Cellar/[library]`` folder and figuring out where is the library file.
3. The package where the error was found. You know which package because it is the *PHP* that you just activated when you've got the error for the first time.

The following example works for *PHP5.6*:

```
sudo install_name_tool -change /usr/local/opt/openssl/lib/libcrypto.1.0.0.dylib /usr/local/Cellar/openssl/1.0.2t/lib/libcrypto.1.0.0.dylib /usr/local/Cellar/php@5.6/5.6.40/bin/php
sudo install_name_tool -change /usr/local/opt/openssl/lib/libssl.1.0.0.dylib /usr/local/Cellar/openssl/1.0.2t/lib/libssl.1.0.0.dylib /usr/local/Cellar/php@5.6/5.6.40/bin/php
sudo install_name_tool -change /usr/local/opt/openssl/lib/libssl.1.0.0.dylib /usr/local/Cellar/openssl/1.0.2t/lib/libssl.1.0.0.dylib /usr/local/Cellar/php@5.6/5.6.40/bin/php
sudo install_name_tool -change /usr/local/opt/icu4c/lib/libicui18n.64.dylib /usr/local/Cellar/icu4c/64.2/lib/libicui18n.64.dylib /usr/local/Cellar/php@5.6/5.6.40/bin/php
sudo install_name_tool -change /usr/local/opt/icu4c/lib/libicuuc.64.dylib /usr/local/Cellar/icu4c/64.2/lib/libicuuc.64.dylib /usr/local/Cellar/php@5.6/5.6.40/bin/php
sudo install_name_tool -change /usr/local/opt/icu4c/lib/libicudata.64.dylib /usr/local/Cellar/icu4c/64.2/lib/libicudata.64.dylib /usr/local/Cellar/php@5.6/5.6.40/bin/php
sudo install_name_tool -change /usr/local/opt/icu4c/lib/libicuio.64.dylib /usr/local/Cellar/icu4c/64.2/lib/libicuio.64.dylib /usr/local/Cellar/php@5.6/5.6.40/bin/php
```

The advantage of this method is that it doesn't mess with your whole system; it only affects the one particular package that you're trying to fix. So, in case you break it, you need only to uninstall this package, and start all over again.

## ``dyld: Library not loaded: /usr/local/opt/openssl/lib/libcrypto.1.0.0.dylib `` when executing launching Apache with PHP

Did you enjoy the first library problem? This is the same, but now with the ``libphp5.so`` module loaded in *Apache*. The solution is the same, except:
* You've already downloaded all needed libraries.
* The library to correct is now in ``usr/local/Cellar/php@5.6/5.6.40/lib/httpd/modules/libphp5.so``.

```
sudo install_name_tool -change /usr/local/opt/icu4c/lib/libicui18n.64.dylib /usr/local/Cellar/icu4c/64.2/lib/libicui18n.64.dylib /usr/local/Cellar/php@5.6/5.6.40/lib/httpd/modules/libphp5.so
sudo install_name_tool -change /usr/local/opt/icu4c/lib/libicuuc.64.dylib /usr/local/Cellar/icu4c/64.2/lib/libicuuc.64.dylib /usr/local/Cellar/php@5.6/5.6.40/lib/httpd/modules/libphp5.so
sudo install_name_tool -change /usr/local/opt/icu4c/lib/libicudata.64.dylib /usr/local/Cellar/icu4c/64.2/lib/libicudata.64.dylib /usr/local/Cellar/php@5.6/5.6.40/lib/httpd/modules/libphp5.so
sudo install_name_tool -change /usr/local/opt/icu4c/lib/libicuio.64.dylib /usr/local/Cellar/icu4c/64.2/lib/libicuio.64.dylib /usr/local/Cellar/php@5.6/5.6.40/lib/httpd/modules/libphp5.so
```

# References
* [BREW] **Homebrew - The Missing Package Manager for macOS (or Linux)**
  * Official page for downloading and installing *brew*.
  * https://brew.sh/
* [GETRAV] **macOS 10.15 Catalina Apache Setup: Multiple PHP Versions**
  * A very thorough procedure to have Apache and PHP working in Mac OS X Catalina.
  * Also check in the comments about the problem with dylib and PHP5.6
  * https://getgrav.org/blog/macos-catalina-apache-multiple-php-versions
* [CHHA] - **Fun with rpath, otool, and install_name_tool**
  * A basic description of the ``install_name_tool``.
  * https://medium.com/@donblas/fun-with-rpath-otool-and-install-name-tool-e3e41ae86172

# Other references
* [SOSN] **How does ServerName and ServerAlias work?**
  * A very illustrative answer by Jenny D.
  * https://serverfault.com/questions/520195/how-does-servername-and-serveralias-work
