* AWS CloudFormation gives you an easy way to model a collection of related AWS and third-party resources, provision them quickly and consistently, and manage them throughout their lifecycles, by treating infrastructure as code. A CloudFormation template describes your desired resources and their dependencies so you can launch and configure them together as a stack. You can use a template to create, update, and delete an entire stack as a single unit, as often as you need to, instead of managing resources individually. You can manage and provision stacks across multiple AWS accounts and AWS Regions.
* StackSets is used to create, update and delete stacks in multiple accounts in multiple region using single template and in single operation. It is regional hence created in one region won't be visible in other regions.
* Intrinsic function can be used only in Resource Properties, Output, Metadata attributes and Update policy attributes
* Intrinsic functions for cloud formation: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference.html
* AWS OpsWorks is a configuration management service that provides managed instances of Chef and Puppet. Chef and Puppet are automation platforms that allow you to use code to automate the configurations of your servers. OpsWorks lets you use Chef and Puppet to automate how servers are configured, deployed, and managed across your Amazon EC2 instances or on-premises compute environments. OpsWorks has three offerings, AWS Opsworks for Chef Automate, AWS OpsWorks for Puppet Enterprise, and AWS OpsWorks Stacks.
* Five Lifecycle events of Opsworks
> 1. Setup: occurs on new instance once it is successfully boots
> 2. Configure: occurs on all instances of stack when instance enters or leaves online state
> 3. Deploy: occurs when you deploy an app
> 4. Undeploy: occurs when you delete an app
> 5. Shutdown: occurs when you stop an instance

* AWS Elastic Beanstalk is an easy-to-use service for deploying and scaling web applications and services developed with Java, .NET, PHP, Node.js, Python, Ruby, Go, and Docker on familiar servers such as Apache, Nginx, Passenger, and IIS.
* You can simply upload your code and Elastic Beanstalk automatically handles the deployment, from capacity provisioning, load balancing, auto-scaling to application health monitoring. At the same time, you retain full control over the AWS resources powering your application and can access the underlying resources at any time.
* There is no additional charge for Elastic Beanstalk - you pay only for the AWS resources needed to store and run your applications.