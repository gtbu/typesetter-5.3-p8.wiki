Typesettercms has now the [symfony-process](https://github.com/symfony/process) library under [include/thirdparty](https://github.com/gtbu/typesetter-5.3-p8/tree/main/include/thirdparty/process). 

This small library allows concurrent processing of tasks (like compiling) and to execute commands in subprocesses.

Just add a require to the top of the common.php file (will be added as soon as it is used in a Cms - task anyway)