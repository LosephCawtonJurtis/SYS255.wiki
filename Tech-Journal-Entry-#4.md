Securing SSH - https://www.a2hosting.com/kb/getting-started-guide/accessing-your-account/disabling-ssh-logins-for-root
in the etc/ssh/sshd.config file alter #PermitRootLogin yes to no and add #AllowUsers sudojoseph this makes it so that you can no longer ssh into the root user but adds the ability to ssh into the alternative user because other wise it would make it impossible to log in.

Linux File Permissions [[Linux Command Line]]

In this assignment we worked on adding users and groups and altering permissions of both.
we used useradd, groupadd, and mkdir to create the pieces then we used chgrp, usermod, and chmod especially to edit the permissions of those groups, users, and files.

the process went as useradd to create charlie, fred, bob, and alice as users. Something to note, every time a user is added a group named after them is created along side them, this is useful later. After this we create the mkdir command to create marketing and management under the root directory. After this using usermod -aG we can add fred and bob to marketing and alice to management and charlie to nothing because fuck charlie. After that the next step is to use chgrp to make management fall under the management group and the same for marketing. after this we echo a command into a file using > to create the necassary files under marketing and management. From here the primary goal for the rest of the assignment is to chmod the files and directories until each has the desired permissions

notes- less command -less is more in the ~ directory use less .bash_history to see the history in a navigate-able way which is just unbelievably useful. 

