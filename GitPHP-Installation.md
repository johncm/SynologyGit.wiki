[GitPHP](http://www.gitphp.org/)  
>GitPHP is a web frontend for git repositories. It emulates the look of standard gitweb, but is written in PHP and makes use of Smarty templates for customization.

We will need to give access to the Web Service for our **Git Repository** Share.
- In the DSM, go to **Control Panel** -> **Shared Folder** and Click the **Edit** button.
    - In the _Edit Shared Folder gitRepo_ panel _Permissions_ tab:
        - Select the "Local Groups" from the dropdown list.
        - Set the **"Read Only"** checkbox for the "http" group.
    - Press OK.  
The Web Service will now be able to see the Share but not be able to change anything.

We will also need to specify to PHP where our **Git Repository** exists.
- Add the repository Shared Folder to the "open_basedir":
    - In the DSM, go to **Control Panel** -> **Web Services** panel _PHP Setings_ tab:
    - Set the **Customize PHP open_basedir** checkbox.
    - Add your **Git Repository** location to the end of the following field:
        - open_basedir: **:/volume1/gitRepo/** 
    - Press OK.  
PHP will now be able to see the Share.

###[Install GitPHP](http://www.gitphp.org/installation/)

>From the GitPHP Installation Page:  
- Required Configuration  
    1. Set up your config file. In the **config/** directory, copy the example config file, **gitphp.conf.php.example**, to **gitphp.conf.php**.  
    2. Specify the ‘projectroot’ setting. This specifies where your git repositories are - following the previous example, it would be set up as “/volume1/gitRepo/”. This is the only required setting.

This seems straightforward enough, but it actually conflicts with documentation **inside** the **gitphp.conf.php.example** file itself.

Instead:  
- Create an empty **gitphp.conf.php** file in the **config/** directory
- Open the **gitphp.conf.php.example** file:
    - Copy and paste the 'projectroot' section from one file into the other
    - Uncomment the 'projectroot' config variable and set it to '/volume1/gitRepo/'
    - Save the **gitphp.conf.php** file

Now, browse to the new GitPHP Application:
> http://diskstation/gitphp

