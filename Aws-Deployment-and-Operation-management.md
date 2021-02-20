* Intrinsic function can be used only in Resource Properties, Output, Metadata attributes and Update policy attributes
* Intrinsic functions for cloud formation: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference.html
* Five Lifecycle events of Opsworks
> 1. Setup: occurs on new instance once it is successfully boots
> 2. Configure: occurs on all instances of stack when instance enters or leaves online state
> 3. Deploy: occurs when you deploy an app
> 4. Undeploy: occurs when you delete an app
> 5. Shutdown: occurs when you stop an instance