This page contains known gaps for Code Builder.

### Loading can take a little bit
When you create a new Code Builder environment or return to one, you'll see a loading page and then the tooling activating once inside Code Builder.  Behind the scenes, Code Builder is getting your environment ready and preloading and/or updating tooling for you.  At some points while that's happening, you might not see any feedback on screen. When you first create an environment, you'll know everything's ready to go when you see "Welcome to Salesforce Code Builder".

### IP restricted orgs
When you authorize to an IP-restricted org from Code Builder, you will get an error because the IP range for Code Builder can vary. [See prior feedback logged](https://github.com/forcedotcom/code-builder-feedback/wiki/Known-Gaps-and-Issues#ip-restricted-orgs). While you can add the Code Builder environment's outbound IP to your allow list, there are important caveats to consider: 1) it's not a static IP and will change in the future, so this isn't a one-time workaround and 2) that outbound IP could be used by any other environments. With those caveats in mind, if you want to find your Code Builder environment's current outbound IP, you can open the Terminal in the environment run `curl https://ifconfig.me` and your IP will be displayed. If the IP address changes, you will need to repeat these steps to adjust your IP allow list.

### CLI autocomplete isn't available

### Can't import an existing project using a GitHub SSH URL

When you import an existing GitHub project, Code Builder clones the project into the environment you create. To clone a project using SSH you need an SSH key that is recognized by GitHub in the Code Builder environment, and Code Builder cannot create one for you. 
To use SSH with Code Builder, create a new project from scratch using the empty template, just to get you into your new environment. When you reach your new environment, use the terminal to follow the instructions found here (https://docs.github.com/en/authentication/connecting-to-github-with-ssh) to configure the Code Builder environment for SSH access. Clone your project from GitHub, and use the File menu to open your project folder in the Code Builder environment.

### Can’t import an existing GitHub Enterprise project

When you import an existing GitHub project, Code Builder clones the project into the environment you create. If the project is in a private repository, Code Builder can obtain a GitHub token on your behalf in order to access the repository. Code Builder is able to do this because it is a trusted authentication application for GitHub, However, if your organization uses GitHub Enterprise, the on-premises version of GitHub, Code Builder is not known to your GitHub server, and therefore cannot obtain a token on your behalf. 
To use GitHub Enterprise with Code Builder, create a new project from scratch using the empty template, just to get you into your new environment. When you reach your new environment, use the terminal to configure git credentials (https://git-scm.com/docs/gitcredentials) to your GitHub Enterprise server. Clone your project, and use the File menu to open your project folder in the Code Builder environment.




