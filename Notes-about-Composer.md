# Package from php project

With Composer, it is possible to define a package that will be called as a dependency for other projects. To do so, the best is certainly to think architecture before developing. 
* First think independent elementary features
* Then think connection (interface) between independent features
* It will defines elementary packages that could be assemble together thanks to Composer to form a wider application

For each elementary feature, we will define a package using Composer. We just have to create or edit the composer.json file and to define the name of the package and its dependencies. For example:

`{
    "name": "croak-iot/croak-iot",
    "require": {
        "monolog/monolog": "^1.22",
        "slim/slim": "3.0"
    }
}`

Note that if no repository is specified as in the example above, then the default repository (https://packagist.org/) will be used. In this example, monolog and slim will be installed from Packagist.

The source code should be version controlled in a repository like github with the composer.json file inside

To make this package available in Packagist, it is necessary to submit this repository to Packagist. (see https://getcomposer.org/doc/02-libraries.md)

Once done, this package is now available in giving its name in the "require" field of a composer.json file
For an automatic update when the repository is updated, it is necessary to configure the github repository (https://packagist.org/about#how-to-update-packages)


If we want to reuse this package, one simple solution is to make a release of the project on Github. Creating a project in Github is well described in this [guide](https://guides.github.com/activities/hello-world/).
We commit the whole project with the composer.json file on github and we create a release of the project on Github with a specific tag, for example `1.0`

Once done, we have to copy the [url] address of the repository and to add this link to the composer.json of the new project for which we need to call this release. For example:

`{
    "repositories": [
        {
            "type": "vcs",
            "url": "https://github.com/20centcroak/api-iot.git"
        }
    ],
    "require": {
        "croak-iot/croak-iot": "dev-master"
    }
}`

We open a command line terminal in the directory containing this composer.json file and we use this command line to install all the needed dependencies:

`composer require croak-iot/croak-iot`
