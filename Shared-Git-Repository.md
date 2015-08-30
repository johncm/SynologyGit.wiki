###So how can I set up a Shared Git Repository?

Create a Share Folder.

I've seen some suggestions online where they say to log into the box as root and create a directory under _/volumeX_.  The first problem I see with this is that, at some point, you will need back things up.

>It is easy using DSM to add one more item to you current backup or create a new Backup Set where you can select one or more shares.

The defaults for a new Shared Folder only give access to the _administrators_ group as the default.
Be sure to set the **Hide this shared folder from the "My Networks Places"** checkbox.

>As a quick side task, backup your Shared Folder, remove it and restore it.  You'll notice that the settings are maintained.

Move the demo.git project we created earlier from the homes/admin directory to you new share.

The location of your new share will be different depending on your Synology configuration. My Shared Folder was created on **/volume1** named **git**.

So we will again get the project from our server using the **git clone** command to retrieve it.  
From the temporary directory (tmp) Type:

    git clone ssh://admin@diskstation/volume1/git/demo.git

If you are successful, the command will return with:

>Cloning into 'demo'...  
admin@diskstation's password:

### Giving Access to Others

Since we have already given _user1_ the ability to use the _Git Server_ it is now time to allow access to our new Shared Folder. Whether you choose to use fine-grained control specific to the user or create a new "Developer" group and assign group access, it is up to you.

However, giving access opens up a problem with File Station. Users will be able to view and modify files in the Shared Folder.  To prevent this, open up the _Advanced_ tab for the Share and set the **"Disable Directory Browsing"** checkbox. They will be able to see the Share but not be able to change anything.

###Creating initial repos.

For new repositories simply use what we used earlier:

    git init --bare demo.git

Or for a new project that was already started locally:

    git clone --bare ~/your/repo/path project.git

Zip the directory and move it to the Synology.

Placing them in the correct location any verify the permissions.