#Setting up a "Shared" **git** Repository

[[Setup Instructions for Synology Git Server|Home]]

I've seen some suggestions online where they say to log into the box as root and create a directory under _/volumeX_, assign the proper permissions and hope nothing gets missed.  The first problem I see with this is, at some point, you will need to back things up.

>It is easy using DSM to add one more item to you current backup or create a new Backup Set where you can select one or more shares.  

- Create the repository as a Shared Folder.
    - In the DSM, go to **Control Panel** -> **Shared Folder** and Click the **Create** button.
    - In the _Create New Shared Folder_ panel  _General_ tab, fill in the following fields.
        - Name: **gitRepo**
        - Description: **Git Repository**
    - Be sure to set the **Hide this shared folder from the "My Networks Places"** checkbox.
    - Press OK.  
The defaults for a new Shared Folder only give access to the _administrators_ group as the default.

>As a quick side task, backup your Shared Folder, remove it and restore it.  You'll notice that the settings are maintained.

Now we'll need to populate our new repository with projects.
- Using DSM _File Station_, move or copy the **demo.git** project we created earlier from the **homes/admin** directory to your new Shared Folder **gitRepo**.

The location of your newly created share in the "filesystem" will be different depending on your Synology configuration. Mine was created in **/volume1/** named **gitRepo**.

So we will again retrieve the project from our server using the **git clone** command.  
From the local temporary directory created earlier (tmp/) Type:

    git clone ssh://admin@diskstation/volume1/gitRepo/demo.git

If you are successful, the command will return with:

>Cloning into 'demo'...  
admin@diskstation's password:

### Giving Access to Others

Since we have already given _user1_ the ability to use the _Git Server_ shell, it is now time to allow access to our new Shared Folder. Whether you choose to use fine-grained control specific to the user or create a new "Developer" group and assign group access, it is up to you.

However, giving access opens up a problem with _File Station_ and _Windows File Sharing_. Users will be able to view and modify files in the new Shared Folder. To prevent this in _File Station_:
- In the DSM, go to **Control Panel** -> **Shared Folder** and Click the **Edit** button.
    - In the _Edit Shared Folder gitRepo_ panel _Advanced_ tab:
        - Set the **"Disable Directory Browsing"** checkbox.
    - Press OK.  
They will be able to see the Share but not be able to change anything.

>TODO: Research "Advanced Share Permissions" for _Windows File Sharing_.

###Creating initial repos.

For new repositories simply use what we used earlier:

    git init --bare demo.git

Or for a new project that was already started locally:

    git clone --bare ~/your/repo/path project.git

Zip the directory and move it to the Synology.

Placing them in the correct location any verify the permissions.