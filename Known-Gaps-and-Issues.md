This page contains known gaps and issues for the Code Builder beta.

### No marketplace
There is no marketplace exposed for Code Builder beta.  The full Salesforce extension pack and other community extensions are preloaded for you. 

### Welcome to Code Builder page seems incomplete
You're right, it isn't quite done yet!  We welcome feedback on what's there, but know there's missing content and some links to resources don't go anywhere yet.  

### LWC Local Development doesn't not work (including Mobile Preview)
You will see an error when trying to use a `Preview component...` command.  Workaround: Deploy to the org to view the component

### Functions - Typescript & Javascript only for beta
Functions tooling is available for Typescript or Javascript at this time.  Workaround to write a Function in Java, check out our extensions on VS Code.

### Can't import an existing project using a GitHub SSH URL

When you import an existing GitHub project, Code Builder clones the project into the environment you create. To clone a project using SSH you need an SSH key that is recognized by GitHub in the Code Builder environment, and Code Builder cannot create one for you. 
To use SSH with Code Builder, create a new project from scratch using the empty template, just to get you into your new environment. When you reach your new environment, use the terminal to follow the instructions found here (https://docs.github.com/en/authentication/connecting-to-github-with-ssh) to configure the Code Builder environment for SSH access. Clone your project from GitHub, and use the File menu to open your project folder in the Code Builder environment.

### Can’t I import an existing GitHub Enterprise project?

When you import an existing GitHub project, Code Builder clones the project into the environment you create. If the project is in a private repository, Code Builder can obtain a GitHub token on your behalf in order to access the repository. Code Builder is able to do this because it is a trusted authentication application for GitHub, However, if your organization uses GitHub Enterprise, the on-premises version of GitHub, Code Builder is not known to your GitHub server, and therefore cannot obtain a token on your behalf. 
To use GitHub Enterprise with Code Builder, create a new project from scratch using the empty template, just to get you into your new environment. When you reach your new environment, use the terminal to configure git credentials (https://git-scm.com/docs/gitcredentials) to your GitHub Enterprise server. Clone your project, and use the File menu to open your project folder in the Code Builder environment.




