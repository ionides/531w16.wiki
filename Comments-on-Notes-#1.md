# Advice for carrying out the github instructions in HW0 on Windows

Here are two emails on this topic. It is encouraged to sign your wiki contributions, but without yet having asked permission for public posting, I am copying these anonymously.

1. I think you are required to create a new SSH key and then add the key to your github account for a windows computer (the instructions are listed in your optional step: [https://help.github.com/articles/generating-ssh-keys/](https://help.github.com/articles/generating-ssh-keys/)). The part that says Your public key has been saved in /Users/you/.ssh/id_rsa.pub is the folder where the key is located. Once you complete the step of adding the key to your github account, then I think you should be able to clone the repository. 

2. I use windows and had access issues when entering the command:
<br>
$ git clone git@github.com:ionides/531w16
<br>
However, I was able to successfully clone the repository with the command:
<br>
$ git clone https://github.com/ionides/531w16
<br>
I encountered a similar issue when cloning the forked repository to my machine; the analagous command using https://... worked. I hope that's helpful. If there are any other issues encountered I'm happy to share more of the process I used.

