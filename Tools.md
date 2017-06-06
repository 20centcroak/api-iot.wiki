The provided pieces of information below are given for windows users. Most are also valid for other OS.

Consider these tools for an efficient work with this REST API developped with PHP and SLIM framework:

# install visual studio code (VSC) 
* https://code.visualstudio.com/

# install git https://git-scm.com/
* add git to your path
* configure thanks to the command line `git config --global --edit`. This opens a text editor like [vi](https://www.cs.colostate.edu/helpdocs/vi.html). Basically, you edit text thank to the `"i"` command. You leave the edition thanks to `"esc"` and you save and quit the editor thanks to `"wq"`

# VSC & git combination
* with VSC, you can manage the git working copy and commits. VSC will find the git files if they exist in the working directory and then manage all automatically. You can also create a new working copy in the working directory and clone the github repository
* first create a new project in VSC via `"file->open folder"`
* then clone the repository from github. Cloning the project will add all the required files to compile and run the API. 
* to clone, copy the url of the project thanks to the "clone" button of github 
* then open a terminal thanks to VSC in your working directory and enter the following command line:

`git clone [url]`

* The standard git protocol is "pull" to get the latest content from the repository, commit to add comment to the set of modifications you want to publish and then "push" to update the repository with the modifications you brought to the sources.
















# install the lattest version of php http://php.net/
* add php to your [path](https://stackoverflow.com/questions/9546324/adding-directory-to-path-environment-variable-in-windows)
* update the php.ini file by uncommenting the following lines:

 `extension=php_openssl.dll`

 `extension=php_pdo_sqlite.dll`

# install composer https://getcomposer.org/
* add composer to your path





Composer has to install all needed packages. In Visual Studio Code, open a terminal in the directory where the composer.json file is and install the dependencies via the following command line:
`composer install`

Once done, you can simulate a web server thanks to php. To do so, with visual studio code, open a terminal in the web directory of the project via the following command line:
`php -S localhost:8080`

You can use firefox or chrome to check if the api is accessible with the http address http://localhost:8080

It is also possible to test the api thanks to these usefull tools:
*curl https://curl.haxx.se/ or ARC ([plugin](https://chrome.google.com/webstore/detail/advanced-rest-client/hgmloofddffdnphfgcellkdfbfbjeloo )for chrome) 
*sqlite manager([plugin](https://addons.mozilla.org/fr/firefox/addon/sqlite-manager/) for firefox) or sqlite Manager http://www.sqlitemanager.org/

Here is an example of request done with ARC:
![ARC example](https://cloud.githubusercontent.com/assets/23664172/26727626/cdae0f4c-47a7-11e7-8528-6f99efd961ae.png)

And here is the same example with curl:

`curl -v -H "Content-Type: application/json" -X PUT -d "{\"value\":28.5,\"type\":\"temperature\",\"unit\":\"K\"}" http://localhost:8080/devices/0000`

You can see the result in the sqlite database. sqlite db is created in the "db" diretcory with the name iotDB.sqlite. You can open this file with the sqlite manager and see the records in the measure table.