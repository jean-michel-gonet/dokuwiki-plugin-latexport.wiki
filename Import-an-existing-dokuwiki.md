NB: This very simplified procedure is enough if your target web site is a local development server. If it is not, then you might have problems with access rights.

# Install a brand new Wiki in destination site

The installation is straight forward if you have a working *Apache* plus *PHP* installation, and a root folder where to place content.

* Download the latest stable *dokuwiki* release from the official web site:
  * https://download.dokuwiki.org/
* Unarchive it into one sub-folder of your home web site
  * Something like: ``/Users/your-user/Sites/dokuwiki``
* Start the installation:
  * By accessing to ``http://localhost:8080/dokuwiki/install.php``.

# Zip the source folders from source site

You're interested in retrieving the ``/data`` sub-folder of the *dokuwiki* installation folder. Depending on what access you've got at the source site, the exact procedure may differ:

* If you can log in with command line, then you can use ``tar`` to archive ``/data`` and all its contents:
  * ``tar -cvzf xxx-data.tar.gz /path/to/data``
* If the source site is a shared environment, then you may have access to some kind of dashboard from where you can backup your whole web site. 
* Using FTP to download all files in the folder is not really feasible, because there are lots of files, and the FTP connection will break before you can retrieve them all.

# Import source folders into destination site
* Transport the archived ``/data`` content to the new server.
* Replace with it the ``/data`` folder of the brand new *dokuwiki* web site.
* Install the plugins you were using in the original dokuwiki.

You should be good.
