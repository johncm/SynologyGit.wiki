##Welcome to the SynologyGit wiki!

>**From the Synology _Git Server_ Help:**  
Git is an open source distributed version control system, which allows you to maintain software source code, documents or any type of file on a computer with speed and efficiency. With Git, you can collaborate with different groups of people simultaneously with relative ease.

On your [Synology Diskstation](https://www.synology.com/) install the *Git Server*.

Once it has been installed you can find instructions for how to set up and configure your Diskstation by using the DSM Help.  Go ahead, try, I'll wait...

There are a few assumptions they make about what one might know about their DiskStation and about Git. I will try to lead you through my thoughts and understanding.

###So great, now I have Git Server installed. How do I get to it?
Following the instructions from the Help, you will be using SSH:
>**From the Synology _Git Server_ Help:**  
Log into DSM using an account with administrative privileges. Go to Control Panel > Terminal and enable SSH service.

***

Hold on one second there Bub, I'm going to give every user on my system the ability to log in and [run amok](https://en.wikipedia.org/wiki/Running_amok) on my nice new server that I spent all this time setting up? Full Access to my system that I carefully, painfully, configured scrutinizing each and every level of access?

No, not really. Synology knew that that would create chaos.
>**From the Synology _Terminal_ Help Notes:**
* SSH/Telnet only support logging into the system with root or admin accounts.

***

For these instructions, I'll be using the _admin_ account for access to the server. By default, the root and admin account have the ability to use the _git_ once _Git Server_ is installed. We'll talk about giving others access a little later. I'll assume for now that you have some git client installed on your favorite OS ready to go. I won't be giving instructions as to how to use _git_, _cloning_, _branching_, _commits_ or _merging_.
You'll also need and SSH client. Again, no instructions. I'm sure you can find what you need, [here](http://google.com).

***

Let's start by making a **project** on our server. I'll be using "**diskstation**" as a server name, so replace it where necessary. From the command line, type:

    ssh admin@diskstation

Acknowledge the new connection, if needed, and provide a password. This will drop us right into the home directory of the admin user. Go ahead and initialize a new _git_ project there. Simply type:

    git init --bare demo.git

That's it. Now log out (**exit**) and return to the client machine.

So now we want to get the project from our server. We use the **git clone** command to retrieve it using _ssh_. Just to be safe, create a temporary directory and navigate into it. Here we use "admin" specify the user and "~" to indicate that the repository will be found in the user's HOME directory. Type:

    mkdir tmp; cd tmp
    git clone ssh://admin@diskstation/~/demo.git

If you are successful, the command will return with:

>Cloning into 'demo'...  
admin@diskstation's password:  
warning: You appear to have cloned an empty repository.

Following _git_ best practices, navigate into your new project directory, create a branch, make some modifications and commit them and then merge them back into the local _master_ branch. You might want to start by adding a README and/or a .gitignore file to the project.

You're now ready to _push_ those changes in the local _master_ branch to the _master_ branch of the repository on the server. Simply type:

    git checkout master
    git push -u origin master

The name of our remote is origin and the default local branch name is master. The -u tells _git_ to remember the parameters, so that next time we can simply run **git push** and _git_ will know what to do.

What about all that other stuff we had to specify before? The user name. The server. And where it is supposed to put all my changes? 

All of that is configured within the project as _origin_. It was saved when we performed the _clone_. Simple. Effective.

***

Something's wrong! I got:
>No refs in common and none specified; doing nothing.  
Perhaps you should specify a branch such as 'master'.  
fatal: The remote end hung up unexpectedly  
error: failed to push some refs to 'ssh://admin@diskstation/~/demo.git'

So, you didn't listen to me and tried to push back to the server repository _without_ any changes? The key indicator is the phrase "do nothing" in the first line.

***

Since we are done with the project and have it safely stored in our repository, let's remove it. From the _tmp_ directory, type:

    rm -rf demo (or whatever your system uses to remove a directory)

Now, I promised I would talk about letting others in on the fun. The Synology _Git Server_ package includes an interface that allows the administrator to select those users that can use _git_.

>**From the Synology _Git Server_ Page:**  
Launch the Git package. Select users to provide them with the ability to check in and check out files from the repository.

###Ok, What did I just do?

To prevent the issue we mentioned earlier of allowing all users access to the system when the _SSH_ service is enabled, Synology creates records for new users in the /etc/passwd file which look something like this:

    admin:x:1024:100:System default user:/var/services/homes/admin:/bin/sh
    guest:x:1025:100:Guest:/var/services/homes/guest:/sbin/nologin
    user1:x:1026:100:First User:/var/services/homes/user1:/sbin/nologin

I won't go into the specifics of how the UNIX systems use this file except to point out the final "entry" in the record. Simply stated, the _guest_ and _user1_ users are prevented from logging into the system (**/sbin/nologin**) because they are not provided with an initial _shell_ (**/bin/sh**).

Currently, the _Git Server_ interface alters the /etc/passwd entry for each user you have selected by changing it to (**/var/packages/Git/target/bin/git-shell**), the _git shell_:

    user1:x:1026:100:First User:/var/services/homes/user1:/var/packages/Git/target/bin/git-shell

Now, user1 can only use the SSH connection to push and pull Git repositories and can’t shell onto the machine. If you try:

    ssh user1@diskstation

you’ll see a login rejection like this:  
>fatal: Interactive git shell is not enabled.  
hint: ~/git-shell-commands should exist and have read and execute access.  
Connection to diskstation closed.
 
So, let's work with our demo project and pretend that _user1_ is assisting us with the maintenance of the code. From our _tmp_ directory, type:

    git clone ssh://user1@diskstation/var/services/homes/admin/demo.git

You'll notice two things have changed:

1. _user name_, before the @, has changed from admin to user1. We will be using user1's credentials to authenticate and retrieve the project.  
2. the location of the repository now needs to be specified. So instead of using "~" to specify the user's HOME directory, we use the full path from the /etc/passwd file.

>Cloning into 'demo'...  
user1@diskstation's password:  

The project has been successfully cloned using user1's credentials.

###How can user1 do that? Is nothing sacred?

>**From the Synology _Advanced User Settings_ Page:**  
Enable user homes to create a personal home folder for each user, except for guest. All users can access their own home folder via CIFS, AFP, FTP, or File Station.  
Users belonging to the administrators group can access all personal folders located in the homes default shared folder. The name of home folder is the same as the user account.  

>To modify advanced user settings, you can go to Control Panel > User > Advanced.  
To enable the user home service:  
    1. Check Enable user home service.  
    2. If there are multiple volumes, select where you want the homes folder to be stored.  
    3. Click Apply.

Notice it doesn't mention anything about _SSH_ access.

The default permissions of the "homes" share allows members of the same group, in this case "users", the ability to read from other user's "home" directory.  You'll notice that if you try the _git push_ described above, it will fail.

Let's move to the next section and see how, in my opinion, to create a [shared Repository](Shared Git Repository).