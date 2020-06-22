Salesforce Code Builder is a web-based integrated development environment that provides all the power and flexibility of Visual Studio Code, Salesforce Extensions for VS Code, and Salesforce CLI in your web browser. Code Builder provides a modern developer experience for all developers, whether you prefer builders or code, or both.

**Note:** We provide Salesforce Code Builder to selected customers through a pilot program that requires agreement to specific terms and conditions. Code Builder is subject to change and isn’t generally available unless or until Salesforce announces its general availability in documentation or in press releases or public statements. We can’t guarantee general availability within any particular time frame or at all. Make your purchase decisions only on the basis of generally available products and features.

Through Code Builder, access your favorite Salesforce languages and frameworks, such as Apex, Testing and Debuggers, SOQL, Visualforce, Aura, and Lightning Web Components. 

Everything you need is already included. Code Builder is powered by Visual Studio Codespaces, and comes preinstalled with Salesforce Extensions for Visual Studio Code, Salesforce CLI, and Java SE Development Kit 11 (JDK 11). Just add your choice of source control and continuous integration systems.

You can install Code Builder in any supported Salesforce org edition.

# Launch Code Builder
From App Launcher, find and open **Code Builder**. 

If you don't see Code Builder as an option, or you see any empty screen when you launch it, contact your admin to make sure you have the correct license and permission set assigned to you.

# High-level Developer Workflow
Here is a high-level developer workflow. During the pilot, we'd like to hear feedback on any of these steps.

1. Create a workspace
2. Create or clone a Salesforce DX project
3. Authorize your orgs using the device flow
4. Create a branch
5. Code!
6. Push changes to a test org
7. Push changes to your source control system
8. Deploy your changes to a sandbox or production environment

# Create a Workspace
Create or delete your development environments in Workspace Manager. A workspace is a complete development environment hosted in the cloud that is already set up for you.

1. Click **New Workspace**.
2. Enter a unique and descriptive name that reflects the purpose of your project, then click **Create**. The status changes to `Provisioning` and is completely created when you see a status of `Running`.
3. Click **Launch**. 

## Workspace Statuses
**Tip:** Code Builder automatically saves your work as you go. If you close Code Builder and it goes to a Suspended state, when you navigate back to those files, you’ll see your files in the same state as you left.

| Status          | Description           |
| -------------   |-----------------------|
| Provisioning    | Code Builder is creating the developer environment. You can launch it and wait for configuration to complete. |
| Running         | The development environment is connected.      |
| Suspended       |  The development environment is disconnected. Just launch it again to reconnect to your development environment. |

## Deploy on Save
**Pilot Limitation:** Don’t turn on Deploy on Save. 

Code Builder auto-saves your work, by default, every 1000 ms. So, Deploy on Save would likely cause a constant state of deploying or pushing changes to your default org. Although you can turn off Auto Save, we recommended keeping it on so you don’t lose any work if you step away for a bit and your workspace becomes suspended.

## Terminal Window
Through the Terminal, you can see output from the commands you run via the Command Palette, or you can run Salesforce CLI commands directly from the command line. 

* From the hamburger menu, select **View** > **Terminal**.
* In the Output tab, select **Salesforce CLI**.

## Command Palette
The Command Palette provides access to both VS Code and Salesforce Extensions functionality. To access it (⇧⌘P):
* From the keyboard: `Command+Shift+P` (Mac), `Ctrl+Shift+P` (Windows) 
* Click **Manage** > **Command Palette**
* From the hamburger menu, select **View** > **Command Palette** 

