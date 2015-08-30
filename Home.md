##Welcome to the SynologyGit wiki!

>**From the Synology _Git Server_ Help:**  
Git is an open source distributed version control system, which allows you to maintain software source code, documents or any type of file on a computer with speed and efficiency. With Git, you can collaborate with different groups of people simultaneously with relative ease.

On your [Synology Diskstation](https://www.synology.com/) install the *Git Server*.

Once it has been installed you can find instructions for how to set up and configure your Diskstation by using the DSM Help.  Go ahead, try, I'll wait...

There are a few assumptions they make about what one might know about their DiskStation and about Git. I will try to lead you through my thoughts and understanding.

###So great, now I have Git Server installed. How do I get to it?
Following the instructions from the Help, you will be using SSH:
>**From the Synology _Git Server_ Page:**  
Log into DSM using an account with administrative privileges. Go to Control Panel > Terminal and enable SSH service.

***

Hold on one second there Bub, I'm just going to give every user on my system the ability to log in and [run amok](https://en.wikipedia.org/wiki/Running_amok) on my nice new server that I spent all this time setting up? Full Access to My Shares, that I carefully, painfully, configured scrutinizing each and every level of access?

No, not really. Synology knew that that would create chaos.
>**From the Synology _Terminal_ Page's Notes:**
* SSH/Telnet only support logging into the system with root or admin accounts.

***

For these instructions, I'll be using the _admin_ account for access to the server. By default, the root and admin account have the ability to use the _git_ once _Git Server_ is installed. We'll talk about giving others access a little later. I'll assume for now that you have some git client installed on your favorite OS ready to go. I won't be giving instructions as to how to use _git_, _cloning_, _branching_, _commits_ or _merging_.
You'll also need and SSH client. Again, no instructions. I'm sure you can find what you need, [here](http://google.com).

***

Let's start by making a *repo*sitory. I'll be using **diskstation** as a server name, so replace it where necessary. From the command line, type:

    ssh admin@diskstation

Acknowledge the new connection, if needed, and provide a password. This will drop us right into the home directory of the admin user. Go ahead and create a repository there. Simply type:

    git init --bare demo.git

That's it. Now log out (**exit**) and return to the client machine.

So now we want to get it from our server. We use the **git clone** command to retrieve it using _ssh_. Just to be safe, create a temporary directory and navigate into it. Type:

    mkdir tmp; cd tmp
    git clone ssh://admin@diskstation/~/demo.git

If you are successful, the command will return with:

>Cloning into 'demo'...  
admin@diskstation's password:  
warning: You appear to have cloned an empty repository.

Following best practices, navigate into your new project directory, create a branch, make some modifications and commit them and then merge them back into _master_. You might want to start by adding a README and a .gitignore file to start with.

You're now ready to _push_ those changes to the repository on the server. Simply type:

    git push

What about all that other stuff? The user name. The server. And where it is supposed to put all my changes? 

All that is configured within the project when we performed the _clone_. Simple. Effective.

***

Something's wrong! I got:
>No refs in common and none specified; doing nothing.  
Perhaps you should specify a branch such as 'master'.  
fatal: The remote end hung up unexpectedly  
error: failed to push some refs to 'ssh://admin@diskstation/~/demo.git'

So, you didn't listen to me and tried to push back to the server repository _without_ any changes? The key indicator is the phrase "do nothing" in the first line.

***

Now, I promised I would talk about letting others in on the fun. The Synology _Git Server_ package includes an interface that allows the administrator to select those users that can use _git_.

>**From the Synology _Git Server_ Page:**  
Launch the Git package. Select users to provide them with the ability to check in and check out files from the repository.
