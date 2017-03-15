# Team City VCS Authentication

In order to avoid using a developer account to authenticate VCS to git using the username password method, create a account on your active directory that will be used for integration purposes. Assign this account an MSDN license, invite it to your Visual Studio Team Services(VSTS) project and give it the appropriate rights.

The following steps will describe how to enable SSH in Team City and Visual Studio Team Services(VSTS) for VCS authentication.

Generate a private ssh key

1. Open Git Bash
1. Run the command "ssh-keygen -C account@domain.com". Remember the location you specified when prompted. (replace account name with the username of the bot account)

Add the SSH key to Visual Studio Team Services

1. Open VSTS and Log in with the account
1. Click on the profile icon, Navigate to Security and then to SSH tab
1. Navigate to the location where the Key was generated and open the *.pub file in your favorite editor and Copy its contents to clip board.
1. Click "Add" in VSTS, pasting the contents of the SSH key into the window. *ensure you leave no empty lines or spaces at end of key. Save the key.
1. Navigate to Code in VSTS, and click Clone. Select SSH and Copy the clone URL.

Add SSH key to Team City

1. Open Team City, navigate to "Administration" and Click on your project.
1. Navigate to the 'SSH' tab and Click "Upload"
1. Upload the SSH key file generated. *This will be the non .*pub key file

Enable SSH for your project in Team City

1. Navigate to your project, then to the VCS tab and edit your VSC.
1. In the repository/fetch URL paste the SSH clone URL we copied earlier
1. Scroll down to Authentication
1. Select 'Uploaded SSH key' as the authentication method.
1. *It is very important to leave the username field blank here
1. In the SSH key drop down, select your uploaded SSH key.
1. Save your project

Validate your VCS is successfully authenticated.

1. Navigate back to the VCS list for your project.
1. Validate that there are no red error indicators next to your VCS entries.

### Your Team city is now successfully authenticated with your project on Visual Studio Team Services using SSH.