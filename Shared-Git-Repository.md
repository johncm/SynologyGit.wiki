###So how can I set up a Shared Git Repository?

Create a Share Folder.

I've seen some suggestions online where they say to log into the box as root and create a directory under _/volumeX_.  The first problem I see with this is that, at some point, you will need back things up.

>It is easy using DSM to add one more item to you current backup or create a new Backup Set where you can select one or more shares.

The defaults for a new Shared Folder only give access to the _administrators_ group as the default.
Be sure to set the **Hide this shared folder from the "My Networks Placed"** checkbox.

Move the demo.git project we created earlier from the homes/admin directory to you new share.

The location of your new share will be different depending on 
Create repository directory in share.
Backup/Restore.
Creating initial repos.
Placing them in the correct location with permissions.