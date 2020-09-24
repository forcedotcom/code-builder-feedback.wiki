Salesforce Code Builder is a second-generation (2GP) managed package that you can install in any supported Salesforce org edition. When you were invited to participate in the pilot, you received the installation URL and installation key. A user with admin privileges for the target org can install and configure Code Builder. 

**Available in:** Lightning Experience

**Available in:** All editions except **Essentials**

**Note:** We provide Salesforce Code Builder to selected customers through a pilot program that requires agreement to specific terms and conditions. Code Builder is subject to change and isn't generally available unless or until Salesforce announces its general availability in documentation or in press releases or public statements. We can't guarantee general availability within any particular time frame or at all. Make your purchase decisions only on the basis of generally available products and features.

# Salesforce Employees

These installation and configuration steps are for our external customers. Your org is already configured for you, so you can skip ahead and just [get started](https://github.com/forcedotcom/try-code-builder-feedback/wiki/Get-Started-with-Code-Builder-(Pilot)).

# High-Level Installation Workflow

Here's the high-level installation workflow.

1. (If necessary) Set up and deploy a My Domain subdomain in the target org.
1. (If necessary) Enable Chatter Settings.
1. Install Code Builder from the link provided in the Welcome email.
1. (If necessary) Add Code Builder users to the org. 
1. Assign the license to Code Builder users.
1. Assign the CodeBuilder permission set to all Code Builder users.

# Enable Chatter Settings
**Pilot limitation:** Sometimes, you can't install the Code Builder package unless Chatter Settings is enabled.

1. From Setup, enter `Chatter Settings` in the Quick Find box, then select **Chatter Settings**. If Chatter Settings is already enabled, you're ready to install the package.
1. Click **Edit**.
1. Under Chatter Settings, click **Enable**, then **Save**. 

# Install the Code Builder Package 

Developers require access to the org in which Code Builder is installed. Although you can install Code Builder in almost any org, we recommend you install it in an org where your developers already have Salesforce accounts, or one where you want to add developer users.

1. (If necessary) Set up and deploy a My Domain subdomain in the target org.
2. Click the installation URL in the welcome email.
3. Provide the installation key, then select **Install for All Users**.
4. Click **Install**.
5. Grant access to third-party web sites, and click **Continue**.
6. When the installation is complete, click **Done**. Code Builder appears as an installed package.

**See also**

Salesforce Help: [Set up a My Domain Subdomain](https://help.salesforce.com/articleView?id=domain_name_setup.htm)

# Add Code Builder Users
Create a user account for any new developers who are going to use Code Builder. If all Code Builder users already have Salesforce accounts, you can skip this step. 

**See also**

Salesforce Help: [View and Manage Users](https://help.salesforce.com/articleView?id=admin_users.htm)

# Assign the Code Builder License to Users
Assign the license to up to 10 Code Builder users so they can launch and use the Code Builder app. Admins also require a license to use the app. If you'd like to submit a request for more licenses, contact `claire.bianchi@salesforce.com`.

1. From Setup, enter `Installed Packages` in the Quick Find box, then select **Installed Packages**.
2. Next to Code Builder, click **Manage Licenses**. 
3. Assign the license to the Code Builder users.

**See also**

Salesforce Help: [Assigning Licenses for Installed Packages](https://help.salesforce.com/articleView?id=distribution_assigning_user_licenses.htm)

# Assign the CodeBuilder Permission Set to Users
Next, assign the CodeBuilder permission set to any non-admin users.

1. From Setup, enter `Permission Sets` in the Quick Find box, then select **Permission Sets**.
2. Click **CodeBuilder**, then **Manage Assignments**.
3. Click **Add Assignments**.
4. Assign the perm set to all Code Builder users.

**See also**

Salesforce Help: [Manage Permission Set Assignments](https://help.salesforce.com/articleView?id=perm_sets_manage_assignments.htm)

# Inform Your Developers
We need each developer's GitHub credentials. Send them this [survey](https://store.salesforce.com/surveys/survey/runtimeApp.app?invitationId=0Ki0M0000000Azc&surveyName=code_builder_pilot_participant_intake_form&UUID=df422b39-bc41-4747-aede-f971d3f650b7) so we have the information we need to provide access to the Code Builder repo. The repo is where developers can provide feedback and access the user documentation. This repo is private; only pilot participants and Salesforce employees have access to it.

# Run Into Trouble? Got Feedback?
If you have any problems installing or configuring Code Builder, want to provide other types of feedback, or suggest new features, you have two ways to contact us. 

If you provided us with your GitHub credentials (by completing this [form](https://store.salesforce.com/surveys/survey/runtimeApp.app?invitationId=0Ki0M0000000Azc&surveyName=code_builder_pilot_participant_intake_form&UUID=df422b39-bc41-4747-aede-f971d3f650b7)), enter an issue here:

https://github.com/forcedotcom/try-code-builder-feedback/issues

If you don't have a Github account or don't want one, you can send feedback to the Code Builder Product Manager at `claire.bianchi@salesforce.com`.

# Next Steps
 
[Get Started with Code Builder](https://github.com/forcedotcom/try-code-builder-feedback/wiki/Get-Started-with-Code-Builder-(Pilot))



