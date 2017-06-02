The provided pieces of information below are given for windows users. Most are also valid for other OS.

Consider these tools for an efficient work with this REST API developped with PHP and SLIM framework:
* install the lattest version of php http://php.net/
* add php to your [path](https://stackoverflow.com/questions/9546324/adding-directory-to-path-environment-variable-in-windows)
* update the php.ini file by uncommenting the following lines:

 `extension=php_openssl.dll`

 `extension=php_pdo_sqlite.dll`
* install composer https://getcomposer.org/
* add composer to your path
* install git https://git-scm.com/
* add git to your path
* install visual studio code https://code.visualstudio.com/

Cloning the project will add all the required files to compile and run the API. 
To clone, copy the url of the project thanks to the "clone" button of github and then open a terminal where you want the project to be copied and enter the following command line:

`git clone [url]`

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