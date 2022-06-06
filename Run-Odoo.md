From the odoo folder in the terminal look for the file called odoo-bin , copy the odoo-bin path and confirm that when you click run, this is the same path in the script path

In interpreter options, you must select the virtual environment you are using, if it does not appear, you must enter files>settings, select python interpreter and in the selection bar that is displayed, you must click on it and select show all , in the window that opens, select the + icon and select the virtualenv that we created earlier

In the Pycharm terminal run the command `~python odoo-bin -s --stop-after-init`

The command will generate a configuration file in the home folder in a hidden way, called `.odoorc`

Move the file to our odoo project with the command `mv .odoorx ~/home/`

Open the Run/Debug configuration and add the parameters 

![Screenshot from 2022-06-06 10-51-03](https://user-images.githubusercontent.com/65577214/172185733-6da460aa-9365-4427-8148-817fef6a6612.png)

