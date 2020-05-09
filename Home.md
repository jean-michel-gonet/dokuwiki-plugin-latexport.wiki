# Create a development environment in Mac OS X

NB: Instructions updated for Catalina 1.15.4

Following [GETRAV]:

1. Install brew.
2. Uninstall the official Apache shipped with Catalina, as it will be in the way when installing other tools with brew.
3. Install Apache with brew.
4. Install PHP.
5. Verify that the system works.

## Install *Brew*

To install *brew* I've followed the procedure described in [BREW]:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
brew -version
brew update
brew doctor
```

Blindly following [GETGRAV], I've also installed some libraries:

```
brew install openldap libiconv
```

## Uninstall official *Apache*, and install the *brew* one.

To uninstall the *Apache* shipped with *Catalina*, and install one from brew, I've followed [GETGRAV]:

```
sudo apachectl stop
sudo launchctl unload -w /System/Library/LaunchDaemons/org.apache.httpd.plist 2>/dev/null
brew install httpd
brew services start httpd
```

To verify that *Apache* is indeed working, go and visit [http://localhost:8080/](http://localhost:8080/), and you should see a reassuring message **It works**.

## Text editor

You need a good text editor to configure *Apache*. If you're daring, use *vi*. If you're not that hard-code, then you have some good options like:

* Atom - https://atom.io/ - My current favorite.
* TextMate - https://macromates.com/ -  My previous favorite
* TextWrangler - https://www.barebones.com/products/textwrangler/ - Used it for years and also very nice.

## Configuring *Apache*

NB: The following configuration is good for a development environment, where you don't have very big security considerations, and you probably need multiple sites to coexist. Don't use that configuration in a production environment. Or even a test environment, which should be almost identical to production.


 
## References
* [BREW] **Homebrew - The Missing Package Manager for macOS (or Linux)**
  * Official page for downloading and installing *brew*.
  * https://brew.sh/
* [GETRAV] **macOS 10.15 Catalina Apache Setup: Multiple PHP Versions**
  * A very thorough procedure to have Apache and PHP working in Mac OS X Catalina.
  * https://getgrav.org/blog/macos-catalina-apache-multiple-php-versions
