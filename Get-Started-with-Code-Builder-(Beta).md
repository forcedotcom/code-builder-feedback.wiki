Salesforce Code Builder is a web-based integrated development environment that provides all the power and flexibility of Visual Studio Code, Salesforce Extensions for VS Code, and Salesforce CLI in your web browser. Code Builder provides a modern developer experience for all developers, whether you prefer builders or code, or both.

Through Code Builder, access your favorite Salesforce languages and frameworks, such as Apex, Testing and Debuggers, SOQL, Visualforce, Aura, and Lightning Web Components, in addition to some rich developer tools such as debuggers for Apex, Linting. All the cloud without having to worry about downloading software, setup, or machine specs.

**Note**: We provide Salesforce Code Builder to customers through a Beta program that requires agreement to specific terms and conditions. Code Builder is subject to change and isn't generally available unless or until Salesforce announces its general availability in documentation or in press releases or public statements. We can't guarantee general availability within any particular time frame or at all. Make your purchase decisions only on the basis of generally available products and features. 

You can install Code Builder in any supported Salesforce org edition.

# Don’t Forget to Save Your Work
Working in the cloud has its advantages. There are some differences though. Unlike working on a desktop where you save your files to a local machine, you must either deploy your changes to your org, or commit them to source control to save your work. Remember to do this before you close the Code Builder tab on your browser so you don’t lose your work.


# Important Considerations for Code Builder Beta
We have capped usage for beta at 20 hours for a maximum of 30  days. We highly recommend that you save your work and close the browser tab that is running Code Builder to stop the usage clock when you aren’t using Code Builder. 


# Let’s Get Started
In this guide we’ll introduce you to the Code Builder user interface, and walk you through achieving a couple of simple development tasks using Code Builder. To get started you’ll do the following:
1. Create a Code Builder Environment.
2. Create a Salesforce DX project.
3. Connect to your Org by logging in.
4. Now you’re ready to use Code Builder.

# Connect to Your Dev Environment
1. From the App Launcher, find and open **Code Builder**.
(If you don't see Code Builder as an option, or you see an empty screen when you launch it, contact your admin to make sure you have the correct license and permission set assigned to you.)
2. Start setting up your Code Builder environment. Click “Get Started”.
3. Click “New Project to create a new Salesforce DX project.
4. Give your project a name and choose “Standard” for project type.

Following steps involve connecting an Org to your Code Builder environment. You can choose to connect to a Salesforce Org or a Sandbox Org (`test.salesforce.com`).

1. Go through the standard Salesforce login rituals and give Code Builder access to your org. Click **Allow**.
2. After you’ve successfully connected to your org, click **Next**.
3. Choose an alias (nickname) for your org. If you work on many orgs, make sure the nickname helps you identify the org quickly in the future. 
4. Your new Code Builder environment is now available on your dashboard.
5. Click **Launch** to launch Code Builder in a new tab. 
6. Now sit back and relax for a few minutes while Code Builder creates and configures your workspace. Code Builder might take a minute (well, currently  x-y minutes) to start up when it initially sets up.

**Tip**: Once you have created your Code Builder environment, just Launch your Code Builder environment from the dashboard at any time, or bookmark it for fast access.

# Let's Take A Quick Tour
You’re now in your developer environment in Code Builder. Code Builder has VS Code’s rich IDE plus it gives you easy access to cool Salesforce development-specific tools through the Salesforce extension pack. Let’s take a quick tour and get to know the lay of the land. Your screen looks something like this:


![code_builder_ui](https://user-images.githubusercontent.com/57969266/160668797-40aa00b7-c672-481c-8b3d-3a80305b33de.jpg)

The Code Builder user interface is divided into five main areas.

**Activity Bar**: Located on the left-hand side and it contains iconic buttons to switch between different views. For instance, the Explorer view is active in the above picture.
**Side Bar**: Contains different views like the Explorer to assist you while working on your project. For example, you can see the Explorer view active in the above image which lists the files in a file structure of your project.
**Editors**: The main areas to edit your files. You can open as many editors as you like side by side, vertically and horizontally.
**Panel**: Shows output or debug information, errors and warnings, or an integrated terminal. You can choose the output you want to display.
**Status Bar**: Shows information about the opened project and the files you’re editing. This is where you can also see the org you’re working against. 

# Get To Know Your Org – Use the Org Browser
Take a closer look at the activity bar and notice a cloud icon. This is the Org Browser. It’s a part of the Salesforce Extension Pack. It helps you browse and retrieve metadata from your org without having to use a manifest file. The Org Browser is available only in non source-tracked orgs such as sandboxes or developer edition orgs. You can retrieve the metadata source into your local project. 

**More Information**: You can find more information about the [Org Browser](https://developer.salesforce.com/tools/vscode/en/user-guide/org-browser) in the Salesforce Extension Pack documentation.


![org_browser](https://user-images.githubusercontent.com/57969266/160671790-13f782da-b16e-4552-94e4-f72e41eaac93.jpg)

Click Org Browser and scroll down to **Custom Objects**. The first object you see is Account. You can view the metadata of the **Account** object (and do a few more cool things, but we’ll get to those in a bit). 

# Use SOQL Builder to Build and Run your First Query

Code Builder comes preloaded with everything you need, to build and run a SOQL query as a part of the Salesforce extension pack. 

Let’s build and run a simple SOQL query on the Account object:

1. Press Ctrl+Shift+P (⇧⌘P)  to view the command palette.
2. Type “SOQL” in the search box and then select the **SFDX: Create Query in SOQL Builder** command.
3. Select  the following:

    a. **Account** Object in **From** field.

    b. **BillingState** and **NumberofEmployees** in **Fields**.

    c. Press **Run Query** to run this simple SOQL Query on your org.

4. You’re prompted to save your changes if you close the untitled file. 
5. Save the changes to a file using a “.soql” extension.
6. Let’s rerun the saved query – Right click the file and select **Open With…** then select SOQL Builder.
The file opens in SOQL Builder and you can rerun or edit the query as you wish.

**More Information**: For more information about building complex queries and much more see the  [SOQL Builder](https://developer.salesforce.com/tools/vscode/en/soql/soql-builder) in the Salesforce Extensions for Visual Studio Code documentation.

# Connect to a Different Org
During the course of development, you'll use different types of orgs for different stages. For example, it's common to use a Developer sandbox or Development Edition org during the development phase, and move to other sandbox types for integration, testing, and staging. Eventually, you'll deploy your changes to a production org. You can connect Code Builder to any of these orgs to deploy or retrieve metadata.

To log into an org:

1. From the command palette run **SFDX: Authorize an Org**.
2. Select either sandbox for the login URL (`test.salesforce.com`) or a developer org if you have access to one.
3. Enter an alias for the org, for example, dev_pro_sandbox or my_playground.
4. Log in with the relevant username and password.
5. You’re now connected to your org, and its name is visible in the status bar at the bottom.
6. Once you authorize an org, we create a connected app that takes care of future authorizations so you don't have to continually log in. Just click the org’s name and then choose the previous org from the list.	


# Run Into Trouble? Got Feedback?

If you encounter any issues using Code Builder, or want to provide other types of feedback, such as initial impressions or feature requests, [file an issue](https://github.com/forcedotcom/try-code-builder-feedback/issues) in the GitHub repo. We want to understand what features and enhancements are important to you. 

