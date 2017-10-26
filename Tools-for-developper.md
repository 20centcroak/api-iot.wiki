The provided pieces of information below are given for windows users. Most are also valid for other OS.
All the listed tools are available for free with no restriction.

Consider these tools for an efficient work with this REST API developped with PHP and SLIM framework:

# Install visual studio code (VSC) 
* https://code.visualstudio.com/

(!) Note that each time you add a program to your path (see below), it is necessary to restart VSC to use these programs in VSC

# Install GIT
* https://git-scm.com/
* add git to your [path](https://stackoverflow.com/questions/9546324/adding-directory-to-path-environment-variable-in-windows)
* configure thanks to the command line `git config --global --edit`. This opens a text editor like [vi](https://www.cs.colostate.edu/helpdocs/vi.html). Basically, you edit text thanks to the `"i"` command. You leave the edition thanks to `"esc"` and you save and quit the editor thanks to `"wq"`
* you should enter you mail and name if you want to commit on github for example

# VSC & git combination
* with VSC, you can manage the git working copy and commits: 
![git in visual studio code](https://cloud.githubusercontent.com/assets/23664172/26823878/8a85806e-4aaf-11e7-9ca8-a020ccce695b.png)
* VSC will find the git files if they exist in the working directory and then manage all automatically. You can also create a new working copy in the working directory and clone the github repository
* first create a new project in VSC via `"file->open folder"`
* then clone the repository from github. Cloning the project will add all the required files to compile and run the API. 
* to clone, copy the url of the project thanks to the "clone" button of github
![clone github](https://cloud.githubusercontent.com/assets/23664172/26823877/8a7afcfc-4aaf-11e7-9fbf-d0948fd70b3b.png)
* then open a terminal thanks to VSC in your working directory and enter the following command line:

`git clone [url]`

* The standard git protocol is `pull` to get the latest content from the repository, `commit` to add comments to the set of modifications you want to publish and then `push` to update the repository with the modifications you brought to the sources.
* The .gitignore file at the top level in the repository allows ignoring some files or folders when commiting changes. 

# Install the lattest version of PHP 
* http://php.net/
* add php to your [path](https://stackoverflow.com/questions/9546324/adding-directory-to-path-environment-variable-in-windows)
* update the php.ini file by uncommenting the following lines:

 `extension=php_openssl.dll`

 `extension=php_pdo_sqlite.dll`
* Once done, you can simulate a web server thanks to php. To do so, with visual studio code, open a terminal in the > web directory of the project via the following command line:
`php -S localhost:8080`
* You can use firefox or chrome to check if the api is accessible with the http address http://localhost:8080

# Install COMPOSER 
* https://getcomposer.org/
* Composer has to install all needed packages. In Visual Studio Code, open a terminal in the directory where the composer.json file is and install the dependencies via the following command line:
`composer install`

It is also possible to test the api thanks to these usefull tools:

# Curl or ARC or httpRequester
* curl: https://curl.haxx.se/ or ARC ([plugin](https://chrome.google.com/webstore/detail/advanced-rest-client/hgmloofddffdnphfgcellkdfbfbjeloo) for chrome) or httpRequester ([plugin](https://addons.mozilla.org/fr/firefox/addon/httprequester/) for firefox)
* Here is an example of request done with ARC:
![ARC example](https://cloud.githubusercontent.com/assets/23664172/26727626/cdae0f4c-47a7-11e7-8528-6f99efd961ae.png)
* And here is the same example with curl:
`curl -v -H "Content-Type: application/json" -X PUT -d "{\"value\":28.5,\"type\":\"temperature\",\"unit\":\"K\"}" http://localhost:8080/devices/0000`

# sqlite manager
* ([plugin](https://addons.mozilla.org/fr/firefox/addon/sqlite-manager/) for firefox) or sqlite Manager http://www.sqlitemanager.org/
* You can see the result in the sqlite database. sqlite db is created in the "db" directory with the name iotDB.sqlite. You can open this file with the sqlite manager and see the records in the measure table.