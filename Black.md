Tool used for code homogeneity

## Installation

~pip install black

Once installed we have to copy the path in which the program was installed, for that execute the following command that will be in charge of showing the path:

~which black

## Configuration

Once we have the route, the next thing we will do is:

1. Go to settings

1. Go to tools
1. click on the "+"
1. Add the name you want for the tool
1. In program we will put the route that we copied previously
1. In arguments: `~$FilePath$`
1. In working directory: `~$ProjectFileDir$`
1. After this, in the same settings window, this time we will go to Keymap
1. We will select externals tools > externals tools > black(right click)
1. We will select the option to add a new key combination, ex: ctrl + ,
1. Apply changes and save