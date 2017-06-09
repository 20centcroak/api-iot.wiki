# Hosting with 1&1
1&1 is a hosting company offering low cost but full service solutions. To make your project available on the web, it is possible to buy a basic pakage from this company and to install you app on its server. 
The fastest way to do so is to use git (see [tools](https://github.com/20centcroak/api-iot/wiki/Tools) for more details) to make a copy of your repository on this server. Using branches will allow the code modification without impact on your web version which should always be from a stable release.

1&1 gives availability of a ssh connection to your domain with all the necessary tools to manage development and production tools. To connect via ssh you can use different ssh clients like putty or mobaWterm

# Installing and configuring MobaXterm
* install the free home edition http://mobaxterm.mobatek.net/download.html
* open a ssh connection by clicking new session and choose the ssh protocol 
  * It is necessary to enter the host name, the user name and the keyword. 
  * Host name and user name are found on the 1&1 website. 
  * Connect to your account and on the home page, you should see a link for a ssh access
![ssh 1and1](https://user-images.githubusercontent.com/23664172/26967494-ba34c148-4cfe-11e7-81ae-cb2036b51f0f.png)
  * Click on this link and you will see the needed details for ssh connection
* enter the details in mobaXterm
* your connection is ready to use. You have access to a command line terminal and you can see your files in the left column. It is easy to edit files with this navigator.

#Cloning your github project in your domain
Now you just have to choose a directory for your project thanks to the ssh command line. And use the usual command to clone your repository in your domain: `git clone [url]`. It will install all the needed file but you still have to manae the dependencies thanks to Composer.

# Install Composer for 1&1
Curl is available in 1&1 via ssh. It is possible to use this tool to install Composer. Just use the following command line:

`curl -sS https://getcomposer.org/installer | /usr/bin/php5.5-cli`

Then you can call Composer to manage dependencies of your project.  You can configure Composer to indicate that this is a production release and not a development environment. 
Still with ssh, go to the directory where the composer.json file is and then use the following command line:

`/usr/bin/php5.5-cli ../composer.phar install`

Now your project is up to date and you web app is working fine!
