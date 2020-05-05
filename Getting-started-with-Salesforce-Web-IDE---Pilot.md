To get access to the Web IDE, please signup for the pilot program by completing the [pilot intake form](https://docs.google.com/forms/d/e/1FAIpQLSf9SBMHDDvKpoMiAuxGtskoWUdzI4JujNPle8HSG3QBxnLWYg/viewform)

Once your request is approved, you will get an email with Salesforce login credentials to our pilot org.

Login URL: https://trywebide.my.salesforce.com/

After login, go to the app launcher to find and launch "Workspace Manager" application.

Workspace manager lets you perform the following operations:
* Create a new workspace
* View all your existing workspaces
* Launch an existing workspace
* Delete an existing workspace

### Creating a new workspace
Creating a new workspace will take a couple of minutes to provision. The _launch_ button would be visible as soon as the workspace is ready to be launched. 

### Launching an existing workspace
An existing workspace can be launched by clicking the _launch_ button. 
If the workspace is in **RUNNING** state then you would be directly taken to your development environment in the context you were in previously.
If the workspace is in **SUSPENDED** state then you would be taken to a page that would ask you to start the environment which may take a few seconds before you could load the context you were in previously.

### SFDX development
The workspace comes preinstalled with Visual Studio Code Online, SFDX CLI, JDK 11 and the Salesforce DX extensions. Please note that the workspace does NOT have any context to the salesforce org it was launched from. 
You can now follow the instructions [here](https://developer.salesforce.com/tools/vscode/en/getting-started/first-project) to get started with a new SFDX project. 
Please note that you would now have to follow the device flow for authenticating a salesforce org.
* If you are using [CLI](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference_force_auth.htm) you need to run force:auth:device:login command for authentication. 
* If you invoke the "Authorize a DevHub" or "Authorize an Org" command from the command palette the code for device flow code will be displayed on the **OUTPUT** window of VS Code. Please note that you may have to manually open the **OUTPUT** window to get the device authentication code. Make sure you choose "Salesforce CLI" from the picklist.
