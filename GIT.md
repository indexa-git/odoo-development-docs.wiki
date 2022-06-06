## GIT and Github

1. Install git in your operating system

1. Run the commands:

	* `git config --global user.name "Your_name"`

* 	`git config --global user.email "github_email"`

1. Configurate the SSH running the following command `~ssh-keygen -t rsa -C "your_email@example.com"`

1. Open the terminal in home, enter the hidden `.ssh` folder, cd .ssh and view the file with the command `cat id_rsa.pub`

1. Copy the text that is presented to us in the terminal

1. Open Github on your web explorer

1. Settings

1. SSH and GPC key

1. Create a new SSH

1. Paste the text copied in the terminal

1. Save

## Pull Request

Indicates that changes are under review or in progress, waiting to be evaluated to see if they can be merged now, the description of these must be specific about what they are trying to achieve

After having made a `git push` to the commits that we had, the next time we enter github and access the repository, the option to make a pull request will appear, in this we will indicate a title as descriptive as possible and a detailed description of the changes that I made

If the pull request is approved to merge, the next thing team members have to do is perform a `git pull` this will take care of bringing the changes to the original branch to our repositories
