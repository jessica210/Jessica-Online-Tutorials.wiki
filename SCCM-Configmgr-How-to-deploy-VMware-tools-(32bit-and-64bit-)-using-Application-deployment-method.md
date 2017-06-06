VMware Tools is a suite of utilities that enhances the performance of the virtual machines guest operating system and improves management of the virtual machine. Without VMware Tools installed in your guest operating system, guest performance lacks important functionalities.

To deploy VMware tools ,you can either use Legacy method called package or Application deployment method .If you go with package ,you will loose the control of deploying the vmware tools only on computers with model vmware virtual platform (unless you create collections separately) and check if the required tools already installed and many other things.

Application method always preferable for any deployments (unless specific reason) as it provides much control over packages to deploy applications.

In this blog post, we will see ,how to create VMware tools application for 32bit ,64bit with detection logic and requirements to install only on computers with model ‘VMware Virtual Platform‘.

# **I will divide this guide into 4 steps as listed below.**

1. Copy VMware source files.

2.Create Global Condition for Computer model

3. Create Application which consists of 2 deployment types (32bit & 64bit ) with detection logic ,requirement rules.

4.Distribute the Application

5.Deploy the application to collection

6.Check the application status on Client

7.Deployment Results

# **1. Copy VMware source files.**

Get the source files from the requestor and copy it to SCCM content source folder location.

It contain source files for both 32bit (setup.exe)and 64bit (setup64.exe) Operating system.

![](https://i1.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-20.png?resize=676%2C259)

# **2.Create Global Condition for Computer model:**

Before we create application for VMware tools ,we want to check if the computer model is vmware or not, if OS is not running on vmware platform ,we do not want to install vmware tools.

To check the application mode, we need to create global condition which can be used later in Requirements tab.

Right click on Global Conditions –>select create Global Condition

![](https://i1.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-21.png?resize=334%2C84)

Fill the information as listed below.

Name: Computer Model

Device Type:Windows

Condition Type: Setting

Setting Type: WQL Query

Data Type: String

Name Space: root\cimv2

Class: Win32_computerSystem

Property: Model

![](https://i1.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-22.png?resize=647%2C645)

Click on Ok

Now ,on the Global Condition node, you will see newly created Condition with Type -Custom (not default and created by User) ,read only –No (can edit it) and In Use –No (not yet used).

![](https://i0.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-23.png?resize=676%2C72)

# **3.Create Application**

Go to Application Management –Applications Node

Right click on folder that you would like to create the application and select Create Application

Since the file is exe ,select Manually specify the application information

![](https://i0.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-24.png?resize=676%2C595)

Enter the application name and other information as needed

![](https://i0.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-25.png?resize=676%2C598)

Accept the default (unless you don’t have anything to specify)

![](https://i0.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-26.png?resize=676%2C592)

We will now create 2 deployment types 1 for 32bit and other for 64bit and I call them as x86 ,x64.

Click on Add

![](https://i1.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-27.png?resize=676%2C598)

Since we are using exe for the deployment and it doesn’t come with msi ,select type as script and select manual this time as well.

![](https://i0.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-28.png?resize=676%2C596)

Name it as Install x86 .

![](https://i0.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-29.png?resize=676%2C596)

Specify the content location folder that you have copied the source files.

Installation Program: setup.exe /S /v" /qn REBOOT=R"

It will install silently without reboot .If you to reboot upon the completion of installation ,remove reboot=R ,more information here

![](https://i0.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-30.png?resize=676%2C595)

We will now add detection method .It will help us to skip if the deploying version or greater already exist ,if not,install the tools.

Click On add Clause

![](https://i2.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-31.png?resize=676%2C593)

Fill the content as per below screenshot.

Setting Type: File System

Type: File

Patch:C:\Program Files(x86)\VMware\VMware Tools\

File or Folder Name: vmtools.dll

Value: 10.0.9.55972

![](https://i1.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-32.png?resize=618%2C595)

How to get version ?

On your source folder ,right click on setup.exe file ,you will find the vmware tools version in details tab.

![](https://i0.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-33.png?resize=580%2C682)

Click Next

![](https://i2.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-34.png?resize=676%2C598)

As per settings shown below for User Experience tab

![](https://i0.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-35.png?resize=676%2C595)

Requirements tab:

We will now create 2 requirement rules 1 for OS and other for Model .

Click on Add

![](https://i0.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-36.png?resize=676%2C596)

Since this is 32bit vmware tools and we want to install only on OS running x86 with vmware model.

select category: Device

Condition: Operating System

One of the Operating system: 32bit of server 2008 and others if you need.

![](https://i2.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-37.png?resize=496%2C525)

Click Ok

we need to add one more rule for model ,so click on Add again

![](https://i1.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-38.png?resize=676%2C594)

Select Category :Custom

Condition : Computer Model

Operator: Equals

Value:VMware Virtual Platform

![](https://i2.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-39.png?resize=493%2C518)

These requirement rules use AND operator .So Server OS must be running on x86 and model: VMware Virtual Platform

![](https://i2.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-40.png?resize=676%2C595)

Click Next ,accept default settings

![](https://i0.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-41.png?resize=676%2C600)

Verify Summary Page

![](https://i1.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-42.png?resize=676%2C590)

Click Next

![](https://i2.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-43.png?resize=676%2C594)

Close

We have now created deployment type for 32bit VMware tools .We need to do the same for 64bit vmware tools as well.

![](https://i2.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-44.png?resize=676%2C594)

Click on Add and follow the same procedure as we did above except few things need change and they are listed below:

Installation Program:setup64.exe /S /v" /qn REBOOT=R"

Detection method:

Path :C:\Program Files\VMware\VMware Tools\

Requirement rules: OS will be only 64bit (can be server 2008 ,server 2012 and others)

when you are done, you will see 2 deployment types

![](https://i1.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-45.png?resize=676%2C597)

Verify summary Page:

![](https://i0.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-46.png?resize=676%2C598)

Click close to close the application wizard

we now created application with 2 deployment types (32bit and 64bit) .

![](https://i1.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-47.png?resize=676%2C227)

By default ,when you create application ,settings Allow clients to use a fallback source location for content and deployment options for deployment are not enabled.

![](https://i2.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-48.png?resize=650%2C598)

If you need above settings to be enabled ,do it for both the deployment types else ignore it.

Now ,we will distribute the application to distribution points . Right click on application and select distribute content

![](https://i0.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-49.png?resize=482%2C382)

Go through the steps as you do for other applications.

when you are done with application distribution ,its time to deploy application to collection.

# **4.Deploy the application to collection**

Create a collection that wanted to receive the new vmware tools  (Installing the new version of vmware tools will automatically upgrade the existing version (old) to new .Only new version will exist )

If you simply add all systems ,this application will not install on all computers as we have a requirement rule to install it only on computer running on vmware platform with either 32bit or 64 bit.

So create collection as your needs and deploy the application to the collection.

# **5.Check the application status on Client**

Login into client PC ,run machine policy retrieval and evaluation cycle

Open Software Center ,you will now see vmware tools appear on available software tab (This is for CM12 ,if you are on CMCB with new software center,you know where it will be)

Click on Install ,Client will download the source files into ccmcache and start the installation

Monitor the application deployment logs ( AppDiscovery.log,AppEnforce,DcmWmiProvider) more about logs ,please refer https://technet.microsoft.com/en-us/library/hh427342.aspx

After a while ,you will see application installed . If it fails,check the logs and troubleshoot why did it failed

![](https://i2.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-50.png?resize=676%2C148)

# **6. Deployment results:**

you can run the default report to check the status of application or can also see from deployment monitoring tab or from the console itself as shown below

![](https://i0.wp.com/eskonr.com/wp-content/uploads/2016/10/image_thumb-51.png?resize=676%2C114)

Hope you found this post useful on [SCCM](https://mindmajix.com/sccm-training)!




















































