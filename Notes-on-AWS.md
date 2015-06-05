I'm going to try executing a recipe on AWS.  It might get complicated.  Here are some notes.

We will need the AWS command line tool:
http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html

We will use our own Docker image which incorporates Ubuntu, Mitsuba, and our Matlab compiled standalone RecipeExecutor:
https://github.com/DavidBrainard/RenderToolboxDevelop/tree/master/VirtualScenesToolbox/Examples/Standalone/mitsuba-docker

The docker image will need to configure its access to AWS.  We can do this interactively with `aws configure`.  This creates `~/.aws/credentials`.  We can create this automatically as part of the RecipeExecutor `fetchCommand`.  We probably need a script in the container to help with this.

