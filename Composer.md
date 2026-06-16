Typesettercms 5.3.2 contains a composer.json. The composer.json file in this project was primarily for autoloading the project's own files, not for managing external dependencies. 

[Composer](https://getcomposer.org/doc/00-intro.md) connects to [Packagist](https://packagist.uihtm.com/packages/gtbu/) !

Here are two common ways to [install](https://github.com/gtbu/Typesetter5.2/wiki/Installation) Typesetter5 using Composer:

* Option 1: Using create-project (Recommended)

This is the standard Composer command for starting a new project. It will download the repository into a new directory.
    Open your terminal and navigate to the directory where you want to install your project. Run the following command:
````          
composer create-project gtbu/typesetter-5.3-p8 your-project-name --prefer-dist` 

(composer create-project gtbu/typesetter-5.3-p8)

composer require gtbu/typesetter-5.3-p8  (Here you must be with ssh in the installation-directory)
````
Replace your-project-name with the desired directory name for your project.

The --prefer-dist flag downloads the zipped version of the project, which is generally faster.

Follow the on-screen instructions. After the files are downloaded, Composer will run the scripts defined in the composer.json, which will display a success message.

**If Composer asks for sudo**, it is usually due to one of these two reasons:

Point A: You are in a directory (e.g., /var/www/html) owned by the root user, but you are logged in as a normal user.(:  cd /var/www/html/my-project)

Point B: Your Composer cache (~/.composer) is owned by root because you previously used sudo composer.

* Option 2: Cloning the Repository and Installing

This method involves manually cloning the Git repository and then running Composer.

Open your terminal and navigate to the directory where you want to install your project.

Clone the repository:
````    
  git clone https://github.com/gtbu/Typesetter-5.3-p8.git your-project-name
````
Replace your-project-name with the desired directory name for your project.

Navigate into the newly created project directory:
````    
  cd your-project-name
````
Install with Composer:
````      
  composer install
````  
This command will read the composer.json file and set up the autoloader.

* After Installation 

Regardless of the method you choose, the final installation steps are the same and are done through your web browser. 

* As the project's README.md file states:     Upload the extracted contents to your server.

Using your web browser, navigate to the folder where you uploaded the files.

Complete the installation form and submit.

In summary, while you can use Composer to download and set up the initial file structure and autoloader, the core installation of this Typesetter fork is a manual process that is completed through the web interface.

## PSR-4 errors
There are several reasond why composer may show PSR-4 errors : 
PSR-4 is an autoloading standard that maps namespaces to directories, allowing classes to be loaded automatically.  
* Missing Namespace: The code does not declare a namespace. PSR-4 requires classes to be within a namespace to prevent naming conflicts and organize code.
* File Naming Convention: The filename  does not match the class name as required by PSR-4. The standard dictates that the filename must match the class name exactly (case-sensitively) and end with a .php extension. 
*  Directory Structure: PSR-4 uses a directory structure that mirrors the namespace structure. For example, a class with the fully qualified name MyVendor\MyPackage\MyClass would be located in a file at a path like /path/to/project/src/MyPackage/MyClass.php, where MyVendor is mapped to the src directory. The file in question is located in include/thirdparty/, which does not correspond to any namespace.