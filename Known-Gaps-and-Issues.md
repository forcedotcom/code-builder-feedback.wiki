This page contains known gaps and issues for the Code Builder beta.

### Bookmarked URL error
If you bookmarked the URL to your Code Builder environment before early April, the link may stop working and give you an error.  To resolve this, go back to Code Builder Dashboard and re-launch your environment.  Once launched, updated the URL to the one you see.  Your environment should still be as you left it - just with a different URL.  This is a part of our work on the path to GA.


### LWC Local Development doesn't not work (including Mobile Preview)
You will see an error when trying to use a `Preview component...` command.  Workaround: Deploy to the org to view the component

### CLI autocomplete isn't available

### Functions - Typescript & Javascript only
Functions tooling is available for Typescript or Javascript at this time.

### Can't import an existing project using a GitHub SSH URL

When you import an existing GitHub project, Code Builder clones the project into the environment you create. To clone a project using SSH you need an SSH key that is recognized by GitHub in the Code Builder environment, and Code Builder cannot create one for you. 
To use SSH with Code Builder, create a new project from scratch using the empty template, just to get you into your new environment. When you reach your new environment, use the terminal to follow the instructions found here (https://docs.github.com/en/authentication/connecting-to-github-with-ssh) to configure the Code Builder environment for SSH access. Clone your project from GitHub, and use the File menu to open your project folder in the Code Builder environment.

### Can’t import an existing GitHub Enterprise project

When you import an existing GitHub project, Code Builder clones the project into the environment you create. If the project is in a private repository, Code Builder can obtain a GitHub token on your behalf in order to access the repository. Code Builder is able to do this because it is a trusted authentication application for GitHub, However, if your organization uses GitHub Enterprise, the on-premises version of GitHub, Code Builder is not known to your GitHub server, and therefore cannot obtain a token on your behalf. 
To use GitHub Enterprise with Code Builder, create a new project from scratch using the empty template, just to get you into your new environment. When you reach your new environment, use the terminal to configure git credentials (https://git-scm.com/docs/gitcredentials) to your GitHub Enterprise server. Clone your project, and use the File menu to open your project folder in the Code Builder environment.




