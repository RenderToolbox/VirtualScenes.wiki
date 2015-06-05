I'm going to try executing a recipe on AWS.  It might get complicated.  Here are some notes.

We will need the AWS command line tool:
http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html

We will use our own Docker image which incorporates Ubuntu, Mitsuba, and our Matlab compiled standalone RecipeExecutor:
https://github.com/DavidBrainard/RenderToolboxDevelop/tree/master/VirtualScenesToolbox/Examples/Standalone/mitsuba-docker

We will need to exchange files with Amazon S3.
http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AmazonS3.html

The flow will be something like this.  We should have scripts to make each step easy:
 - Create your recipes and pack each into a zip file.
 - Upload your folder of recipes to a bucket at S3.
 - Spin up an EC2 instance using our RecipeExecutor Docker image (make a handy AMI for this?)
 - Tell the instance to fetch your recipe folder from S3.
 - Tell the instance to invoke the RecipeExecutor on your recipe folder.
 - Tell the instance to push your executed recipe folder back to S3.
 - Shut down the EC2 instance.
 - Download your executed recipe folder from S3.
 - You're done!

Work in progress...