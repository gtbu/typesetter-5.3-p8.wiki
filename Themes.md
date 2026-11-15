Most of the inbuilt [themes](https://github.com/gtbu/Typesetter5.2/wiki/Theme-Dev-%E2%80%93-Layouts) are based on Bootstrap.

1. The inbuilt Less-Compiler can handle Bootstrap 3 

2. The inbuilt Scssphp-Compiler can handle Bootstrap 3 to 5.3 : 

***

** Bootstrap 4 - Theme : This theme can be adjusted directly in the site : Right top corner "Layout-Editor" (colors - small mode etc.) The content of the editable areas _Header Contact_  and _Header Social Media_ stands  in the InstallCheck.php of the theme and in 'include/install.Tools.php and after Cms-installation in 'data\_extra\Header_SocialMedia\page.php'. The newest version uses [local fonts](https://github.com/gtbu/Typesetter5.2/wiki/Fonts).  The old version had inbuilt [Fontawesome 4.7](https://github.com/gtbu/typesetter-5.3-p8/wiki/Fontawesome) - the newest version has also Bootstrap icons (also for Header social Media - Icons)

** Bootstrap5  - Theme : This new update of the Bootstrap4-theme is still in beta.

** Bootstrap 5.3 multi : This theme has a multi-dropdown and an offcanvas - sidebar . It is an example of use of the ScssPHP compiler with Bootstrap 5.3 


***

(In some cases in [Line 137](https://github.com/gtbu/Typesetter-5.3-p8/blob/main/themes/Bootstrap5.3_mult/template.php#L137) the string position-absolute should be replaced with position-relative, if the footer hangs in the middle of the side)