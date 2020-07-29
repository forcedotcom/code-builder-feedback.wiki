Salesforce Code Builder is a web-based integrated development environment that provides all the power and flexibility of Visual Studio Code, Salesforce Extensions for VS Code, and Salesforce CLI in your web browser. Code Builder provides a modern developer experience for all developers, whether you prefer builders or code, or both.

**Note:** We provide Salesforce Code Builder to selected customers through a pilot program that requires agreement to specific terms and conditions. Code Builder is subject to change and isn't generally available unless or until Salesforce announces its general availability in documentation or in press releases or public statements. We can't guarantee general availability within any particular time frame or at all. Make your purchase decisions only on the basis of generally available products and features.

Through Code Builder, access your favorite Salesforce languages and frameworks, such as Apex, Testing and Debuggers, SOQL, Visualforce, Aura, and Lightning Web Components. 

Code Builder is powered by Visual Studio Codespaces, and comes preinstalled with Salesforce Extensions for Visual Studio Code, Salesforce CLI, and Java SE Development Kit 11 (JDK 11). Just add your choice of source control and continuous integration systems.

You can install Code Builder in any supported Salesforce org edition.

# Launch Code Builder
From App Launcher, find and open **Code Builder**. 

If you don't see Code Builder as an option, or you see an empty screen when you launch it, contact your admin to make sure you have the correct license and permission set assigned to you.

# High-Level Developer Workflow
Here is a high-level developer workflow. During the pilot, we'd like to hear feedback on any of these steps.

1. Create a workspace
2. Create or clone a Salesforce DX project
3. Authorize your orgs using the device flow
4. Create a branch
5. Create new code or update existing files
6. Push changes to a test org
7. Push changes to your source control system
8. Deploy your changes to a sandbox or production environment

# Create a Workspace
Create or delete your personal development environment (workspace) in Workspace Manager. A workspace is a complete development environment hosted in the cloud that is already set up for you.

**Important:** You can create only 1 workspace during pilot. You must delete your existing workspace before you can create another one.

1. Click **New Workspace**.
2. Enter a unique and descriptive name that reflects the purpose of your project, then click **Create**. The status changes from `Provisioning` to `Running` once the workspace is completely created.
3. Click **Launch**. 

## Workspace Statuses
**Tip:** Code Builder automatically saves your work as you go. When you close Code Builder and come back, your workspace is in a Suspended state. If you relaunch Code Builder, you see your files in the same state as you left them.

| Status          | Description           |
| -------------   |-----------------------|
| Provisioning    | Code Builder is creating the developer environment. You can launch it and wait for configuration to complete. |
| Running         | The development environment is connected.      |
| Suspended       |  The development environment is disconnected. Just launch it again to reconnect to your development environment. |

## Keep Auto Save Turned On, Deploy on Save Turned Off
**Pilot Limitation:** Keep **Auto Save** turned on, but make sure **Deploy on Save** is turned off during the pilot. 

Code Builder auto-saves your work, by default, every 1000 ms. We recommend keeping Auto Save on so you don't lose any work if you step away for a bit and your workspace becomes suspended. If you turn on Deploy on Save, it would likely cause a constant state of deploying or pushing changes to your default org.  

## Command Palette
The Command Palette provides access to both VS Code and Salesforce Extensions functionality. To access it (⇧⌘P), use any of these methods:
* From the keyboard: `Command+Shift+P` (Mac), `Ctrl+Shift+P` (Windows) 
* Click **Manage** > **Command Palette**
* From the hamburger menu, select **View** > **Command Palette** 

## Terminal Window
Through the Terminal, you can see output from the commands you run via the Command Palette, or you can run Salesforce CLI commands directly from the command line. 

1. From the hamburger menu, select **View** > **Terminal**.
2. In the Output tab, select **Salesforce CLI**.

# Create or Clone a Salesforce DX Project
A Salesforce DX project has a specific structure for organizing source, and it allows you to use Salesforce Extensions for VS Code and Salesforce CLI to deploy and retrieve changes to and from development orgs and, ultimately, deploy your code to your production org. The project configuration file, `sfdx-project.json`, indicates that the directory is a Salesforce DX project. 

If you have an existing repo that's a Salesforce DX project, add the source files to your workspace by cloning the repo, or create a new DX project as a starting point.

**Tip:** We recommend cloning or creating your DX projects in a directory other than the default (SFDX-ENV), such as `/root/workspace`.

To create a basic project from a template for use with org-based development run **SFDX: Create Project with Manifest** from the Command Palette. The [Create a Project from a Manifest](https://developer.salesforce.com/tools/vscode/en/user-guide/development-models/#create-project-with-manifest) instructions give you a good basic starting place.

**See also**

* Salesforce DX Developer Guide: [Project Setup](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_workspace_setup.htm)
* [Salesforce Extensions for VS Code User Guide](https://developer.salesforce.com/tools/vscode/en/user-guide/development-models)

# Open the Project
Once you create a project or clone a repo, open it to see the files and start your work.

1. From the hamburger menu, select **File** > **Open**.
2. Indicate the path to the project.
3. Select the project and click `Enter/Return` (not `OK`).

**Pilot Limitation:** If you select OK, the project doesn't always open the first time and requires multiple attempts. 

**Tip:** Create browser bookmarks for your key projects so you can go directly to your favorite folders.

# Authorize Your Org

For each workspace you create, authorize the orgs you work with using the device flow. The device flow enables you to connect to an org from your remote development environment (workspace) using a device code. Once your orgs are authorized, you can quickly switch between them.

**Pilot Limitations:**
* Don't authorize a Trailhead Playground. Instead, use a Developer Edition org.
* Log in to an org before attempting to authorize it using the device flow. The device flow fails if the org isn't currently opened because it can't identify which org to authorize.
* Because you don't specifically select the org to authorize when using the device flow, close any other orgs for which you don't want to auth.

1. Log in to the org.
    1. Open a new tab in the Code Builder browser window, and indicate the appropriate login URL: `login.salesforce.com` or `test.salesforce.com`.
    2. Log in.
    3. Keep the tabs for the org open.
2. From the Command Palette, run **SFDX: Authorize an Org**. 
    This command sets the authenticated org as the default username that all commands run against.
 
     **Tip:** You can also run the Salesforce CLI command, `force:auth:device:login`, from the Terminal.

3. Select a login URL option.
4. Enter an alias for the org.
5. Copy the device user code from the Terminal Output window. 
6. Click the verification URL, then click **Open**.
7. Paste the device user code, then click **Connect**, click **Allow**, and click **Continue**.

## Verify Your Authorized Orgs
You can see a list of authorized orgs using either of two methods:

 * Click the Org Picker.


    ![Click on org name in Org Picker to select an org.](https://github.com/forcedotcom/try-code-builder-feedback/blob/master/images/org-picker.png)

* In the Terminal, run `sfdx force:org:list`.

```
=== Orgs
     ALIAS  USERNAME                              ORG ID              CONNECTED STATUS
───  ─────  ────────────────────────────────────  ──────────────────  ────────────────
(D)         my-dev-hub@force.com                  00DB0000000c7jiMAA  Connected
     de1    my-dev-org@de1.com                    00D3h000004aBtBEAU  Connected
(U)  de2    my-dev-org@de2.com                    00D3h000004aEs9EAE  Connected
```

## New to Salesforce Developer Tools?

Are you new to VS Code or Salesforce CLI? Want to know more? Check out these Trailhead modules and user guides.

* [Quick Start: Visual Studio Code for Salesforce Development](https://trailhead.salesforce.com/en/content/learn/projects/quickstart-vscode-salesforce)
* [Develop an App with Salesforce CLI and Source Control](https://trailhead.salesforce.com/en/content/learn/projects/develop-app-with-salesforce-cli-and-source-control)
* [Salesforce Extension for VS Code User Guide](https://developer.salesforce.com/tools/vscode/)
* [Salesforce DX Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_intro.htm)
* [Salesforce CLI Command Reference Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference.htm)
* [Org Development Model](https://trailhead.salesforce.com/en/content/learn/modules/org-development-model)

# Run Into Trouble? Got Feedback?

If you encounter any issues using Code Builder, or want to provide other types of feedback, such as initial impressions or feature requests, [file an issue](https://github.com/forcedotcom/try-code-builder-feedback/issues) in the GitHub repo. We want to understand what features and enhancements are important to you. 

