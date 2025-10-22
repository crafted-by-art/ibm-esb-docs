# Part 2: IBM App Connect Enterprise 12.0 User Guide

**Navigation:** [Index](../index.md) | [Previous: Part 1 (Chapters 1-2)](part_01_IBM_Ace_Connect.md) | [Next: Part 3 (Chapter 5)](part_03_IBM_Ace_Connect.md)

## Contents of Part 2 (Chapters 3-4)
- Chapter 3: Installing and uninstalling IBM App Connect Enterprise
- Chapter 4: Configuring IBM App Connect Enterprise

---

# <span id="page-80-0"></span>**Chapter 3. Installing and uninstalling IBM App Connect Enterprise**

Install and uninstall IBM App Connect Enterprise and complementary products.

# **About this task**

Use the following topics to learn how to install and uninstall IBM App Connect Enterprise and optional complementary products on all supported platforms.

# <span id="page-80-1"></span>**Installing IBM App Connect Enterprise**

Review the tasks that are involved in the installation of IBM App Connect Enterprise.

# **About this task**

The tasks that you perform to complete the installation are listed in the following steps; each task indicates whether it is required or optional. A summary of each task is provided, along with pointers to topics or sections that describe the task in more detail.

Service updates and other fixes are delivered occasionally in the form of fix packs. You can find information about available fix packs on the IBM App Connect [Enterprise](https://www.ibm.com/support/pages/node/712859) support web page. IBM App Connect Enterprise fix packs are complete App Connect Enterprise installations and are installed in the same way as the initial product release. You can install a fix pack on the same computer as a previous release, or on a different computer; for information about installing more than one fix pack (at the same or different levels) on a single computer, see ["Coexistence](#page-81-0) of IBM App Connect Enterprise 12.0 with previous [versions"](#page-81-0) on page 70. For more information about applying service updates, see ["Applying](#page-101-0) service to IBM App Connect [Enterprise"](#page-101-0) on page 90.

# **Procedure**

1. Required: Make sure that you have acquired the product packages that you need for installation.

Electronic images of IBM App Connect Enterprise are available from the IBM Passport [Advantage](http://www.ibm.com/software/passportadvantage/)® [website](http://www.ibm.com/software/passportadvantage/).

- 2. Required: Make sure that you have access to the product documentation that you need for installation; see "Finding the latest [information"](#page-12-1) on page 1.
- 3. Required: Determine the platforms on which to install IBM App Connect Enterprise. On Windows and Linux, the IBM App Connect Enterprise installation includes IBM App Connect Enterprise Toolkit. For more information, see #unique\_127.
- 4. Required: Prepare each computer on which you are installing IBM App Connect Enterprise.
	- a) Required: Check that your target computers meet the initial hardware, storage, and software requirements.

For more information, see the IBM App Connect Enterprise system [requirements](https://www.ibm.com/support/pages/node/6456781) web page.

- b) Required: Understand the security requirements for running IBM App Connect Enterprise; see "Security [requirements"](#page-83-0) on page 72.
- c) Optional: Configure temporary directory space to enable IBM App Connect Enterprise Java components to operate correctly; see ["Configuring](#page-85-0) temporary space on distributed systems" on [page](#page-85-0) 74.
- d) Optional: If you are installing IBM App Connect Enterprise on Linux or AIX, check your kernel configuration; see "Checking the kernel [configuration](#page-86-1) on Linux and AIX" on page 75.
- 5. Required: Install IBM App Connect Enterprise; see ["Installing](#page-86-0) IBM App Connect Enterprise software" on [page](#page-86-0) 75.
- 6. Optional: If required, install one or more language packs for IBM App Connect Enterprise Toolkit; see Installing language packs for the IBM App Connect Enterprise Toolkit.
- 7. Optional: Set up a command environment so that you can run administrative commands; see ["Setting](#page-75-1) up a command [environment"](#page-75-1) on page 64.
- 8. Optional: If required, install any complementary products; see "Installing and [uninstalling](#page-107-0) [complementary](#page-107-0) products" on page 96.

### **Results**

You have reviewed the installation steps.

# <span id="page-81-0"></span>**Coexistence of IBM App Connect Enterprise 12.0 with previous versions**

IBM App Connect Enterprise 12.0 can coexist with IBM App Connect Enterprise 11.0 and IBM Integration Bus 10.0, so that you can test and compare functional differences between the versions.

You can control your migration to IBM App Connect Enterprise 12.0 by migrating individual integration nodes and integration servers; you do not have to migrate all integration nodes or servers at the same time. For more information, see Chapter 2, ["Migrating,"](#page-30-0) on page 19.

The following sections describe how to achieve coexistence, and explain the restrictions that apply for each platform:

- ["Coexistence](#page-81-1) on Windows" on page 70
- ["Coexistence](#page-82-1) on Linux and AIX" on page 71

When you have an environment that contains different versions of IBM App Connect Enterprise and IBM Integration Bus, the following tasks have limitations:

#### **Editing source artifacts in the IBM App Connect Enterprise Toolkit**

Artifacts cannot be shared between different versions of the IBM App Connect Enterprise Toolkit and IBM Integration Toolkit. Changes made to an artifact by using the IBM App Connect Enterprise Toolkit make the artifact incompatible with earlier versions of the IBM Integration Toolkit. Consider branching your version control system when you migrate to a new version.

#### **Building BAR files from artifacts**

Your build system must use the same or later version as the IBM App Connect Enterprise Toolkit or IBM Integration Toolkit system that was used to create the artifact. A build system cannot build a BAR file from an artifact that was created or edited in a later version of the IBM App Connect Enterprise Toolkit or IBM Integration Toolkit.

#### **Deploying BAR files to an integration node**

You can deploy BAR files that are built with one version of IBM Integration Bus (by using the IBM Integration Toolkit, **mqsicreatebar**, or **mqsipackagebar**) to an integration node at a later version. You do not have to rebuild your BAR files. However it is not supported to deploy BAR files to an integration node at an earlier version. The BAR files are likely to contain new properties that cause deployment errors.

#### <span id="page-81-1"></span>**Coexistence on Windows**

The following restrictions apply to coexistence on Windows.

- You can install multiple instances of IBM App Connect Enterprise on the same computer, but you cannot install multiple instances of a product version at the same modification or fix pack level. For example, you can install Version 12.0.2.0 on the same computer as Version 12.0.1.0, but you cannot install two instances of Version 12.0.1.0 on the same computer.
- All integration nodes from all versions are accessible by all users of the Windows system, and must have unique names.
- Each integration node is associated with the product code from a specific installation location and uses that product code when the integration node is started.
- If you have more than one installation on a single computer, ensure that the commands that you issue to integration nodes on that computer are using the correct version of installed code. On Windows, an IBM App Connect Enterprise Console is available for each installation. You must run commands in the correct instance of the IBM App Connect Enterprise Console for a particular installation.

If you prefer, you can run the **mqsiprofile** command. By default, this command is stored in C: \Program Files\IBM\ACE\12.0.*n*.0\server\bin.

# <span id="page-82-1"></span>**Coexistence on Linux and AIX**

The following restrictions apply to coexistence on Linux and AIX:

- You can install multiple instances of IBM App Connect Enterprise and IBM Integration Bus on the same computer, including multiple instances of a product version at the same modification or fix pack level.
- Each integration node can be either part of a shared installation or part of a single-user installation. Integration nodes that are part of a shared installation are accessible by all users of the IBM App Connect Enterprise installation. Integration nodes that are part of a single-user installation are only accessible by a specific user.
- Integration nodes are not automatically associated with product code from specific installation locations. Before you start the integration node, you must run the **mqsiprofile** command that is associated with the product code that the integration node should use. The command is stored in *install\_dir*/ace-12.0.*n*.0/server/bin, where *install\_dir* is the directory where you unpacked the IBM App Connect Enterprise software. If you add the **mqsiprofile** command to your system login profile, it is run automatically whenever you log on.
- If you have more than one installation on a single computer, you must ensure that the commands that you issue to integration nodes on that computer are using the correct version of installed code. You must run the **mqsiprofile** command to set up the correct environment before you run other IBM App Connect Enterprise commands, such as **mqsicreatebroker**.

If you installed an earlier version of this product on the same computer, check that the earlier **mqsiprofile** command is not included in the system profile for the current user ID. The environment that is set up by the **mqsiprofile** command of a previous version of IBM Integration Bus is not compatible with a later version of IBM App Connect Enterprise. To avoid potential problems, consider using a different user ID for each version and add the correct command for each version to the system profile of each user ID. For more information about the **mqsiprofile** command, see ["Setting](#page-75-1) up a command [environment"](#page-75-1) on page 64

# <span id="page-82-0"></span>**Preparing the system**

Complete the prerequisite tasks for your operating system before you install IBM App Connect Enterprise.

# **About this task**

Before you install IBM App Connect Enterprise, read the topics that are relevant to your operating system:

- For Windows:
	- 1. "Security [requirements"](#page-83-0) on page 72
	- 2. ["Configuring](#page-85-0) temporary space on distributed systems" on page 74
- For Linux or UNIX systems:
	- 1. "Security [requirements"](#page-83-0) on page 72
	- 2. ["Configuring](#page-85-0) temporary space on distributed systems" on page 74
	- 3. "Checking the kernel [configuration](#page-86-1) on Linux and AIX" on page 75

If you are using IBM MQ, configure the default settings for the log; see Default [IBM MQ](http://www.ibm.com/support/knowledgecenter/SSFKSJ_8.0.0/com.ibm.mq.con.doc/q018860_.htm) log settings.

For performance reasons, set the log size to the largest that the IBM MQ version that are using can support. If you are using a production system, consider using linear logging. By default, queue manager logs default to circular logging and use 3 x 1 MB log files.

# **What to do next**

• On distributed systems, install IBM App Connect Enterprise; see ["Installing](#page-86-0) IBM App Connect [Enterprise](#page-86-0) software" on page 75.

# <span id="page-83-0"></span>**Security requirements**

Understand the security requirements before you install IBM App Connect Enterprise.

The security of IBM App Connect Enterprise components, resources, and tasks depends on the definition of users and groups configured in the operating system.

Some operating systems and other products impose restrictions on the structure and composition of user IDs:

- On Windows systems, user IDs can be up to 12 characters long, but on Linux and UNIX systems they are restricted to 8 characters. Database products, for example DB2®, might also restrict user IDs to 8 characters. If you have a mixed environment, ensure that the user IDs in the IBM App Connect Enterprise environment are limited to a maximum of 8 characters.
- Ensure that the case (upper, lower, or mixed) of user IDs in your IBM App Connect Enterprise environment is consistent. In some environments, uppercase and lowercase user IDs are considered the same, but in other environments, user IDs of different case are considered unique. For example, on Windows the user IDs 'tester' and 'TESTER' are identical, but on Linux and UNIX systems they are recognized as different user IDs.
- Check the validity of spaces and special characters in user IDs to ensure that, if used, these characters are accepted by all relevant systems and products in your IBM App Connect Enterprise environment.

If your user ID does not conform to these restrictions, you might have problems with installation or verification. If so, use an alternative user ID, or create a new one, to complete installation and verification.

Understand the security requirements that are associated with the operating systems that you are using:

- If you are installing on Linux or UNIX systems, see "Security on Linux and UNIX [systems"](#page-83-1) on page 72.
- If you are installing on Windows, see "Security on [Windows"](#page-84-0) on page 73.
- •

When you have installed IBM App Connect Enterprise, check the *Security* topics in the IBM App Connect Enterprise product documentation to review and implement the security requirements for the performance of other tasks; see Chapter 8, ["Security,"](#page-2502-0) on page 2491.

# <span id="page-83-1"></span>*Security on Linux and UNIX systems*

Understand the security requirements on Linux and UNIX systems before you install IBM App Connect Enterprise.

To deploy a single-user installation of IBM App Connect Enterprise on Linux or UNIX systems, you must have a user account on the system where you install IBM App Connect Enterprise. The user account does not need super user access to the system. After the deployment, the IBM App Connect Enterprise installation can be used by only you.

To deploy a shared installation of IBM App Connect Enterprise on Linux or UNIX systems, you must log in as root or as a super user who has write access to the /var directory. After the deployment, a security group that is called mqbrkrs is created (if this group does not already exist). To enable users to use the shared installation of IBM App Connect Enterprise, add the users to the mqbrkrs group by using the security facilities that are provided by your operating system; for example, the Systems Management Interface Tool (SMIT) on AIX, or the System Administration Manager on HP-Itanium.

# <span id="page-84-0"></span>*Security on Windows*

Understand the security requirements on Windows before you install IBM App Connect Enterprise.

To install IBM App Connect Enterprise on Windows, you must have the authority to install software on the system.

When you install IBM App Connect Enterprise, the installation wizard calls the **mqsisetsecurity** command, which completes the following tasks:

- Creates a security group called mqbrkrs.
- Adds your current user ID to the group mqbrkrs.

If you want to use IBM App Connect Enterprise with a different user ID from the ID that you use to install the product, you must add that user ID to the mqbrkrs group. Use either the Windows security facilities or the **mqsisetsecurity** command to complete this task; see command.

For an example that uses a Windows domain group topology to run IBM App Connect Enterprise in a Windows domain environment, see "Security in a Windows domain [environment"](#page-84-1) on page 73.

# **Windows Terminal Services**

If you are installing IBM App Connect Enterprise on a computer that runs Terminal Services, change the user mode to install before you start the installation, to ensure that actions taken during the installation are completed correctly; for example, that .ini files and other related files are created in the default system directory (C:\Windows). Restore the user mode to execute after the installation.

#### <span id="page-84-1"></span>*Security in a Windows domain environment*

An example that uses a Windows domain group topology to run IBM App Connect Enterprise in a Windows domain environment.

# **About this task**

You can use Windows domain groups to organize different levels of authorization to selective IBM App Connect Enterprise resources across your domain. To design and implement this domain group topology, add each domain group to the relevant local security groups on the domain workstations. You can now manage authorities by adding domain user accounts to the appropriate domain groups.

# **Procedure**

1. Design your authorization group categories, and define domain groups on the domain controller system that correspond to these authorization categories, by using Windows security. For example, suppose that you have a single domain that contains three distinct sets of systems, which are used in development, testing, and production. Within your organization, various user roles require different levels of authorization to IBM App Connect Enterprise resources on those systems.

Here is an example of how those authorization categories might map to domain groups:

| Domain<br>group | Description                                                                                         |
|-----------------|-----------------------------------------------------------------------------------------------------|
| ADM-MBprd       | IBM<br>App<br>Connect<br>Enterprise<br>administrator<br>authorities<br>on<br>production<br>systems  |
| ADM-MBuat       | IBM<br>App<br>Connect<br>Enterprise<br>administrator<br>authorities<br>on<br>test<br>systems        |
| ADM-MBdev       | IBM<br>App<br>Connect<br>Enterprise<br>administrator<br>authorities<br>on<br>development<br>systems |

2. Define and configure domain user accounts on the domain controller, by using Windows security. Add each domain user account to one or more domain groups to configure the access for that account. For example:

| Table<br>9.               |                                                                                                      |                               |  |
|---------------------------|------------------------------------------------------------------------------------------------------|-------------------------------|--|
| Domain<br>user<br>account | Role                                                                                                 | Domain<br>group<br>membership |  |
| MBadmPRD                  | IBM<br>App<br>Connect<br>Enterprise<br>administrator<br>for<br>production<br>systems                 | ADM-MBprd                     |  |
| MBadmUAT                  | IBM<br>App<br>Connect<br>Enterprise<br>administrator<br>for<br>test<br>systems                       | ADM-MBuat                     |  |
| MBadmDEV                  | IBM<br>App<br>Connect<br>Enterprise<br>administrator<br>for<br>development<br>systems                | ADM-MBdev                     |  |
| john.smith                | IBM<br>App<br>Connect<br>Enterprise<br>administrator<br>for<br>test<br>and<br>development<br>systems | ADM-MBuat,<br>ADM-MBdev       |  |

- 3. Install and configure IBM App Connect Enterprise on domain workstations.
	- a) Install IBM App Connect Enterprise on the workstation.
	- b) Add your domain groups to the local mqbrkrs group as appropriate.
		- In this example, if a particular workstation is to serve as a development system, add the domain group ADM-MBdev to the local mqbrkrs group.

# <span id="page-85-0"></span>**Configuring temporary space on distributed systems**

Configure temporary directory space to enable IBM App Connect Enterprise Java components to operate correctly.

# **About this task**

IBM App Connect Enterprise contains Java components. Some of these components require temporary directory space on the file system in order to extract class files from node packages (PAR files) and Java packages (JAR files).

The extracted files might not be visible to interactive users on the system, however, they consume space in the temporary directory.

The Java Runtime Environment also creates files in the temporary directory to support debug facilities.

To enable correct operation, allow at least 50 MB of space per integration server in the file system temporary directory for IBM App Connect Enterprise components. This space is required in addition to any space required for operation of user developed artifacts. Use of JavaCompute nodes, Java userdefined nodes, or additional plug-in nodes implemented in Java might require further temporary directory space.

On Linux, UNIX, and z/OS® computers, the TMPDIR directory is typically /tmp; on Windows computers, it is c:\temp. If this directory is not large enough to hold the JAR files, the integration node does not start.

To change the location of the temporary directory, use one of the following methods:

- Use the environment variable TMPDIR.
- Set the system property java.io.tmpdir.

# <span id="page-86-1"></span>**Checking the kernel configuration on Linux and AIX**

Check the kernel configuration parameters on Linux and AIX for prerequisite and corequisite products.

# **About this task**

IBM App Connect Enterprise has no specific requirements for kernel configuration parameters; however, other products might require particular settings. If you do not tune your kernel parameters to suit the products that you have installed, you might see unexpected results or a deterioration in performance.

Follow these steps to configure your kernel parameters:

# **Procedure**

- 1. Check the documented values for the following products:
	- IBM MQ (if it is installed)
	- DB2 (if it is installed)
	- Other software that you have installed to work with IBM App Connect Enterprise, including other databases.

You can access the relevant information for IBM products online at [IBM Documentation](http://www.ibm.com/support/knowledgecenter).

- 2. Take the highest value for each parameter and compare it to the corresponding value in your kernel configuration.
- 3. If the current value is lower than the highest documented value, update the current setting by using the appropriate tooling that is supplied by the operating system provider. If the current value is higher, leave it unchanged.
- 4. If you have changed any kernel values, you might need to restart your system for these changes to take effect. Check the documentation for your operating system for further information about these parameters.

# <span id="page-86-0"></span>**Installing IBM App Connect Enterprise software**

You can install IBM App Connect Enterprise on a number of platforms.

# **About this task**

To install IBM App Connect Enterprise, complete the following steps:

# **Procedure**

•

- 1. Check the readme.html file for any updates to the installation instructions. For more details, see "Finding the latest [information"](#page-12-1) on page 1.
- 2. Check that you have enough memory and disk space; see IBM App Connect [Enterprise](https://www.ibm.com/support/pages/node/6456781) system [requirements.](https://www.ibm.com/support/pages/node/6456781)
- 3. Depending on your operating system, complete the instructions to install IBM App Connect Enterprise:
	- See ["Installing](#page-87-0) IBM App Connect Enterprise on Windows" on page 76.
	- See ["Installing](#page-90-0) IBM App Connect Enterprise on Linux" on page 79.
		- See ["Installing](#page-92-0) IBM App Connect Enterprise on AIX" on page 81.
- 4. Optional: To use IBM App Connect Enterprise Toolkit, in a supported language other than English; see Installing language packs for the IBM App Connect Enterprise Toolkit.

# <span id="page-87-0"></span>**Installing IBM App Connect Enterprise on Windows**

Install IBM App Connect Enterprise on Windows.

# **Before you begin**

- Check the readme.html file for any updates to these installation instructions; see the [product](http://ibm.biz/acev11readme) readme web page.
- Check that you have enough memory and disk space; see IBM App Connect [Enterprise](https://www.ibm.com/support/pages/node/6456781) system [requirements.](https://www.ibm.com/support/pages/node/6456781)
- Complete any prerequisite steps; see ["Preparing](#page-82-0) the system" on page 71.

# *Installing the software*

# **Procedure**

To install IBM App Connect Enterprise, complete the following steps.

- 1. Extract the downloaded .zip file for the version of IBM App Connect Enterprise that you want to install to unpack the installation files into a local directory: For example, if you extract the file ACESetup12.0.2.0.zip into C:\temp, the following extracted files appear in C:\Temp\ACESetup12.0.2.0
	- ACESetup12.0.2.0.exe. This file is the installation executable file.
	- ACEtk1.cab. This file contains the product files for the IBM App Connect Enterprise Toolkit component.
	- ACEae1.cab. This file contains the product files for the OpenAPI editor component.
	- ACEws1.cab. This file contains the product files for the WebSphere Service Registry and Repository nodes component.
	- readmes. This folder contains the readme files for all of the supported national languages.

All of the extracted files are required to do a full installation of the product. If you want to package the installation files into a scripted deployment of IBM App Connect Enterprise on your server environment, you can omit the files for the components that you do not want. If you want to install the OpenAPI editor component, then you must also install the IBM App Connect Enterprise Toolkit component.

If you want to install by using the command-line, complete step 2. If you want to install by using the **Install** wizard, complete step 3.

2. Optional: To install IBM App Connect Enterprise on Windows by using the command-line options, run the following command with the options that you require:

ACESetup12.0.*n*.0.exe

For example, if you do not want to install the IBM App Connect Enterprise Toolkit component, run the command with the following options:

ACESetup12.0.*n*.0.exe InstallToolkit=0

For more information about command-line options you can use, for example, to initiate an installation in silent mode, see ["Command-line](#page-89-0) options for installing IBM App Connect Enterprise on Windows" on [page](#page-89-0) 78.

- 3. Optional: To install IBM App Connect Enterprise on Windows by using the **Install** wizard, by completing the following steps:
	- a) Required: In the directory where you unpacked the installation files, right -click on the file ACESetup12.0.n.0Setup.exe to open the menu, and then select **Run as administrator** to

open the **Install** wizard. Alternatively, in the command prompt, navigate to the directory where you unpacked the installation files and run the following command to open the **Install** wizard:

ACESetup12.0.*n*.0.exe

The **Install** wizard opens in which you select the components that you want to install.

- b) Click **Options** to display the components that you can install and the path for the install location.
- c) Optional: By default, both the IBM App Connect Enterprise Toolkit and the IBM App Connect Enterprise runtime component are installed. If you do not want to install the IBM App Connect Enterprise Toolkit, deselect the **Install IBM App Connect Enterprise Toolkit** checkbox.
- d) Optional: By default, the OpenAPI editor is installed. If you do not want to install the OpenAPI editor, deselect the **Install IBM App Connect Enterprise Open API editor** checkbox. If you want to install the OpenAPI editor component, then you must also install the IBM App Connect Enterprise Toolkit component.
- e) Optional: By default, the WebSphere Service Registry and Repository nodes are not installed. If you want to install the WebSphere Service Registry and Repository nodes, select the **Install IBM App Connect Enterprise WebSphere Service Registry and Repository message flow nodes** checkbox.

If you choose not to install the WebSphere Service Registry and Repository nodes, the <install\_dir>/server/wsrrcomponent directory is not created during the installation. However, the WebSphere Service Registry and Repository nodes still appear in the IBM App Connect Enterprise Toolkit.

f) Optional: By default IBM App Connect Enterprise is installed in C:\Program Files\IBM\ACE \12.0.*n*.0. If you want to change the installation directory, type or navigate to the directory path that you want to use.

If you specify your own directory path, be aware of the following restrictions:

- Specify a directory path to a new or empty directory. Do not install IBM App Connect Enterprise 12.0 over an existing deployment of IBM App Connect Enterprise. To upgrade the product, you can uninstall the existing version of IBM App Connect Enterprise before you install the new version of the product. Alternatively, you can install the new version alongside the existing version and migrate your resources to the new version.
- The Windows operating system has a file system limit of 256 characters for the combination of a directory path and file name. If the combination of path and resource name (for example, a message flow) exceeds this length, you might have access problems. Choose a short name for your directory path to avoid problems that are associated with this restriction.
- g) Accept the license terms and conditions and then click **Install** to start the installation.

If the Microsoft.NET framework is not already installed on your computer, then the framework is installed as part of the IBM App Connect Enterprise installation. The installation of the Microsoft.NET framework might involve communicating with Microsoft servers over the internet. Depending on the configuration of your firewall, you might need to accept a prompt to allow this communication.

#### **Results**

The installation wizard proceeds to install the IBM App Connect Enterprise software. After some minutes, the installation process finishes with the message "Installation successfully completed". You can then close the installation wizard.

#### **What to do next**

If you install the IBM App Connect Enterprise Toolkit, you can verify your installation by starting the toolkit by using either of the following methods:

- Use the Windows **Start** menu option for **IBM App Connect Enterprise 12.0.***n***.0** > **12.0.***n***.0**.
- From the IBM App Connect Enterprise Console, type ace toolkit.

# <span id="page-89-0"></span>*Command-line options for installing IBM App Connect Enterprise on Windows*

You can use command-line options to customize the installation process.

You can use one or more of the following options with the ACESetup12.0.*n*.0.exe command:

| Purpose                                                                                                                                                                                                                                                                                                                                                                                        | Command-line<br>option                                                                                                                                                                                                                                                                                                               |  |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| Accept<br>the<br>license.<br>This<br>option<br>is<br>mandatory<br>when<br>you<br>run<br>the<br>installation<br>in<br>silent<br>or<br>passive<br>mode.                                                                                                                                                                                                                                          | LICENSE_ACCEPTED=true                                                                                                                                                                                                                                                                                                                |  |
| Run<br>the<br>installation<br>in<br>silent<br>mode;<br>the<br>installation<br>is<br>completed<br>in<br>the<br>background.<br>Note: You<br>must<br>run<br>the<br>command<br>from<br>an<br>elevated<br>command<br>prompt<br>(a<br>command<br>prompt<br>where<br>you<br>have<br>administrative<br>privileges),<br>otherwise<br>you<br>are<br>prompted<br>for<br>an<br>administration<br>password. | /quiet, /q, /silent, or /s<br>For<br>example:<br>ACESetup12.0.n.0.exe /quiet<br>LICENSE_ACCEPTED=true                                                                                                                                                                                                                                |  |
| Run<br>the<br>installation<br>in<br>passive<br>mode;<br>installation<br>progress<br>is<br>displayed<br>but<br>no<br>user<br>interaction<br>is<br>required.                                                                                                                                                                                                                                     | /passive<br>For<br>example:                                                                                                                                                                                                                                                                                                          |  |
| Note: You<br>must<br>run<br>the<br>command<br>from<br>an<br>elevated<br>command<br>prompt<br>(a<br>command<br>prompt<br>where<br>you<br>have<br>administrative<br>privileges),<br>otherwise<br>you<br>are<br>prompted<br>for<br>an<br>administration<br>password.                                                                                                                              | ACESetup12.0.n.0.exe /passive<br>LICENSE_ACCEPTED=true                                                                                                                                                                                                                                                                               |  |
| Install<br>IBM<br>App<br>Connect<br>Enterprise<br>to<br>a<br>directory<br>of<br>your<br>choice.                                                                                                                                                                                                                                                                                                | InstallFolder="install_location",<br>where<br>install_location<br>is<br>the<br>fully<br>qualified<br>path<br>of<br>the<br>directory<br>where<br>you<br>want<br>to<br>install<br>IBM App<br>Connect<br>Enterprise.<br>For<br>example:<br>ACESetup12.0.n.0.exe InstallFolder="C:<br>\ACEV12"                                           |  |
| Save<br>the<br>installation<br>log<br>file<br>in<br>a<br>custom<br>location.<br>By<br>default,<br>the<br>installation<br>log<br>is<br>saved<br>in<br>the<br>system<br>temporary<br>directory.                                                                                                                                                                                                  | /log "log_location",<br>where<br>log_location<br>is<br>the<br>fully<br>qualified<br>path<br>to<br>the<br>file<br>where<br>you<br>want<br>to<br>save<br>the<br>log<br>information<br>for<br>the<br>IBM App<br>Connect<br>Enterprise<br>installation.<br>For<br>example:<br>ACESetup12.0.n.0.exe /log "C:\InstallLogs<br>\ace_v12.log" |  |
| Do<br>not<br>install<br>the<br>IBM<br>App<br>Connect<br>Enterprise<br>Toolkit.                                                                                                                                                                                                                                                                                                                 | InstallToolkit=0<br>For<br>example:<br>ACESetup12.0.n.0.exe InstallToolkit=0                                                                                                                                                                                                                                                         |  |
| 'Do<br>not<br>install<br>the<br>OpenAPI<br>editor.                                                                                                                                                                                                                                                                                                                                             | ACESetup12.0.n.0.exe InstallAPICeditor=0                                                                                                                                                                                                                                                                                             |  |
| Install<br>the<br>WebSphere<br>Service<br>Registry<br>and<br>Repository<br>nodes.                                                                                                                                                                                                                                                                                                              | InstallWSSRnodes=1<br>For<br>example:<br>ACESetup12.0.n.0.exe InstallWSRRnodes=1                                                                                                                                                                                                                                                     |  |

| Purpose                                                                                                                | Command-line<br>option                                                                                                                                                                              |  |
|------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| Change<br>the<br>language<br>that<br>is<br>used<br>by<br>the<br>installation<br>wizard.                                | /lang localeID,<br>where<br>localeID is the locale<br>ID<br>for<br>the<br>language<br>that<br>you<br>want<br>the<br>installation                                                                    |  |
| Note: The<br>language<br>of<br>the<br>IBM App Connect<br>Enterprise<br>installation<br>wizard<br>defaults<br>to<br>the | wizard<br>to<br>use.<br>Table<br>10<br>on<br>page<br>79<br>lists<br>the<br>options<br>that<br>you<br>can<br>use<br>for<br>the<br>locale<br>ID.                                                      |  |
| language<br>set<br>in<br>Panel > Region<br>Control<br>and<br>Language > Format.                                        | For<br>example,<br>to<br>display<br>the<br>installation<br>wizard<br>in<br>English<br>when<br>your<br>operating<br>system<br>locale<br>is<br>not<br>set<br>to<br>English,<br>use<br>the<br>command: |  |
|                                                                                                                        | ACESetup12.0.n.0 /lang 1033                                                                                                                                                                         |  |
| Uninstall<br>IBM<br>App<br>Connect<br>Enterprise.                                                                      | /uninstall.                                                                                                                                                                                         |  |
|                                                                                                                        | For<br>example:                                                                                                                                                                                     |  |
|                                                                                                                        | ACESetup12.0.n.0.exe /uninstall                                                                                                                                                                     |  |
| List<br>the<br>most<br>commonly<br>used<br>command-line                                                                | /? or /help                                                                                                                                                                                         |  |
| options.                                                                                                               | For<br>example:                                                                                                                                                                                     |  |
|                                                                                                                        | ACESetup12.0.n.0.exe /?                                                                                                                                                                             |  |

<span id="page-90-1"></span>

| Table<br>10.<br>Locale<br>ID<br>table |                  |                          |
|---------------------------------------|------------------|--------------------------|
| Locale<br>ID                          | Language<br>code | Language                 |
| 1028                                  | zh_TW            | Chinese<br>(Traditional) |
| 1031                                  | de_DE            | German                   |
| 1033                                  | en_US            | English                  |
| 1036                                  | fr_FR            | French                   |
| 1040                                  | it_IT            | Italian                  |
| 1041                                  | ja_JP            | Japanese                 |
| 1042                                  | ko_KR            | Korean                   |
| 1045                                  | pl_PL            | Polish                   |
| 1046                                  | pt_BR            | Portuguese<br>(Brazil)   |
| 1049                                  | ru_RU            | Russian                  |
| 1055                                  | tr_TR            | Turkish                  |
| 2052                                  | zh_CN            | Chinese (Simplified)     |
| 3082                                  | es_ES            | Spanish                  |

# <span id="page-90-0"></span>**Installing IBM App Connect Enterprise on Linux**

You can install IBM App Connect Enterprise on Linux, either for use by a single user or for use by multiple users.

# **Before you begin**

• Check the readme.html file for any updates to these installation instructions; see the [product](http://ibm.biz/acev11readme) readme web page.

- Check that you have enough memory and disk space; see IBM App Connect [Enterprise](https://www.ibm.com/support/pages/node/6456781) system [requirements.](https://www.ibm.com/support/pages/node/6456781)
- Check that you completed any prerequisite steps; see ["Preparing](#page-82-0) the system" on page 71.

As a user without administrative privileges, you can create a single-user installation of IBM App Connect Enterprise in your home directory. This single-user installation is then accessible only by your user ID.

As a user with administrative privileges, you can create a shared installation of IBM App Connect Enterprise. To authorize any users of the computer to access the shared installation of IBM App Connect Enterprise, add the users to the mqbrkrs group by using the security facilities that are provided by your operating system.

# *Installing the software*

### **Procedure**

To install IBM App Connect Enterprise, complete the following steps:

1. Log in to the system where you are installing IBM App Connect Enterprise.

- If you are deploying a single-user installation, log in with your personal user ID.
- If you are deploying a shared installation, either:
	- Log in as root or as a super user who has write access to the /var directory, or
	- Log in as a non-root user who is a member of mqbrkrs and has write access to the /var/mqsi directory.
- 2. Unpack the installation image by completing the following steps:
	- a) Create or navigate to a directory where you have write access. For example, \$HOME for a single-user installation, or /opt/IBM for a shared installation.
	- b) Run the following command to unpack the installation image:

tar -xzvf ace-12.0.*n*.0.tar.gz

**Note:** On all Linux systems, except for Linux on Z, and Linux on POWER®, the installation includes the IBM App Connect Enterprise Toolkit and the WebSphere Service Registry and Repository nodes. If you do not want to install the IBM App Connect Enterprise Toolkit, you can run the following command instead:

tar -xzvf ace-12.0.*n*.0.tar.gz --exclude ace-12.0.*n*.0/tools

If you do not want to install the WebSphere Service Registry and Repository nodes, you can run the following command instead:

tar -xzvf ace-12.0.*n*.0.tar.gz --exclude ace-12.0.*n*.0/server/wsrrcomponent

If you do not want to install the IBM App Connect Enterprise Toolkit or the WebSphere Service Registry and Repository nodes, you can run the following command instead:

tar -xzvf ace-12.0.*n*.0.tar.gz --exclude ace-12.0.*n*.0/server/wsrrcomponent --exclude ace-12.0.*n*.0/tools

If you choose not to install the WebSphere Service Registry and Repository nodes, the <install\_dir>\server\wsrrcomponent directory is not created during the installation. However, the WebSphere Service Registry and Repository nodes still appear in the IBM App Connect Enterprise Toolkit.

- 3. Accept the IBM App Connect Enterprise license by completing the following steps:
	- a) Navigate to the installation directory.

```
For example, install_dir/ace-12.0.n.0 where install_dir is the directory where you
unpacked the installation image.
```
- b) Type one of the following commands:
	- For a single-user installation:
		- ./ace accept license. If you use this command, you are prompted to accept the license.
		- ./ace accept license silently. If you use this command, the license is accepted even though the license dialog is not displayed.

The following directory is created: \$HOME/aceconfig. This directory is the work path for IBM App Connect Enterprise, and stores the IBM App Connect Enterprise configuration files.

- For a shared installation:
	- ./ace make registry global accept license. If you use this command, you are prompted to accept the license.
	- ./ace make registry global accept license silently. If you use this command, the license dialog is suppressed and the license is automatically accepted.

The following directory is created: /var/mqsi. This directory is the work path for IBM App Connect Enterprise, and stores the IBM App Connect Enterprise configuration files.

4. Optional: If you installed a shared installation of IBM App Connect Enterprise, grant users access to the installation by adding them to the mqbrkrs user group.

**Note:** On Linux, the user ID that installed IBM App Connect Enterprise is not automatically added to the mqbrkrs group. If you want to use this user ID with IBM App Connect Enterprise, you must add the user ID to the mqbrkrs group.

# <span id="page-92-0"></span>**Installing IBM App Connect Enterprise on AIX**

You can install IBM App Connect Enterprise on AIX, for use by a single user or multiple users.

# **Before you begin**

- Check the readme.html file for any updates to these installation instructions; see the [product](http://ibm.biz/acev11readme) readme web page.
- Check that you have enough memory and disk space; see IBM App Connect [Enterprise](https://www.ibm.com/support/pages/node/6456781) system [requirements.](https://www.ibm.com/support/pages/node/6456781)
- Check that you have completed any prerequisite steps; see ["Preparing](#page-82-0) the system" on page 71.

# **About this task**

As a user without administrative rights, you can create a single-user installation of IBM App Connect Enterprise in your home directory. This single-user installation is then accessible only by your user ID.

As a user with administrative rights, you can create a shared installation of IBM App Connect Enterprise. To authorize any users of the computer to access the shared installation of IBM App Connect Enterprise, add the users to the mqbrkrs group by using the security facilities that are provided by your operating system.

# *Installing the software*

# **Procedure**

To install IBM App Connect Enterprise, complete the following steps:

- 1. Log in to the system where you are installing IBM App Connect Enterprise.
	- If you are deploying a single-user installation, log in with your personal user ID.
	- If you are deploying a shared installation, either:
		- Log in as root or as a super user who has write access to the /var directory, or
	- Log in as a non-root user who is a member of mqbrkrs and has write access to the /var/mqsi directory.
- 2. Unpack the installation image by completing the following steps:
	- a) Create or navigate to a directory where you have write access. For example, \$HOME for a single-user installation, or /opt/IBM for a shared installation.
	- b) Run the following command to unpack the installation image:

```
zcat ace-12.0.n.0.tar.Z | tar -xvf -
```
- 3. Accept the IBM App Connect Enterprise license by completing the following steps:
	- a) Navigate to the installation directory.

For example, *install\_dir*/ace-12.0.*n*.0 where *install\_dir* is the directory where you unpacked the installation image.

- b) Type one of the following commands:
	- For a single-user installation:
		- ./ace accept license. If you use this command, you are prompted to accept the license.
		- ./ace accept license silently. If you use this command, the license is accepted even though the license dialog is not displayed.

The following directory is created: \$HOME/iibconfig. This directory is the work path for IBM App Connect Enterprise, and stores the IBM App Connect Enterprise configuration files.

**Note:** After you accept the license, IBM App Connect Enterprise does not function correctly if you copy the program code to another location. To relocate the IBM App Connect Enterprise program code, choose one of the following options:

- To refer to IBM App Connect Enterprise as if it is installed in another location, leave the IBM App Connect Enterprise program where it is currently installed and create a symbolic link to the program. See your operating system instructions for information about creating symbolic links.
- To move IBM App Connect Enterprise to another physical location, uninstall the IBM App Connect Enterprise program and reinstall the program in the required location.
- For a shared installation:
	- ./ace make registry global accept license. If you use this command, you are prompted to accept the license.
	- ./ace make registry global accept license silently. If you use this command, the license is accepted even though the license dialog is not displayed.

The following directory is created: /var/mqsi. This directory is the work path for IBM App Connect Enterprise, and stores the IBM App Connect Enterprise configuration files.

4. Optional: If you installed a shared installation of IBM App Connect Enterprise, grant users access to the installation by adding them to the mqbrkrs user group.

On AIX, the user ID that installed IBM App Connect Enterprise is not automatically added to the mqbrkrs group. You must add this user ID to the mqbrkrs group if you want to use the user ID with IBM App Connect Enterprise.

# <span id="page-94-0"></span>**Setting up a command environment**

Runtime components and commands that administer runtime components must be run from a command environment. You must initialize this environment by running the **mqsiprofile** command.

# **About this task**

The **mqsiprofile** command places the Version 12.0 commands and libraries at the front of your search path, and can override any combination of PATH, CLASSPATH, or library PATH.

ODBC settings on Linux systems are found in a text file that is defined by the ODBCINI environment variable. If you are using Linux, set ODBCINI to point to a copy of the sample file *install\_dir*/ server/ODBC/unixodbc/odbc.ini, where *install\_dir* is the IBM App Connect Enterprise installation directory.

On Linux, if you want to use IBM MQ features, you must set the IBM MQ environment where you want the integration server to run; for more information, see "Setting the IBM MQ [environment](#page-95-0) on Linux and AIX" on [page](#page-95-0) 84.

Ensure that you use this environment each time you run an administrative command, or start an integration server.

The **mqsiprofile** command also runs extra scripts that are copied to the common\profiles directory (on Windows) or the common/profiles directory (on Linux systems). These scripts can be used to initialize the environment for runtime components and other resources, such as databases.

The following steps explain how to initialize your command environment, either by explicitly running the **mqsiprofile** command (on Linux) or by starting the command console (on Windows).

# **Procedure**

- On Windows, open a command console by searching for **IBM App Connect Enterprise Console**. If you have multiple installations of IBM App Connect Enterprise, make sure that you are running the IBM App Connect Enterprise Console from the build of the IBM App Connect Enterprise installation that you want to administer.
- On Linux systems, locate and run the mqsiprofile.sh script in the directory in which you installed the appropriate product.
	- . *install\_dir*/server/bin/mqsiprofile

You must include the period and space for this command to work correctly. If you want to run this command at the start of every session, add it to your login profile.

If you use the zsh shell, running the **mqsiprofile** might cause the terminal session to exit. To resolve this issue, run the **unsetopt function\_argzero** command before you run the **mqsiprofile** command.

# **What to do next**

From the command line in the initialized environment, you can run commands to administer IBM App Connect Enterprise. For example, you can configure and start an integration server, as described in "Configuring an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172 and ["Starting](#page-261-0) an [integration](#page-261-0) server" on page 250.

# <span id="page-94-1"></span>**Running database setup scripts before starting an integration node**

Configure an integration server to access databases from deployed message flows by customizing the command environment. This process is relevant only when you are starting an integration node.

When you install a database product, the relevant settings might be made to the system environment (typical for Windows systems). However, some database managers provide a profile to perform this setup, or provide details of actions that you must take. Always check the database product documentation for environment setup details; the information that is provided here is for general guidance only.

If a profile is provided for the database that you are using, complete the following process:

If you can update the profile to provide permanent values for the details that are required (for example, the database server name or the installation directory), complete Step "1" on [page](#page-95-1) 84. You must also complete either Step "2" on [page](#page-95-2) 84 or Step "3" on [page](#page-95-3) 84. If you cannot update the profile to provide permanent values, then you must complete Step "4" on [page](#page-95-4) 84

<span id="page-95-1"></span>1. Complete the changes to the database profile.

<span id="page-95-2"></span>2. If your platform is Windows copy the profile file to the appropriate directory:

- For an HA integration node, use *shared\_work\_path\config\node\_name\profiles*.
- If the integration node was created with a specified work path, which has a subdirectory *workPath \config\node\_name\profiles*, then use that profiles directory.
- In the default case, use *%MQSI\_REGISTRY%\config\node\_name\profiles*.
- <span id="page-95-3"></span>3. If your platform is Linux or UNIX copy the profile file to the appropriate directory:
	- For an HA integration node, use *shared\_work\_path/common/profiles*.
	- If the integration node was created with a specified work path, under which has a subdirectory *work\_path/config/node\_name/profiles*, then use that profiles directory.
	- In the default case, use *\${MQSI\_REGISTRY}/config/node\_name/profiles*.
- <span id="page-95-4"></span>4. If you cannot update the profile permanently, but need to make changes repeatedly, you must edit it in the appropriate directory as specified in Step "2" on [page](#page-95-2) 84 or Step "3" on [page](#page-95-3) 84. You must edit the profile each time before you start the integration node.

#### **Note:**

The directory, *workPath* is the machine-wide IBM App Connect Enterprise working directory. To verify the machine-wide IBM App Connect Enterprise working directory, enter the following command in a command console:

#### echo %MQSI\_WORKPATH%

The directory, *shared\_work\_path* is the working directory for a multi-instance integration node.

For more information about the parameters for the working directory of an integration node, see command, and command - systems.

# <span id="page-95-0"></span>**Setting the IBM MQ environment on Linux and AIX**

On Linux and AIX, configure an integration server to use the specified IBM MQ environment.

In addition to the scripts that you must run to create your default system queues (as described in "Creating the default system queues on an IBM MQ queue [manager"](#page-110-0) on page 99), on Linux and AIX systems, you must configure the IBM MQ environment where you want the integration server to run, before you start it. If you do not set the environment, your integration server might not run in the expected location.

Set the environment by using the IBM MQ **setmqenv** command; for more information see the [setmqenv](https://www.ibm.com/support/knowledgecenter/SSFKSJ_9.1.0/com.ibm.mq.ref.adm.doc/q083560_.htm) command in the IBM MQ product documentation. For example, if you want the integration server to use the IBM MQ installation path /opt/mqm:

. /opt/mqm/setmqenv -s -x 64

Because the **setmqenv** command is not persistent, you can create an IBM App Connect Enterprise common profile to run this command in either of the following ways:

- Run **setmqenv** when **mqsiprofile** is run.
- Run **setmqenv** when the integration server is started.

# <span id="page-96-0"></span>**Configuring your IBM App Connect Enterprise installation to conform to your license**

You must ensure that your installation conforms to the terms of your license.

# **Before you begin**

For a full description of the operation mode, see ["Operation](#page-14-0) modes" on page 3.

# **Procedure**

### • **Upgrading from IBM App Connect Enterprise for Developers (Developer Edition)**

If you installed the Developer Edition, and you have now purchased a fully supported version of the product such as the Advanced Edition, you can keep the components and all the associated resources that you have already created and configured. Before you install the purchased product, uninstall the Developer Edition. You can retain your existing integration servers and workspace, and any Developer mode resources remain in Developer mode by default. You can leave them in Developer mode, or you can use the **mqsimode** command to change the operation mode to reflect the license that you have purchased.

To change the operation mode, complete the following steps.

– If you intend to keep the integration servers that you created with the Developer Edition for further development and unit test by your developers, change the operation mode to advanced, as described in ["Changing](#page-97-0) the operation mode" on page 86.

Check the license agreement file to ensure that your configuration conforms to any restrictions for development and unit test. Development and unit test conditions are described in ["License](#page-16-1) [requirements"](#page-16-1) on page 5.

- If you intend to use the integration nodes that you created with Developer Edition for production purposes, change the operation mode to conform to the license that you have purchased:
	- If you have purchased Standard Edition, change the operation mode to standard.
	- If you have purchased the Nonproduction license, change the operation mode to nonproduction.
	- If you have purchased the full IBM App Connect Enterprise license, change the operation mode to advanced.

If you reinstall IBM App Connect Enterprise with the new package for your purchased product, the default operation mode is advanced. If you have purchased a full IBM App Connect Enterprise license, you can leave the operation mode as advanced, otherwise you must change the mode of your integration nodes to conform to the license that you have purchased (for example, standard mode).

#### • **Standard Edition**

If you have purchased IBM App Connect Enterprise Standard Edition, and installed components from the full runtime package, read the following information.

- All integration servers that you have created have an operation mode set to advanced, which is the default setting for this installation. You can keep them for further development and unit test, subject to any restrictions that apply for unit test environments, as indicated in your license. Development and unit test conditions are described in "License [requirements"](#page-16-1) on page 5.
- If you intend to use the integration servers for production purposes, follow the instructions in ["Changing](#page-97-0) the operation mode" on page 86, to conform to the license that you have purchased.
	- If you have purchased Standard Edition, change the operation mode to standard.

### • **Full (unrestricted) license for IBM App Connect Enterprise**

If you have purchased a full (unrestricted) license and installed components from the full runtime package, all components that you create have an operation mode set to the default value of advanced, which is the correct setting for your license.

You can continue to work with all the components and associated resources that you have already created. For example, after you have completed verification, you might keep the resources that you have created for further development and unit test (subject to any restrictions that apply for unit test environments, as indicated in your license). Development and unit test conditions are described in "License [requirements"](#page-16-1) on page 5.

# <span id="page-97-0"></span>**Changing the operation mode**

Change the operation mode in which your integration servers are working by using the **mqsimode** command.

# **About this task**

You must change your configuration to ensure that your integration servers are running in the operation mode for which you have purchased a license. You can change the mode to standard, nonproduction, nonproductionfree, or advanced.

# **Procedure**

- 1. Run the **mqsimode** command with the **-o** parameter to change the operation mode, or without the **-o** parameter to view the current setting; for more information, see command.
- 2. Check for error messages. If you attempt to reconfigure your installation to a mode that is not sufficient for the deployed resources, the **mqsimode** command issues a warning indicating that changing the mode is not allowed. Resolve any violations, if required.
- 3. (Optional) Run the **mqsimode** command again to confirm that there are no violations.

# *Moving from Developer Edition*

If you want to move from Developer Edition to an alternative edition, you must uninstall Developer Edition before installing the new edition.

# **Before you begin**

Contact your IBM representative to upgrade your license.

# **Procedure**

To move from Developer Edition to an alternative edition, complete the following steps.

- 1. Stop all running integration servers, as described in "Starting an [integration](#page-261-0) server" on page 250.
- 2. Uninstall the Developer Edition.
- 3. Install your new licensed edition.
- 4. Restart your integration servers, which will now run in an unrestricted mode.

# <span id="page-98-1"></span>**Checking the operation mode**

Run the **mqsimode** command to report the operation mode that is being used by your IBM App Connect Enterprise installation.

# **About this task**

Use the **mqsimode** command on its own, without the **-o** parameter, to receive a report about the operation mode that is being used by your installation of IBM App Connect Enterprise, and a report about any mode violations. For example:

**mqsimode**

# <span id="page-98-0"></span>**Configuring the IBM App Connect Enterprise web user interface**

You can use the node.conf.yaml and server.conf.yaml configuration files to configure the port that is used to connect to the web user interface, and to secure the connection.

# **Before you begin**

Configure an integration node or server, by following the instructions described in ["Configuring](#page-129-0) an integration node by modifying the [node.conf.yaml](#page-129-0) file" on page 118 or ["Configuring](#page-183-0) an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172.

# **About this task**

The IBM App Connect Enterprise web user interface enables you to access integration node or integration server resources by using a web browser, and it provides integration administrators with a method of administering those resources. For more information about the web user interface, see web user interface. To learn some basics about administering IBM App Connect Enterprise with the web user interface, see the tutorial "Getting started - Exploring the Web UI" in the IBM App Connect Enterprise Toolkit.

# **Procedure**

1. Open the node.conf.yaml or server.conf.yaml configuration file for your integration node or server, by using a YAML editor.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor. However, you must ensure that you do not include any tab characters, which are invalid characters in YAML and would cause your configuration to fail. If you are using a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

Set the **RestAdminListener** properties, which control the settings for the web user interface:

2. Set the **port** property to the port to be used by the web user interface and the IBM App Connect Enterprise Toolkit. By default, this port is set to 4414.

- 3. Optional: If you want to secure the connection, set the following properties:
	- a) Set host: '*hostname*'

Specify the hostname where the integration node or integration server is running.

b) If you want to use basic authentication for users who log in to the web user interface, uncomment the following property:

#### **basicAuth: true**

Specify whether clients require a web username and password (true or false).

You also need to create at least one username and password, by running the **mqsiwebuseradmin** command as described in the later step section "Additional steps for security configuration".

c) If you want to use SSL or TLS to secure the connection:

Set the following properties:

#### **sslCertificate**

Specify the path to a certificate store for use in securing the REST Administration port, which is used by the Web User Interface and IBM App Connect Enterprise Toolkit, in the form /path/ to/serverPKCS.p12.

If you are using a .pem certificate, the **sslCertificate** is the full path to the server certificate key.

If you are using .p12 or .pfx certificate, the **sslCertificate** is the full path to the server certificate store file.

The certificate store cannot be in JKS format, and hence must be a separate certificate store from the certificate store that is used by the integration server for things such as HTTPS message flow nodes.

#### **sslPassword**

Specify the server certificate password alias, in the form adminRestApi::sslpwd.

If you are using a .pem certificate, the **sslPassword** is the full path to the server private key, which must be a standard private key and not an encrypted one.

If you are using .p12 or .pfx certificate, the **sslPassword** is the passphrase or alias to the passphrase of the certificate store.

You also need to set the password to be used for your server certificate, by running the **mqsisetdbparms** command as described in the later step section "Additional steps for security configuration".

d) If you want to use SSL client certificates (mutual authentication):

#### **requireClientCert**

Specify whether a certificate is to be requested from the client (true or false).

#### **caPath**

Specify the file path that contains certificate authority certificates; all files in this path are read.

- 4. If you want to view message flow statistics in the web user interface, you must also enable the reporting of message flow statistics and accounting data, as described in ["Configuring](#page-2740-0) the collection of message flow statistics by using a .yaml [configuration](#page-2740-0) file" on page 2729. The web user interface consumes message flow statistics and accounting data in JSON format, which means that you must include json as one of the values in the **outputFormat** property in the .conf.yaml configuration file.
- 5. If you want to view resource statistics in the web user interface, you must enable the reporting of these statistics as described in "Managing resource statistics [collection"](#page-2752-0) on page 2741.
- 6. Save the .yaml file. The properties that you set in the .yaml file take effect when the integration node or server is started. If you modify these properties again, you must also restart the integration node or server.

7. Restart the integration node or server for the changes to take effect.

Additional steps for security configuration:

8. If you set basicAuth: true, create one or more usernames and passwords that users must specify when they start the web user interface.

In the IBM App Connect Enterprise command console, create a username and password by issuing the **mqsiwebuseradmin** command. For example:

**mqsiwebuseradmin** -w c:\workdir\ACEServ1 -u admin -a password -c

For more information about configuring basic authentication, see ["Configuring](#page-2559-0) HTTP basic [authentication](#page-2559-0) for an integration node or server" on page 2548.

9. If you set sslCertificate and sslPassword to use SSL or TLS to secure the connection.

In the IBM App Connect Enterprise command console, use the **mqsisetdbparms** command to set the password to be used for your server certificate. For example:

**mqsisetdbparms** -w c:\workdir\ACEServ1 -n adminRestApi::sslpwd -u dummy -p password

For more information about configuring use of SSL or TLS to secure the connection, see ["Configuring](#page-2559-1) SSL or TLS for an [integration](#page-2559-1) node or server" on page 2548.

#### **Results**

You can now access the web user interface by opening a browser and specifying the host and port that you configured in the .yaml configuration file. For more information, see ["Accessing](#page-100-0) the web user [interface"](#page-100-0) on page 89.

# <span id="page-100-0"></span>**Accessing the web user interface**

You can use the IBM App Connect Enterprise web user interface to access integration node and integration server resources through a web browser.

#### **Before you begin**

Configure the web user interface, by completing the steps in ["Configuring](#page-98-0) the IBM App Connect Enterprise web user [interface"](#page-98-0) on page 87.

### **About this task**

When the web user interface has been configured (by modifying the node.conf.yaml or server.conf.yaml configuration file), you can access it by completing the following steps:

- 1. Start the web user interface, by using one of the following methods:
	- **From the IBM App Connect Enterprise Toolkit:** In the toolkit, right-click the integration node or server and select **Start web user interface** from the menu.
	- **From a web browser:** Enter the URL for the web user interface into a web browser, in the following form:

*protocol*://*hostname*:*port*

where:

- *protocol* is either http or https
- *hostname* is the host that you specified in the **host** property in the .yaml configuration file for the integration node or server (for example, localhost or 127.0.0.1)
- *port* identifies the port that is to be used for the web user interface and the toolkit, and must match the value that you set for the **port** property in the .yaml configuration file; by default this is set to 4414.

For example:

https://localhost:4414

or

https://127.0.0.1:4414

If the integration server is configured to require authentication for administrative tasks (that is, if the **basicAuth** property in the .yaml configuration file is set to true), you are prompted to enter your user ID and password.

2. If prompted, enter your user ID and password and log in to the system.

If the connection to the web user interface is not secured, you can access all data and resources without logging in. Users have permissions granted to them according to their role, so administrators and web users can have different access to resources based on their role. For more information about roles, see ["Role-based](#page-2514-0) security" on page 2503. For information about creating user accounts, see ["Managing](#page-2521-0) web user accounts" on page 2510.

# **Results**

A web browser window opens, in which you can view and administer your resources.

# <span id="page-101-0"></span>**Applying service to IBM App Connect Enterprise**

Install IBM App Connect Enterprise fix packs to get the latest service updates and fixes.

# **About this task**

Service updates and other fixes are delivered occasionally in the form of fix packs. You can find information about available fix packs on the IBM App Connect [Enterprise](https://www.ibm.com/support/home/product/N745722N02959K75/IBM_App_Connect_Enterprise) support web page.

IBM App Connect Enterprise fix packs are complete App Connect Enterprise installations and are installed in the same way as the initial product release. For more information, see ["Installing](#page-86-0) IBM App Connect [Enterprise](#page-86-0) software" on page 75. You can install a fix pack on the same computer as a previous release, or on a different computer. For more information about installing more than one fix pack (at the same or different levels) on a single computer, see ["Coexistence](#page-81-0) of IBM App Connect Enterprise 12.0 with previous [versions"](#page-81-0) on page 70.

When you have installed a fix pack, see New function added in and subsequent modification and fix packs for information about the function that is provided in that fix pack and in any previous fix packs.

IBM App Connect Enterprise supports interoperability between different fix packs of the same version. However, errors might occur if you create (or edit) an artifact or enable a new feature, and then use the artifact with a component that is using an earlier fix pack. For example, the following situations might generate errors:

- Editing source artifacts in the IBM App Connect Enterprise Toolkit that were created on an IBM App Connect Enterprise Toolkit that is using a later fix pack.
- Building BAR files from artifacts that were created on an IBM App Connect Enterprise Toolkit that is using a later fix pack than the build system.
- Deploying BAR files that were built by using a component that is using a later fix pack than the target integration server.
- Connecting a REST administration application (including the IBM App Connect Enterprise Toolkit and commands) to a remote integration server that is using a later fix pack.

It is good practice to ensure that downstream components (such as integration servers and build systems) are using the same or later fix pack as upstream components (such as the IBM App Connect Enterprise Toolkit). An alternative option is to ensure that you install the earliest common fix pack on the build systems so that you are warned about any incompatible options as early as possible.

If you installed the fix pack on the same computer as an existing installation of IBM App Connect Enterprise 12.0, complete the following steps to convert your integration nodes to run with the new code. These methods are valid only for switching an integration node between different fix pack levels that are associated with the same product code version. You must use the **mqsiextractcomponents** command to migrate an integration node to a different version and release.

# **Procedure**

•

On Windows, complete one of the following steps:

- Start the IBM App Connect Enterprise Console for the new fix pack level, and then start the integration node by using the **mqsistart** command.
- Start the IBM App Connect Enterprise Toolkit for the new fix pack level. Any local integration nodes that are stopped and configured to start automatically with the IBM App Connect Enterprise Toolkit use the product code that is associated with the version of the IBM App Connect Enterprise Toolkit.
- Start the integration node by using a script that first runs the **mqsiprofile** for the new fix pack level.
- If your integration node is configured to start as an IBM MQ service, you must manually update the IBM MQ Service definition on the queue manager that is associated with the integration node. This update enables the integration node to use the new code. For more information, see ["Applying](#page-103-0) service to an [integration](#page-103-0) node that starts under the control of an IBM MQ queue manager" on page [92.](#page-103-0)

#### •

On Linux:

- Start the IBM App Connect Enterprise Toolkit for the new fix pack level. Any local integration nodes that are stopped and configured to start automatically with the IBM App Connect Enterprise Toolkit use the product code that is associated with the version of the IBM App Connect Enterprise Toolkit.
- Run the **mqsiprofile** command from the new fix pack level, and start your integration node by using the **mqsistart** command.
- If your integration node is configured to start as an IBM MQ service, you must manually update the IBM MQ Service definition on the queue manager that is associated with the integration node. This update enables the integration node to use the new code. For more information, see ["Applying](#page-103-0) service to an [integration](#page-103-0) node that starts under the control of an IBM MQ queue manager" on page [92.](#page-103-0)

![](_page_103_Picture_0.jpeg)

- On AIX :
- Run the **mqsiprofile** command from the new fix pack level, and start your integration node by using the **mqsistart** command.
- If your integration node is configured to start as an IBM MQ service, you must manually update the IBM MQ Service definition on the queue manager that is associated with the integration node. This update enables the integration node to use the new code. For more information, see ["Applying](#page-103-0) service to an [integration](#page-103-0) node that starts under the control of an IBM MQ queue manager" on page [92.](#page-103-0)

# **What to do next**

You can use any Version 11.0 fix pack level of the IBM App Connect Enterprise Toolkit to deploy integration solutions to an integration server that runs any Version 11.0 fix pack level.

# <span id="page-103-0"></span>**Applying service to an integration node that starts under the control of an IBM MQ queue manager**

If an integration node starts under the control of an IBM MQ queue manager, you must manually update the WebSphere MQ Service definition on the queue manager that is associated with the integration node. This update enables the integration node to use the new code.

# **Procedure**

To update the IBM MQ Service definition on the queue manager, complete the following steps:

- 1. At a command line, type runmqsc *qmgr* where *qmgr* is the name of the queue manager that is associated with the integration node.
- 2. To display the current settings for the integration node type display service('*serviceName*'), where *serviceName* is the name of your IBM MQ service.

The output details the current settings, for example, when your integration node is running the IBM App Connect Enterprise Version 11.0 code, you might see the following output:

AMQ8629: Display service information details. SERVICE(MQSI\_*integrationNodeName*) CONTROL(QMGR) SERVTYPE(COMMAND) STARTCMD(C:\PROGRA~1\IBM\ACE\1100~1.0\server\bin\runMQService.bat) STARTARG(C:\PROGRA~1\IBM\ACE\1100~1.0\server\bin *integrationNodeName*) STOPCMD(C:\PROGRA~1\IBM\ACE\1100~1.0\server\bin\endMQService.bat) STOPARG(C:\PROGRA~1\IBM\ACE\1100~1.0\server\bin *integrationNodeName*) STDOUT(C:\PROGRA~3\IBM\MQSI\common\log\*integrationNodeName*.mqservice.log) STDERR(C:\PROGRA~3\IBM\MQSI\common\log\*integrationNodeName*.mqservice.log) DESCR( ) ALTDATE(2019-12-19) ALTTIME(11.07.52)

3. Provide new fully qualified values for the following parameters: **STARTCMD**, **STARTARG**, **STOPCMD**, and **STOPARG**, but preserve the existing command names.

For example, you might type the following command (on a single line) at the **runmsc** command line to change the integration node to use the IBM App Connect Enterprise Version 11.0.0.n code:

**Note:** If you are on Windows, you must use short names .

alter service('MQSI\_*integrationNodeName*') startcmd('C:\PROGRA~1\IBM\ACE\1100~1.n\server\bin\runMQService.bat') startarg('C:\PROGRA~1\IBM\ACE\1100~1.n\server\bin *integrationNodeName*') stopcmd('C:\PROGRA~1\IBM\ACE\1100~1.n\server\bin\endMQService.bat') stoparg('C:\PROGRA~1\IBM\ACE\1100~1.n\server\bin *integrationNodeName*')

where C:\PROGRA~1\IBM\ACE\1100~1.1 is the short name for C:\Program Files\IBM\ACE \11.0.0.1

If the IBM MQ service definition is changed, the message AMQ8624: IBM MQ service changed. is displayed.

# <span id="page-104-0"></span>**Uninstalling IBM App Connect Enterprise**

Remove IBM App Connect Enterprise, IBM App Connect Enterprise service, or other IBM App Connect Enterprise features from your computer.

# **Procedure**

1. Check that your user ID has the correct permissions to uninstall IBM App Connect Enterprise or IBM App Connect Enterprise features.

The requirements are defined in "Security [requirements"](#page-83-0) on page 72.

- 2. Follow the instructions that are provided in the appropriate topic:
	- ["Uninstalling](#page-104-1) IBM App Connect Enterprise on Windows" on page 93
	- ["Uninstalling](#page-105-0) IBM App Connect Enterprise on Linux and UNIX systems" on page 94

# **What to do next**

You might also want to uninstall complementary products. See the documentation that is provided by those products to complete this task.

- IBM DB2: See the DB2 product [documentation](https://www.ibm.com/docs/en/db2).
- IBM License Metric Tool: See the IBM License Metric Tool [website.](http://www-01.ibm.com/software/tivoli/products/license-metric-tool/)

# <span id="page-104-1"></span>**Uninstalling IBM App Connect Enterprise on Windows**

You can uninstall IBM App Connect Enterprise on Windows by using the Windows Control Panel, or by using silent mode.

# **Before you begin**

Delete any integration servers that are not required by removing the contents of their work directories.

# **Procedure**

Uninstall IBM App Connect Enterprise on Windows by completing the following steps.

- 1. Log on to the computer on which IBM App Connect Enterprise is installed.
- 2. Uninstall IBM App Connect Enterprise by using one of the following methods:
	- Windows Control Panel: Select **Control Panel** > **Programs** > **Programs and Features**, select the IBM App Connect Enterprise deployment that you want to uninstall, and click **Uninstall**.
	- Silent mode: Navigate to the directory where the installation file is located, and type the following command from an elevated command prompt (a command prompt where you have administrative privileges):

ACESetup12.0.*n*.0.exe /q /uninstall

# **Results**

You uninstalled IBM App Connect Enterprise.

**Note:** The following entities are created after the installation of IBM App Connect Enterprise and so they are not removed by the uninstallation wizard. You can manually remove the entities if you do not want to keep them.

- The IBM App Connect Enterprise configuration information in the work path directory; by default the work path directory is C:\ProgramData\IBM\MQSI.
- The IBM App Connect Enterprise Toolkit workspace; by default the workspace is C:\Users \*user\_name*\IBM\ACET12\workspace.
- The IBM App Connect Enterprise Toolkit configuration folder; by default the configuration folder is C: \Users\*user\_name*\AppData\Local\IBM\ACET12-config\12.0.*n*.0.
- The Windows services that are associated with each local integration node that is defined on your computer (if you did not delete the integration nodes before you uninstalled IBM App Connect Enterprise). For example, IBM Integration Bus Component TESTNODE\_*user\_name*.

# <span id="page-105-0"></span>**Uninstalling IBM App Connect Enterprise on Linux and UNIX systems**

You can uninstall IBM App Connect Enterprise on Linux and UNIX systems by using the same user ID that you used to install the product.

# **Before you begin**

Delete any integration servers that are not required, by removing the contents of their work directories.

# **Procedure**

- 1. Log on with the user ID that you used to install IBM App Connect Enterprise.
- 2. Delete the IBM App Connect Enterprise entities that you do not want to keep:
	- The IBM App Connect Enterprise installation directory. For example, *install\_dir*/ ace-12.0.*n*.0.
	- (Linux only) The IBM App Connect Enterprise Toolkit workspace directory. For example, \$HOME/ IBM/ACET12/workspace. Do not delete the workspace if you want to keep any development resources that you created, such as applications or libraries. You can use existing applications and libraries with another installation of IBM App Connect Enterprise.
	- The IBM App Connect Enterprise work path directory. For example, \$HOME/iibconfig for a singleuser deployment or /var/mqsi for a shared deployment. Do not delete the work path directory if you want to keep any integration nodes and integration servers that you created. You can use existing integration nodes and integration servers with another installation of IBM App Connect Enterprise.

# **Results**

You uninstalled IBM App Connect Enterprise.

# <span id="page-105-1"></span>**Uninstalling language packs from the IBM App Connect Enterprise Toolkit**

You can remove language packs from the IBM App Connect Enterprise Toolkit.

# **About this task**

If you have installed one or more language packs for the IBM App Connect Enterprise Toolkit, you can remove any of these language packs by using one of the following methods:

- ["Uninstalling](#page-105-2) language packs by using the IBM App Connect Enterprise Toolkit" on page 94
- ["Uninstalling](#page-106-0) language packs by using the command line" on page 95

# <span id="page-105-2"></span>**Uninstalling language packs by using the IBM App Connect Enterprise Toolkit**

# **Procedure**

- 1. Start the IBM App Connect Enterprise Toolkit.
- 2. From the menu, click **Help** > **About IBM App Connect Enterprise Toolkit**.
	- The **About IBM App Connect Enterprise Toolkit** dialog is displayed.
- 3. Click **Installation Details**.

The **IBM App Connect Enterprise Toolkit Installation Details** dialog is displayed and all the language packs that are installed are listed.

- 4. Select the language packs that you want to remove, click **Uninstall**, and then click **Finish**. The selected language packs are uninstalled and you are prompted to restart the IBM App Connect Enterprise Toolkit.
- 5. Click **Yes** to restart the IBM App Connect Enterprise Toolkit.

If your operating system locale is configured for one of the languages that is supported by the language packs you uninstalled, the IBM App Connect Enterprise Toolkit user interface is now displayed in English.

### **Results**

You have uninstalled one or more language packs from the IBM App Connect Enterprise Toolkit.

# <span id="page-106-0"></span>**Uninstalling language packs by using the command line**

### **Procedure**

At the command line, type the following command on a single line:

• On Windows:

```
InstallPath\common\jdk\jre\bin\java 
-jar InstallPath\tools\plugins\org.eclipse.equinox.launcher_1.3.0.v20130327-1446.jar 
-launcher InstallPath\tools\eclipse 
-application org.eclipse.equinox.p2.director 
-uninstallIU LanguagePack
```
• On Linux:

```
InstallPath/common/jdk/jre/bin/java 
-jar InstallPath/tools/plugins/org.eclipse.equinox.launcher_1.3.0.v20130327-1446.jar 
-launcher InstallPath/tools/eclipse 
-application org.eclipse.equinox.p2.director 
-uninstallIU LanguagePack
```
where:

#### *InstallPath*

Specifies the directory where IBM App Connect Enterprise is installed.

#### *LanguagePack*

Specifies the language pack or language packs that you want to uninstall:

- To uninstall Language Pack 1 only, type com.ibm.etools.ace.toolkit.nl1.feature.group
- To uninstall Language Pack 2 only, type com.ibm.etools.ace.toolkit.nl2.feature.group
- To uninstall Language Pack 2a only, type com.ibm.etools.ace.toolkit.nl2a.feature.group
- To uninstall more than one language pack, separate the entries with a comma.

For example, to uninstall Language Pack 1 and Language Pack 2 on Windows, where IBM App Connect Enterprise is installed in the default location, type the following command on a single line:

```
"C:\Program Files\IBM\ACE\12.0.n.0\common\jdk\jre\bin\java" 
-jar "C:\Program Files\IBM\ACE\12.0.n.0\tools\plugins
\org.eclipse.equinox.launcher_1.3.0.v20120522-1813.jar" 
-launcher "C:\Program Files\IBM\ACE\12.0.n.0\tools\eclipse" 
-application org.eclipse.equinox.p2.director
-uninstallIU
 com.ibm.etools.ace.toolkit.nl1.feature.group,com.ibm.etools.ace.toolkit.nl2.feature.group
```
A message is displayed listing the language packs that are being uninstalled. When the uninstallation is complete, a message is displayed that details how long the uninstallation took. For example:

Uninstalling com.ibm.etools.ace.toolkit.nl1.feature.group 11.0.0.v20180911-1900. Uninstalling com.ibm.etools.ace.toolkit.nl2.feature.group 11.0.0.v20180911-1900. Operation completed in 53088 ms.

### **Results**

You have uninstalled one or more language packs by using the command line.

# <span id="page-107-0"></span>**Installing and uninstalling complementary products**

IBM App Connect Enterprise works with several other products to provide complementary services.

# **About this task**

If you want to use these optional services in your IBM App Connect Enterprise environment, refer to the following installation information:

# <span id="page-107-1"></span>**Installing IBM MQ**

When you purchase a license for IBM App Connect Enterprise, your license entitles you to install IBM MQ for use by App Connect Enterprise, within the terms of the license.

# **About this task**

IBM MQ is fully supported by IBM App Connect Enterprise, and a subset of IBM App Connect Enterprise capabilities require access to IBM MQ components.

- Some capabilities require IBM MQ to be part of the IBM App Connect Enterprise [infrastructure,](#page-107-2) and you must associate a queue manager with the [integration](#page-107-2) server.
- Some capabilities do not require IBM MQ to be part of the IBM App Connect Enterprise [infrastructure,](#page-108-0) and you do not always need to associate a queue manager with the [integration](#page-108-0) server.
- Some [capabilities](#page-108-1) require access to IBM MQ, either locally or on a remote server.

#### <span id="page-107-2"></span>**Capabilities that require IBM MQ to be part of the IBM App Connect Enterprise infrastructure**

For these capabilities, you must install an IBM MQ server on the same machine as the integration server that is to use the capabilities, and you must associate a queue manager with the integration server or integration node by setting the **defaultQueueManager** configuration property. For more information about setting the configuration property, see either ["Configuring](#page-183-0) an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172 or "Configuring an integration node by modifying the [node.conf.yaml](#page-129-0) file" on [page](#page-129-0) 118.

For some capabilities, you must also complete additional configuration actions indicated in the "Additional configuration notes" column.

| Capability                 | Detail                                                                                         | Additional<br>configuration<br>notes                                                                                                                                                                                                                    |
|----------------------------|------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Managed<br>file<br>support | You<br>have<br>any<br>of<br>the<br>following<br>nodes<br>in<br>your<br>message<br>flows:       |                                                                                                                                                                                                                                                         |
|                            | •<br>node<br>•<br>node<br>•<br>node<br>•<br>node                                               |                                                                                                                                                                                                                                                         |
| High<br>availability       | You<br>have<br>multi-instance<br>integration<br>nodes.                                         |                                                                                                                                                                                                                                                         |
| High<br>availability       | You<br>are<br>using<br>the<br>HTTP<br>proxy<br>servlet<br>with<br>your<br>integration<br>node. | You<br>must<br>create<br>the<br>set<br>of<br>IBM App<br>Connect<br>Enterprise<br>queues<br>on<br>your<br>queue<br>manager;<br>see<br>"Creating<br>the<br>default<br>system<br>queues<br>on<br>an<br>IBM<br>MQ<br>queue<br>manager"<br>on<br>page<br>99. |

| Capability                                           | Detail                                                                                                                                           | Additional<br>configuration<br>notes                                                                                                                                                                                                                    |
|------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Load<br>balancing                                    | You<br>are<br>using<br>an<br>integration<br>node<br>listener<br>(instead<br>of<br>embedded<br>listeners)<br>with<br>your<br>integration<br>node. | You<br>must<br>create<br>the<br>set<br>of<br>IBM App<br>Connect<br>Enterprise<br>queues<br>on<br>your<br>queue<br>manager;<br>see<br>"Creating<br>the<br>default<br>system<br>queues<br>on<br>an<br>IBM<br>MQ<br>queue<br>manager"<br>on<br>page<br>99. |
| Global<br>coordination<br>of<br>transactions<br>(XA) | You<br>are<br>using<br>globally-coordinated<br>(XA)<br>transactions.                                                                             |                                                                                                                                                                                                                                                         |

#### <span id="page-108-0"></span>**Capabilities that do not require IBM MQ to be part of the infrastructure for your IBM App Connect Enterprise deployment**

For these capabilities, you must install either an IBM MQ client or an IBM MQ server on the same machine as the integration server or integration node that is to use the capabilities, but you do not need to associate a queue manager with the integration server or integration node unless specified in the "Additional configuration notes" column:

| Capability                       | Detail                                                                                   | Additional<br>configuration<br>notes |
|----------------------------------|------------------------------------------------------------------------------------------|--------------------------------------|
| Java<br>connectivity<br>and JDBC | You<br>have<br>one<br>of<br>the<br>following<br>nodes<br>in<br>your<br>message<br>flows: |                                      |
|                                  | •<br>node<br>•<br>node<br>•<br>node                                                      |                                      |

#### <span id="page-108-1"></span>**Capabilities that require access to IBM MQ, either locally or on a remote server**

For these capabilities, you must install an IBM MQ client or server either on the same machine as the integration server or on another machine that can be accessed through a client connection:

| Capability                     | Detail                                                                                                                                                                 | Additional<br>configuration<br>notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|--------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| IBM MQ<br>connectivity         | You<br>have<br>any<br>of<br>the<br>following<br>nodes<br>in<br>your<br>message<br>flows:<br>•<br>node<br>•<br>node<br>•<br>node<br>•<br>node                           | You<br>need<br>to<br>specify<br>a<br>queue<br>manager<br>on<br>the<br>integration<br>server<br>or<br>integration<br>node<br>only<br>if<br>you<br>want<br>to<br>use<br>the<br>queue<br>manager<br>by<br>default<br>for<br>your<br>MQ<br>connection.<br>For<br>more<br>information,<br>see<br>"Configuring<br>a<br>local<br>connection<br>to<br>IBM<br>MQ"<br>on<br>page<br>744 and<br>"Using<br>a<br>remote<br>default<br>queue<br>manager"<br>on<br>page<br>750.                                    |
| Advanced<br>data<br>processing | You<br>have<br>any<br>of<br>the<br>following<br>nodes<br>in<br>your<br>message<br>flows:<br>•<br>node<br>•<br>node<br>•<br>node<br>•<br>node<br>•<br>node<br>•<br>node | You<br>must<br>create<br>the<br>set<br>of<br>IBM App<br>Connect<br>Enterprise<br>queues<br>on<br>your<br>queue<br>manager,<br>as<br>described<br>in<br>"Creating<br>the<br>default<br>system<br>queues<br>on<br>an<br>IBM<br>MQ<br>queue<br>manager"<br>on<br>page<br>99.<br>You<br>must<br>configure<br>the<br>default<br>queue<br>manager<br>by<br>setting<br>either<br>the defaultQueueManager or<br>remoteDefaultQueueManager<br>property.<br>For<br>more<br>information,<br>see<br>"Processing |
|                                | •<br>node                                                                                                                                                              | events"<br>on<br>page<br>1819.                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |

| Capability                             | Detail                                                                                                                                                                                                                                                                                                       | Additional<br>configuration<br>notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
|----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                                        | •<br>node                                                                                                                                                                                                                                                                                                    | An<br>integration<br>server<br>that<br>supports<br>this<br>capability<br>must<br>not<br>share<br>a<br>queue<br>manager<br>with<br>another<br>integration<br>server<br>unless<br>a<br>unique<br>queue<br>prefix<br>is<br>set.<br>You<br>set<br>a<br>unique<br>queue<br>prefix<br>either<br>by<br>using<br>a<br>policy<br>or,<br>if<br>a<br>remote<br>default<br>queue<br>manager<br>is<br>being<br>used,<br>by<br>setting<br>the<br>replacementQueuePrefix<br>property.<br>For<br>more<br>information,<br>see<br>"Configuring<br>an<br>integration<br>server<br>to<br>use<br>a<br>remote<br>default<br>queue<br>manager"<br>on<br>page<br>751. |
|                                        |                                                                                                                                                                                                                                                                                                              | For<br>TimeoutNotification nodes using<br>Controlled<br>mode<br>on<br>a<br>managed<br>integration<br>server,<br>a<br>local<br>default<br>queue<br>manager<br>is<br>required.<br>For<br>TimeoutNotification nodes using<br>Controlled mode on an independent<br>integration<br>server,<br>either<br>a<br>local<br>default<br>queue<br>manager<br>or<br>a<br>remote<br>default<br>queue<br>manager<br>is<br>required.<br>For<br>TimeoutNotification nodes using<br>Automatic<br>mode,<br>no<br>queue<br>manager<br>is<br>required.                                                                                                              |
| Publish and<br>subscribe               | You<br>are<br>using<br>publish<br>and<br>subscribe<br>capabilities<br>to<br>emit<br>events<br>or<br>accounting<br>and<br>statistics<br>data<br>over<br>IBM MQ<br>and<br>MQTT.<br>For<br>more<br>information,<br>see<br>"Configuring<br>the<br>publication<br>of<br>event<br>messages"<br>on<br>page<br>2807. | By<br>default,<br>events<br>use<br>the<br>queue<br>manager<br>that<br>is<br>associated<br>with<br>the<br>integration<br>server<br>or<br>integration<br>node.<br>However,<br>you<br>can<br>use<br>a<br>policy<br>to<br>configure<br>events<br>to<br>use<br>a<br>different<br>queue<br>manager.                                                                                                                                                                                                                                                                                                                                                 |
| Transactional<br>support<br>for<br>SAP | You<br>have<br>any<br>of<br>the<br>following<br>nodes<br>in<br>your<br>message<br>flows:<br>•<br>node<br>•<br>node<br>•<br>node                                                                                                                                                                              | You<br>must<br>associate<br>a<br>queue<br>manager<br>with<br>the<br>integration<br>server<br>or<br>integration<br>node,<br>or<br>use<br>a<br>SAPConnection<br>policy<br>and<br>specify<br>a<br>CCDT<br>through<br>the<br>Shared TID store<br>client definition file<br>property.<br>The remoteDefaultQueueManager<br>setting<br>does<br>not<br>apply<br>to<br>these<br>nodes,<br>but<br>the<br>CCDT<br>can<br>specify<br>a<br>remote<br>queue<br>manager<br>to<br>achieve<br>the<br>same<br>effect.                                                                                                                                           |

- 1. To install IBM MQ components, see the IBM MQ product documentation: [http://www.ibm.com/](http://www.ibm.com/support/knowledgecenter/SSFKSJ_8.0.0/com.ibm.mq.ins.doc/q008250_.htm) [support/knowledgecenter/SSFKSJ\\_8.0.0/com.ibm.mq.ins.doc/q008250\\_.htm.](http://www.ibm.com/support/knowledgecenter/SSFKSJ_8.0.0/com.ibm.mq.ins.doc/q008250_.htm)
- 2. For capabilities listed in [Capabilities](#page-107-2) that require IBM MQ to be part of the IBM App Connect Enterprise [infrastructure,](#page-107-2) associate a queue manager with the integration server or integration node that is to use the capabilities.
- 3. Complete any additional configuration actions for the capability that you want to use, as indicated in the "Additional configuration notes" column of the tables above.

# <span id="page-110-0"></span>**Creating the default system queues on an IBM MQ queue manager**

You can create the default system queues on the queue manager that is associated with your integration server, by running a script.

# **Before you begin**

- You must have an IBM MQ server and a queue manager to use with your IBM App Connect Enterprise deployment. For more information about installing IBM MQ components, see the IBM MQ product documentation: [https://www.ibm.com/support/knowledgecenter/SSFKSJ\\_9.1.0/com.ibm.mq.ins.doc/](https://www.ibm.com/support/knowledgecenter/SSFKSJ_9.1.0/com.ibm.mq.ins.doc/q008320_.htm) [q008320\\_.htm.](https://www.ibm.com/support/knowledgecenter/SSFKSJ_9.1.0/com.ibm.mq.ins.doc/q008320_.htm)
- You must be a member of the mqm and mqbrkrs operating system groups.
- Ensure that the command environment is initialized, by running the **mqsiprofile** script command. For more information, see "Setting up a command [environment"](#page-75-1) on page 64.

# **About this task**

Some IBM App Connect Enterprise capabilities require access to IBM MQ components. Some of these capabilities require a set of default system queues to be created on the queue manager that is associated with the integration server. The default system queues are used to store information about in-flight messages. For more information about the capabilities that require the default system queues, see ["Installing](#page-107-1) IBM MQ" on page 96.

**Note:** By default, running the **iib\_createqueues** command disables IBM MQ channel authentication for the specified queue manager. If you want to enable channel authentication, you can modify the sample MQSC script, **iib\_queues\_create.mqsc**, that the command **iib\_createqueues** uses to define queues.

You cannot use a secured queue manager as the local default queue manager for an integration node or an integration server.

Complete the following steps to create the default system queues on Windows and Linux.

# **Procedure**

- 1. From the command environment (on Linux) or the IBM App Connect Enterprise Console (on Windows), navigate to the following directory:
	- *install\_dir*\server\sample\wmq
	- *install\_dir*/server/sample/wmq
- 2. Run the following command:
	- iib\_createqueues.cmd *qmgr\_name*
	- ./iib\_createqueues.sh *qmgr\_name iib\_group*

The *qmgr\_name* parameter specifies the name of the IBM MQ queue manager where you want to create the queues.

The *iib\_group* parameter specifies the primary group of the system account that runs the integration server.

# **Results**

•

The default IBM App Connect Enterprise queues are created on the queue manager.

To check that the queues were created, type the following commands:

```
runmqsc qmgr_name
```
A message is returned that lists the queues that were created:

| 1 : display queue(SYSTEM.BROKER*)                             |              |
|---------------------------------------------------------------|--------------|
| AMQ8409: Display Queue details.                               |              |
| QUEUE(SYSTEM.BROKER.ADAPTER.FAILED)                           | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.ADAPTER.INPROGRESS) TYPE(QLOCAL)          |              |
| QUEUE(SYSTEM.BROKER.ADAPTER.NEW)                              | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.ADAPTER.PROCESSED) TYPE(QLOCAL)           |              |
| QUEUE(SYSTEM.BROKER.ADAPTER.UNKNOWN)                          | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.ADMIN.STREAM)                             | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.AGGR.CONTROL)                             | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.AGGR.REPLY)                               | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.AGGR.REQUEST)                             | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.AGGR.TIMEOUT)                             | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.AGGR.UNKNOWN)                             | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.AUTH)                                     | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.CD.MODEL)                                 | TYPE(QMODEL) |
| QUEUE(SYSTEM.BROKER.CONTROL.QUEUE)                            | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.DC.AUTH)                                  | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.DC.BACKOUT)                               | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.DC.RECORD)                                | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.DEFAULT.STREAM)                           | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.EDA.COLLECTIONS)                          | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.EDA.EVENTS)                               | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.FTE.MODEL)                                | TYPE(QMODEL) |
| QUEUE(SYSTEM.BROKER.INTER.BROKER.COMMUNICATIONS) TYPE(QLOCAL) |              |
| QUEUE(SYSTEM.BROKER.MODEL.QUEUE)                              | TYPE(QMODEL) |
| QUEUE(SYSTEM.BROKER.SEQ.EXPIRY)                               | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.SEQ.GROUP)                                | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.SEQ.NUMBER)                               | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.TIMEOUT.QUEUE)                            | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.WS.ACK)                                   | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.WS.INPUT)                                 | TYPE(QLOCAL) |
| QUEUE(SYSTEM.BROKER.WS.REPLY)                                 | TYPE(QLOCAL) |

**Note:** You can delete the queues that are created for an integration server on a specified queue manager, by running the following MQSC command from the same directory:

runmqsc *qmgr\_name* < iib\_queues\_delete.mqsc

For more information about the **runmqsc** command, see [https://www.ibm.com/support/](https://www.ibm.com/support/knowledgecenter/SSFKSJ_9.1.0/com.ibm.mq.ref.adm.doc/q083460_.htm) [knowledgecenter/SSFKSJ\\_9.1.0/com.ibm.mq.ref.adm.doc/q083460\\_.htm.](https://www.ibm.com/support/knowledgecenter/SSFKSJ_9.1.0/com.ibm.mq.ref.adm.doc/q083460_.htm)

# <span id="page-111-0"></span>**Installing IBM License Metric Tool**

IBM License Metric Tool (ILMT) enables you to monitor the use of IBM (and other) software products.

# **About this task**

Use ITLM to perform the following software auditing functions:

- Monitor the licenses used by different machines.
- Help keep unnecessary licenses to a minimum.
- Guard against software license compliance problems.

Ensure that you choose the correct ILMT license for the IBM App Connect Enterprise edition that you have purchased. See ["Operation](#page-14-0) modes" on page 3.

If you are using one or more of the WebSphere Adapters with IBM App Connect Enterprise, you must activate ILMT to include those adapters, for example in monitoring activities. If you require this support, follow the instructions in "Activating IBM License Metric Tool for [WebSphere](#page-1119-0) Adapters" on page 1108.

If you intend to use any of the IBM App Connect Enterprise features that require MQ functionality, you can install and use IBM MQ within the terms of your IBM App Connect Enterprise license. For more information about using IBM MQ with IBM App Connect Enterprise, see ["Installing](#page-107-1) IBM MQ" on page [96](#page-107-1).

To find out more about using ILMT to monitor usage of IBM App Connect Enterprise and other IBM products, or to purchase ILMT, see the IBM License Metric Tool [website.](http://www-01.ibm.com/software/tivoli/products/license-metric-tool/)

For information about installing this product, see the IBM License Metric Tool [website.](http://www-01.ibm.com/software/tivoli/products/license-metric-tool/)

# <span id="page-114-0"></span>**Chapter 4. Configuring IBM App Connect Enterprise**

You can set up your application development environment to create, test, and deploy message flows and associated resources, and then configure IBM App Connect Enterprise to run in a production environment, either on premises or in a container. Alternatively, you can download an image from https://hub.docker.com/r/ibmcom/ace/ and run it in a Docker container, or you can create your own Docker images.

# **About this task**

IBM App Connect Enterprise provides an integration server component and an integration node component. You can configure an integration node as the central point of administrative control over a set of owned integration servers (typically in an on-premise environment), or you can configure integration servers that are run independently from any integration node (typically in a container environment).

This flexibility enables you to develop a solution that is best suited to the environment in which you intend to run your App Connect Enterprise applications. You can use integration nodes to provide management and control of your integration server processes, and to configure administration security for your resources. Alternatively, you can choose to develop and deploy your applications to an independent integration server quickly and easily, without the need to create and configure an integration node.

For information about configuring integration nodes and integration servers, see ["Configuring](#page-124-1) integration [nodes"](#page-124-1) on page 113 and ["Configuring](#page-178-0) integration servers" on page 167.

# **Procedure**

- 1. Set up your development environment, as described in ["Configuring](#page-114-1) the IBM App Connect Enterprise [Toolkit"](#page-114-1) on page 103.
- 2. Configure IBM App Connect Enterprise to run in a production environment, by following the instructions in one of the following topics:
	- ["Configuring](#page-121-0) App Connect Enterprise to run on premises (on a physical or virtual machine)" on page [110](#page-121-0)
	- ["Configuring](#page-122-0) App Connect Enterprise to run in a container" on page 111
	- ["Configuring](#page-122-1) App Connect Enterprise to run in Docker" on page 111

# <span id="page-114-1"></span>**Configuring the IBM App Connect Enterprise Toolkit**

Set up your application development environment on Linux on x86-64 or Windows 64-bit to create, test, and deploy message flows and associated resources. You can configure various settings in the IBM App Connect Enterprise Toolkit to suit your requirements and your working environment.

# **About this task**

Use the IBM App Connect Enterprise tutorials to help you get started with developing integration solutions. The tutorials are in the Tutorials Gallery, which you can find by clicking **Help** > **Tutorials Gallery** in the IBM App Connect Enterprise Toolkit. When you have tried out your first few tutorials, you can set up an environment that can support your application developers.

When you start the IBM App Connect Enterprise Toolkit, a workbench session opens, which you can use to create, configure, and manage your application development resources. You can configure your workbench session in various ways to suit your working environment and preferences. These options are described in ["Configuring](#page-114-1) the IBM App Connect Enterprise Toolkit" on page 103.

If you are planning to run your IBM App Connect Enterprise integrations in a container, you will need to create and configure your integration servers. If you are planning to run your integrations on premises (on a physical or virtual machine), you will need to create your integration servers and at least one integration node.

The following topics show you how to configure aspects of the IBM App Connect Enterprise Toolkit.

# **Results**

A minimum display resolution of at least 1024 x 768 is required for some dialog boxes, such as the **Preferences** dialog box.

# <span id="page-115-0"></span>**Starting the App Connect Enterprise Toolkit**

Use the development environment on Linux or Windows to develop your message flows.

# **Before you begin**

Install the IBM App Connect Enterprise Toolkit; for more information, see ["Installing](#page-86-0) IBM App Connect [Enterprise](#page-86-0) software" on page 75.

# **Procedure**

To start using your development environment, complete the following steps.

1. Start the App Connect Enterprise Toolkit in the following way:

• From the installation directory, for example \$HOME/ace-11.0.0.0, type the following text:

./ace toolkit

• Search for **IBM App Connect Enterprise Toolkit 12.0.n** and start it.

Your IBM App Connect Enterprise Toolkit session opens, and displays the **Welcome** page. You can tailor various settings in the IBM App Connect Enterprise Toolkit to suit your requirements and your working environment; for example, the colors and fonts. These options are described in ["Configuring](#page-114-1) the IBM App Connect [Enterprise](#page-114-1) Toolkit" on page 103.

2. Close the **Welcome** page.

You can return to the **Welcome** page later by clicking **Help** > **Welcome**. If more than one option is listed, select IBM App Connect Enterprise.

3. In the Integration Development perspective, select the Integration Explorer view.

Your configuration might be affected by the operation mode in which IBM App Connect Enterprise is running. The default operation mode is advanced mode, in which your integration servers run with no restrictions. Check with your integration administrator which operation mode applies to your organization; you might have to change the mode of your integration node or servers after you have created them. For more information about operation modes, see ["Operation](#page-14-0) modes" on page 3.

4. If you are planning to run your integration in a container, you must configure at least one integration server.

For more information, see "Configuring an integration server by modifying the [server.conf.yaml](#page-183-0) file" on [page](#page-183-0) 172.

5. If you are planning to run your integration on premises (on a physical or virtual machine), you must have at least one integration node with at least one associated integration server.

For information about how to create an integration node, see "Creating an [integration](#page-125-0) node" on page [114](#page-125-0). To add integration servers to your integration node, right-click the integration node, and click **New** > **Integration Server**. Enter a name for your integration server, and click **OK**.

The integration server is the runtime environment in which your message flows run. You can create many integration servers on a single integration node, and you can deploy your message flows to one or more integration servers on one or more integration nodes.

For more detailed instructions about this task, see "Creating an [integration](#page-179-0) server" on page 168.

# **Results**

Your configuration is now ready to use.

# **What to do next**

You can start to develop resources to deploy to your integration server. You can create your own message flows, or you can use the patterns and samples that are provided to get you started. For details of these options, see Chapter 6, ["Developing](#page-492-0) integration solutions," on page 481.

This task has covered the minimum set of steps that you must complete to create an integration server and (optionally) an integration node, and to configure your development environment. Typically, as an application developer, you are working in a single platform environment to create, deploy, and test your message flows before they are ready for use in a test of production environment.

More options are available for enhanced configurations, including policies. When the requirements of your message flows extend beyond this basic configuration, and you need additional configuration to support those requirements, you can find details of these more advanced options in ["Configuring](#page-121-0) App Connect Enterprise to run on premises (on a physical or virtual [machine\)"](#page-121-0) on page 110 and ["Configuring](#page-122-0) App Connect Enterprise to run in a [container"](#page-122-0) on page 111.

# <span id="page-116-0"></span>**Changing IBM App Connect Enterprise Toolkit preferences**

The IBM App Connect Enterprise Toolkit has many preferences that you can change to suit your requirements. Some of these preferences are specific to IBM App Connect Enterprise. Other preferences control more general options, such as the colors and fonts in which information is displayed.

# **Procedure**

To access the IBM App Connect Enterprise Toolkit preferences, complete the following steps.

- 1. Select **Window** > **Preferences**.
- 2. Click the plus sign that is associated with **General**, typically the first entry in the left pane.

An expanded list of options appears, Select the aspect of the IBM App Connect Enterprise Toolkit that you want to modify. These options might be of interest:

#### **Startup and shutdown**

Display or suppress the dialog that prompts you to confirm the workspace location when you start IBM App Connect Enterprise Toolkit. By default, the dialog is suppressed.

Specify whether to display the dialog box that prompts you to confirm shutdown of the IBM App Connect Enterprise Toolkit.

#### **Appearance**

Change the default fonts and colors that appear in the IBM App Connect Enterprise Toolkit.

#### **Perspectives**

Choose whether to open a new perspective in a new window.

3. When you have made your changes, click **OK** to close the Preferences dialog.

# **What to do next**

Below the General category in the Preference dialog, there are items that refer specifically to IBM App Connect Enterprise resources, such as message flows. Review the following topics for information about setting preferences and other values that are specific to your use of these resources:

- Message flow preferences
- "Changing ESQL [preferences"](#page-1636-0) on page 1625
- "Message Sets: Configuring message set [preferences"](#page-2260-0) on page 2249
- "Testing and [troubleshooting](#page-658-0) message flows" on page 647

# <span id="page-117-0"></span>**Changing workbench capabilities**

You can configure the workbench to disable access to some of the functional capabilities of IBM App Connect Enterprise.

# **About this task**

**Capabilities** is an Eclipse concept that allows you to enable or disable the components of a product. By default, all components of the workbench are enabled.

To access the workbench capabilities:

# **Procedure**

- 1. Select **Window** > **Preferences**.
- 2. Click the plus sign associated with **General**.

An expanded list of options appears.

3. Click **Capabilities**.

You can use the capabilities that are listed to enable or disable various product components; the capabilities are grouped according to a set of predefined categories.

4. Select **IBM Integration Toolkit** from the list of capabilities that is displayed, and select the **Advanced** button.

A window opens that has a check box for each of the predefined categories.

5. Select the check boxes for the categories that you want to either enable or disable; click either the **Enable All** or **Disable All** button and click **OK**.

A pane describes the functionality that is enabled following this action.

# **What to do next**

The predefined categories for the workbench are listed together with a reference to more information about the relevant functional area of IBM App Connect Enterprise:

- **IBM Integration Toolkit - Administration**. See Chapter 5, ["Administering](#page-254-0) IBM App Connect Enterprise," on [page](#page-254-0) 243.
- **IBM Integration Toolkit - Core**. See #unique\_127.
- **IBM Integration Toolkit - Development**. See Chapter 6, ["Developing](#page-492-0) integration solutions," on page [481.](#page-492-0)

# <span id="page-118-0"></span>**Configuring CVS to run with the IBM App Connect Enterprise Toolkit**

Install CVS as a normal program by following the usual prompts. Not all versions of *CVSNT* are supported by Eclipse.

# **Procedure**

- <span id="page-118-2"></span>1. Configure CVS by carrying out the following tasks:
	- a) Create a directory on your computer, for example, on Windows c:\CVSRepository.
	- b) Start the *CVSNT* control panel.

Select **Start** > **Programs** > **CVSNT** to see the icon on the desktop.

- c) Stop both the CVS Service and the CVS Lock Service.
- d) Select the Repositories tag, click **Add** and create a new repository. Note that no entry appears on the screen the first time that you do this.
- e) Use the ... button on the next window to select the directory that you created in step ["1.a"](#page-118-2) on [page](#page-118-2) 107 and click **OK**.

Note that when CVS has finished formatting its repository the backslash in the directory name is changed to a forward slash.

- f) Select the Service Status tab and restart both the CVS Service and the CVS Lock Service.
- <span id="page-118-3"></span>2. Enable the CVS Revision tag to be populated in the Eclipse Version fields in the IBM App Connect Enterprise Toolkit.

To do this on Windows:

- a) Select Window->Preferences
- b) Expand the Team section and click **CVS**
- c) Use the drop down in the **Default keyword substitution:** field and set the value to ASCII with keyword expansion(-kkv)
- 3. Add the IBM App Connect Enterprise file types to the Eclipse CVS configuration.

To do this:

- a) Select **File Content** in the Team section of the window you opened in step "2" on [page](#page-118-3) 107
- b) Click **Add** and add msgflow as an allowable file extension.

Ensure that the value is set to ASCII.

- c) Repeat the above procedure for the following file extensions that the integration node uses:
	- esql
	- mset
	- mxsd

If you use CVS to store other file types, for example, COBOL copybooks add the appropriate file types as well.

d) Click **OK** when you have finished.

# <span id="page-118-1"></span>**Configuring the IBM App Connect Enterprise Toolkit to run Rational ClearCase**

To use Rational ® ClearCase® with the IBM App Connect Enterprise Toolkit, install Rational ClearCase Remote Client for Eclipse.

# **About this task**

To enable Rational ClearCase in the IBM App Connect Enterprise Toolkit you must install Rational ClearCase Remote Client for Eclipse version 7.1.2.9 or later; see [http://www.ibm.com/](http://www.ibm.com/support/knowledgecenter/SSSH27_7.1.2/com.ibm.rational.clearcase.cc_ms_install.doc/topics/t_install_ccrc_eclipse.htm) [support/knowledgecenter/SSSH27\\_7.1.2/com.ibm.rational.clearcase.cc\\_ms\\_install.doc/topics/](http://www.ibm.com/support/knowledgecenter/SSSH27_7.1.2/com.ibm.rational.clearcase.cc_ms_install.doc/topics/t_install_ccrc_eclipse.htm) [t\\_install\\_ccrc\\_eclipse.htm.](http://www.ibm.com/support/knowledgecenter/SSSH27_7.1.2/com.ibm.rational.clearcase.cc_ms_install.doc/topics/t_install_ccrc_eclipse.htm) Follow the instructions to install Rational ClearCase Remote Client for Eclipse on Eclipse 3.4.

For information about the system requirements for Rational ClearCase Remote Client for Eclipse, see [http://www.ibm.com/support/docview.wss?uid=swg21224586.](http://www.ibm.com/support/docview.wss?uid=swg21224586)

# **Results**

After you enable the ClearCase capability, the ClearCase menu is displayed in the Integration Development perspective.

### **What to do next**

To work with ClearCase:

- 1. Click **ClearCase** > **Connect to Rational ClearCase**.
- 2. Right-click your project and click **Team** > **Add to Version Control** to add your projects to the ClearCase source control.
- 3. After you add your projects to the ClearCase source control, you can perform ClearCase operations.

# <span id="page-119-0"></span>**Creating a working set**

Create a working set to limit the number of resources that are displayed in the Application Development view.

# **Before you begin**

To read about working sets, see Working sets.

# **About this task**

By creating and using a working set, you can reduce the visual complexity of what is displayed in the Application Development view, making it easier to manage and work with your projects.

To create a new working set, complete the following steps:

# **Procedure**

1. Click the arrow on the toolbar of the Application Development view, then click **Select Working Set**.

A list is displayed containing existing working sets. A working set is created automatically when you create an application or library. The names of these working sets are enclosed by brackets; for example [Application1].

- 2. To open the **New Working Set** wizard, click **New**.
- 3. Select a type for the new working set (for example, Integration node), then click **Next**.
- 4. Enter a name for the working set.
- 5. Select the resources that you want to include in this working set. You can also include all the projects that are dependent on your selected resources by selecting **Automatically include dependent projects in this working set**.
- 6. Click **Finish**.

# **Results**

The new working set is created.

# **What to do next**

• To show only the resources in a working set, click the arrow on the toolbar of the Application Development view, click **Select Working Set**, then select the relevant working set. If you select the working set that is created automatically for an application or library (as indicated by brackets; for example, [Application1]), the Application Development view shows only the selected container and its contents.

- To edit the selected working set, click the arrow on the toolbar of the Application Development view, then click **Edit Active Working Set**. When you delete the active working set, all resources are shown automatically. You cannot edit the working sets that are created automatically for an application or library, as indicated by brackets; for example, [Application1].
- To delete the selected working set, click the arrow on the toolbar of the Application Development view, click **Select Working Set**, then click **Remove**.
- To show all resources, click the arrow on the toolbar of the Application Development view, then

click **Deselect Working Set**. Alternatively, click the **Remove all filters** icon on the toolbar of the Application Development view.

# <span id="page-120-0"></span>**Integrating the Rational Team Concert client with the IBM App Connect Enterprise Toolkit**

You can integrate the Rational Team Concert client with the IBM App Connect Enterprise Toolkit.

# **About this task**

To integrate the Rational Team Concert client with the IBM App Connect Enterprise Toolkit, complete the following steps.

The supported versions of Rational Team Concert are V4.0.3 or later, and V5.0 or later, with Eclipse 4.2.2 support.

# **Procedure**

- 1. Download the Rational Team Concert client.
	- a) Navigate to the Rational Team Concert download site: [https://jazz.net/downloads/rational-team](https://jazz.net/downloads/rational-team-concert/)[concert/](https://jazz.net/downloads/rational-team-concert/).
	- b) Select the client that you want and click **More download options**. For example, select **Rational Team Concert 5.0.2** if you want the Rational Team Concert V5.0.2 client.
	- c) Select **p2 Install Repository** in the **Plain .zip Files** section to select the p2 install repository.
	- d) Sign in to Jazz® and locate the p2 install directory. For example, the p2 install repository for the Rational Team Concert V5.0.2 client is RTC-Clientp2Repo-5.0.2.zip.
	- e) Unzip the p2 install repository into a local directory.
- <span id="page-120-1"></span>2. Start the IBM App Connect Enterprise Toolkit and select **Help** > **Install New Software**.
- 3. In the **Available Software** window, click **Add**.
- 4. In the **Add Repository** window, click **Archive**, navigate to the local directory in which you unzipped the p2 install repository in step ["1.e"](#page-120-1) on page 109, and click **OK**.
- 5. Ensure that **Group items by category** is selected, and then select **Rational Team Concert Client (extend an Eclipse installation)**.
- 6. Click **Next**, then **Next** again in the **Install Details** window.
- 7. Accept the terms of the license agreement and click **Finish**.

A security warning window opens during the installation because the Rational Team Concert client bundles and features are not signed.

- 8. Click **OK** to complete the installation.
- 9. Click **Restart Now** when prompted to restart the IBM App Connect Enterprise Toolkit.

# **What to do next**

To work with Rational Team Concert source control:

- 1. Start the IBM App Connect Enterprise Toolkit.
- 2. Open the Work Items perspective and click **Window** > **Open Perspective** > **Other** > **Work Items**.
- 3. Click the **Create Repository Connection** link in the Team Artifacts view.
- 4. Follow the dialog and enter the information given to you by your Jazz administrator.
- 5. To add your project to the repository, right-click the project and select **Team** > **Share Project**.
- 6. In the Share Project window, select Jazz Source Control as the repository type.

See Getting started in your Rational Team Concert ® source control [workspace](http://www.ibm.com/support/knowledgecenter/SSCP65_5.0.2/com.ibm.team.scm.doc/topics/c_managing_source_code.html) for more details about the Rational Team Concert source control operations.

You can also use the Jazz Team Build as your build engine for the IBM App Connect Enterprise Toolkit; see [Building with Jazz](http://www.ibm.com/support/knowledgecenter/SSCP65_5.0.2/com.ibm.team.build.doc/topics/t_build_overview.html) Team Build for more information.

# <span id="page-121-0"></span>**Configuring App Connect Enterprise to run on premises (on a physical or virtual machine)**

You can create one or more integration nodes on one or more computers, and configure them on your test and production systems to process messages that contain your business data.

# **About this task**

On Linux and Windows systems, you can install IBM App Connect Enterprise and the IBM App Connect Enterprise Toolkit, and start developing your applications. You can also configure an environment for more advanced application development and unit test, as described in ["Configuring](#page-114-1) the IBM App Connect [Enterprise](#page-114-1) Toolkit" on page 103.

Use the information in this section to plan and configure the resources that you need to run on premises. Alternatively, you can configure App Connect [Enterprise](#page-122-0) to run in a container or in [Docker.](#page-122-1)

- 1. Plan your system; see "Planning an IBM App Connect Enterprise [environment"](#page-19-0) on page 8.
- 2. Ensure that you have the correct authorization and permissions to create and access components. For more information, see ["Authorization](#page-2503-0) for configuration tasks" on page 2492 and ["Security](#page-2643-0) for runtime [components"](#page-2643-0) on page 2632.
- 3. Create the components, as described in ["Configuring](#page-124-1) integration nodes" on page 113 and ["Configuring](#page-178-0) integration servers" on page 167.
- 4. If you want to ensure that you are using the correct operation mode for your license, see ["Checking](#page-98-1) the [operation](#page-98-1) mode" on page 87 and ["Changing](#page-97-0) the operation mode" on page 86.
- 5. Create and configure the [databases.](#page-193-1)
- 6. If you want to ensure the data integrity of transactions, Configure global [coordination](#page-713-0) of transactions.
- 7. If you want to connect to external resources such as Enterprise Information Systems, IMS, or JMS, Configure [properties](#page-219-0) to connect to external resources.
- 8. If you want to configure the storage of events for aggregation, Collector, resequence, or timeout nodes, or configure monitoring event sources, Configure internal [resources](#page-240-0) that are required by [message](#page-240-0) flows.
- 9. If you want to view objects in a different language or code page, [Change](#page-248-0) the locale.
- 10. If you want to operate your IBM App Connect Enterprise instances in a highly available configuration; see ["Configuring](#page-131-1) integration nodes for high availability" on page 120.
- 11. If you want to operate your integration node as an IBM MQ service; see ["Configuring](#page-177-0) an integration node as an IBM MQ [service"](#page-177-0) on page 166.

# <span id="page-122-0"></span>**Configuring App Connect Enterprise to run in a container**

You can configure one or more integration servers and deploy them to run in a container, where they will process messages that contain your business data.

# **About this task**

On Linux and Windows systems, you can install IBM App Connect Enterprise and the IBM App Connect Enterprise Toolkit, and start developing your applications. You can also configure an environment for more advanced application development and unit test, as described in ["Configuring](#page-114-1) the IBM App Connect [Enterprise](#page-114-1) Toolkit" on page 103.

Use the information in this section to plan and configure the resources that you need to run in a container. Alternatively, you can configure App Connect [Enterprise](#page-121-0) to run on premises or in [Docker](#page-122-1).

If you are intending to run App Connect Enterprise in a container, you can develop and deploy your applications to an independent integration server quickly and easily, without the need to create and configure an integration node.

# **Procedure**

Configure App Connect Enterprise to run in a container by following these steps:

- 1. Plan your system; see "Planning an IBM App Connect Enterprise [environment"](#page-19-0) on page 8.
- 2. Configure security for the integration server, as described in "Configuring HTTP basic [authentication](#page-2559-0) for an [integration](#page-2559-0) node or server" on page 2548 and ["Configuring](#page-2559-1) SSL or TLS for an integration node or [server"](#page-2559-1) on page 2548.
- 3. Create and configure your integration servers, as described in ["Configuring](#page-178-0) integration servers" on [page](#page-178-0) 167.
- 4. If you want to ensure that you are using the correct operation mode for your license, see ["Checking](#page-98-1) the [operation](#page-98-1) mode" on page 87 and ["Changing](#page-97-0) the operation mode" on page 86.
- 5. Create and configure the [databases](#page-193-1).
- 6. If you want to connect to external resources such as Enterprise Information Systems, IMS, or JMS, Configure [properties](#page-219-0) to connect to external resources.
- 7. If you want to configure the storage of events for aggregation, Collector, resequence, or timeout nodes, or configure monitoring event sources, Configure internal [resources](#page-240-0) that are required by message [flows](#page-240-0).
- 8. If you want to view objects in a different language or code page, [Change](#page-248-0) the locale.

# <span id="page-122-1"></span>**Configuring App Connect Enterprise to run in Docker**

You can configure IBM App Connect Enterprise to run in a Docker container on AIX, Linux, and Windows systems, and in IBM z/OS Container Extensions (zCX).

# **About this task**

You can use Docker to package an integration server into a standardized unit for software development. Changes to your IBM App Connect Enterprise environment can then be deployed to test and staging systems quickly and easily, which can be a major benefit to continuous delivery in your enterprise. You can choose to build specific configurations into your IBM App Connect Enterprise Docker images, such as integration servers where particular applications are deployed. Or you can choose to start a Docker container from the image, then deploy changes to the running integration server.

You can create your own Docker images by using the supplied files on ot4i (at [https://github.com/ot4i/](https://github.com/ot4i/ace-docker) [ace-docker\)](https://github.com/ot4i/ace-docker). Alternatively, you can download a pre-built image of the IBM App Connect Enterprise for Developers edition (on selected platforms) to run in a Docker container. For more information, see Obtaining the IBM App Connect Enterprise server image from the [IBM Cloud](https://www.ibm.com/docs/en/app-connect/containers_cd?topic=obtaining-app-connect-enterprise-server-image-from-cloud-container-registry) Container Registry. A prebuilt image is not currently available for download for IBM z/OS Container Extensions (zCX).

Use the information in the following topics to help you plan, install, and configure IBM App Connect Enterprise to run in Docker:

- "Docker support on Linux [systems"](#page-123-0) on page 112
- "Stopping an IBM App Connect Enterprise Docker [container"](#page-123-1) on page 112
- "Building a sample IBM App Connect [Enterprise](#page-124-0) image using Docker" on page 113

# **What to do next**

For more information about using Docker with IBM App Connect Enterprise, see [Running IBM App](https://github.com/ot4i/ace-docker) Connect [Enterprise](https://github.com/ot4i/ace-docker) in a Docker container.

# <span id="page-123-0"></span>**Docker support on Linux systems**

IBM App Connect Enterprise supports the use of Docker for hosting production servers, and for development and test environments. You can configure IBM App Connect Enterprise to run in a Docker container on AIX, Linux, and Windows systems, and in IBM z/OS Container Extensions (zCX).

# **About this task**

For the latest information about version numbers and supported environments, see the system requirements information on the IBM [Support](http://www-01.ibm.com/support/docview.wss?uid=swg27050962) web pages.

When you are running IBM App Connect Enterprise in a Docker container, you can build your own Docker images or you can use the samples that are provided. Note the following requirements:

- You must use Docker v1.7 or higher.
- The Docker guest must be an IBM App Connect Enterprise supported operating system.
- The host on which the Docker container is running must use a Linux kernel at level 3.10 or later.
- IBM App Connect Enterprise has no specific requirements for kernel configuration parameters, but other supporting products such as IBM MQ might have additional requirements.
- As advised in the Docker documentation, if you want data that is related to IBM App Connect Enterprise to be persisted independently of the container lifecycle, you must ensure that it is stored on a Docker volume. For more information, see <https://docs.docker.com/engine/tutorials/dockervolumes/>.
- To receive IBM support, you must have the following:
	- A means of capturing syslog messages.
	- A means of running commands against the running node; for example, by using docker exec bash -c mqsilist with the mqsiprofile set on login, or through ssh.
	- Access to the workpath directories, for diagnostic purposes.

For more information about Linux support, see IBM App Connect Enterprise system [requirements](https://www.ibm.com/software/reports/compatibility/clarity-reports/report/html/softwareReqsForProduct?deliverableId=9305DA803ED511E7BE8E09C6CE305F89&osPlatform=Linux) for Linux [systems](https://www.ibm.com/software/reports/compatibility/clarity-reports/report/html/softwareReqsForProduct?deliverableId=9305DA803ED511E7BE8E09C6CE305F89&osPlatform=Linux):

# <span id="page-123-1"></span>**Stopping an IBM App Connect Enterprise Docker container**

You can stop your IBM App Connect Enterprise Docker container by running the docker stop command or by pressing Ctrl-C. You can configure IBM App Connect Enterprise to run in a Docker container on AIX, Linux, and Windows systems, and in IBM z/OS Container Extensions (zCX).

# **About this task**

You can stop a Docker container by using one of the following methods:

- If the container is running with a pseudo-TTY allocated (by specifying the **-t** flag on the docker run command), you can stop it by pressing Ctrl-C. The signal is caught by the integration server, which shuts down gracefully.
- Run the docker stop command against the running container, as shown in the following example:

docker stop myAce

# <span id="page-124-0"></span>**Building a sample IBM App Connect Enterprise image using Docker**

You can build a sample IBM App Connect Enterprise Docker image. You can configure IBM App Connect Enterprise to run in a Docker container on AIX, Linux, and Windows systems, and in IBM z/OS Container Extensions (zCX).

# **About this task**

To run IBM App Connect Enterprise in a Docker container, you must first build a base image containing an installation of IBM App Connect Enterprise. Instructions are available in the IBM App Connect Enterprise GitHub repository, at <https://github.com/ot4i/ace-docker>. Alternatively, you can download an image of the IBM App Connect Enterprise for Developers edition (for selected platforms) from [https://hub.docker.com/](https://hub.docker.com/r/ibmcom/ace/) [r/ibmcom/ace/](https://hub.docker.com/r/ibmcom/ace/) and use this to run a Docker container.

If you plan to use IBM z/OS Container Extensions (zCX), ensure that you have installed the Linux on zSeries package. Until APAR OA59111 is available, you can build an image on IBM z/OS Container Extensions (zCX) only by using the experimental Ubuntu Dockerfiles. A pre-built image is not currently available for download for IBM z/OS Container Extensions (zCX).

A Dockerfile is a set of instructions for building a Docker image. Images can be stored in local or remote registries, and are used to create a running Docker container. To build the image, Docker executes the instructions in the Dockerfile. Each instruction causes a new image layer to be created. Docker best practice guidelines recommend that you keep the number of Dockerfile instructions to a minimum, because the number of layers in an image might be limited. The guidelines, which are available at [https://](https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices) [docs.docker.com/engine/userguide/eng-image/dockerfile\\_best-practices](https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices), suggest that you "find the balance between readability (and thus long-term maintainability) of the Dockerfile and minimizing the number of layers it uses. Be strategic and cautious about the number of layers you use."

The following GitHub repository contains a Dockerfile and some additional files that show how you can build an IBM App Connect Enterprise Docker image: <https://github.com/ot4i/ace-docker>.

If you do not have access to the GitHub CLI (which is not currently available on IBM z/OS Container Extensions (zCX)), you can obtain the contents of the repository by running the following curl command:

```
curl -Lk https://github.com/ot4i/ace-docker/tarball/master | tar xz
```
# <span id="page-124-1"></span>**Configuring integration nodes**

Create and configure the integration node that you want on the operating system of your choice.

# **Before you begin**

Ensure that the following requirements are met:

- Your user ID has the correct authorizations to perform the task. The authorizations are defined in Security requirements for administrative tasks.
- On Windows: you have created <sup>a</sup> user ID to be used as the service user ID. You specify this ID when you create the integration node; it is used to run the integration node.

For more information about user ID authorization and creation, refer to ["Planning](#page-28-0) for security" on page [17.](#page-28-0)

• You have initialized the command environment on distributed systems; see "Setting up a [command](#page-75-1) [environment"](#page-75-1) on page 64.

# **About this task**

When you have created your physical components, you can administer your test and production environments programmatically by using the IBM Integration API.

This collection of tasks uses specific resource names and user IDs. These names are examples only; you can use your own names. Follow existing naming conventions for IBM MQ and other resources.

# **Procedure**

- Create an integration node by following in the instructions in "Creating an [integration](#page-125-0) node" on page [114](#page-125-0).
- Verify that the integration node is created by following the instructions in "Verifying an [integration](#page-131-0) [node"](#page-131-0) on page 120.
- Modify the integration node by following the instructions in ["Configuring](#page-129-0) an integration node by modifying the [node.conf.yaml](#page-129-0) file" on page 118.
- (Optional) If you are developing message flows that include resources such as the WebSphere Adapters nodes, IMS nodes, or the CICSRequest node, you must set up your environment to support these applications. Details of the setup that you require is in "Configuring the [environment](#page-193-0) to access external [applications](#page-193-0) and resources" on page 182.
- (Optional) If you are working with web services message flows and want to ensure reliable messaging, you can configure WS-RM using policy sets. See "Web Services Reliable [Messaging"](#page-829-0) on page 818.
- (Optional) You can use WS-Security with your web services message flows to provide quality of protection through message integrity, message confidentiality, and single message authentication. See ["WS-Security"](#page-2661-0) on page 2650.

# <span id="page-125-0"></span>**Creating an integration node**

You can create integration nodes on every software platform that is supported by IBM App Connect Enterprise.

# **Before you begin**

Complete the following tasks:

- Ensure that your user ID has the correct authorizations to perform the task. Refer to Security requirements for administrative tasks.
- On distributed systems, you must set up your command line environment before you create an integration node by running the product profile or console; refer to "Setting up a [command](#page-75-1) [environment"](#page-75-1) on page 64.

# **About this task**

Create an integration node by using the command line on the computer on which you installed IBM App Connect Enterprise.

You must give the integration node a name that is unique on the local computer. Integration node names are case-sensitive on all supported platforms except Windows.

Optionally, on all distributed systems you can specify a queue manager to be associated with the integration node. This queue manager is used by default for IBM MQ processing in the message flow if no queue manager has been specified explicitly on the MQ node. Some message flow nodes such as CD and FTE nodes, and event-driven processing nodes used for aggregation, timeout, message collections, and message sequences, require a queue manager to be specified for the integration node. These nodes use system queues, which are owned by the queue manager, to store information about in-flight messages.

For information about creating the system queues, see ["Creating](#page-110-0) the default system queues on an IBM MQ queue [manager"](#page-110-0) on page 99.

Queues that are specified on event-driven processing nodes are created automatically when the flow is deployed, provided that the integration node has the required permissions to create the queues. If the queues are not created automatically, you can create them manually; see ["Creating](#page-110-0) the default system queues on an IBM MQ queue [manager"](#page-110-0) on page 99. For more information about using IBM MQ with IBM App Connect Enterprise, see ["Installing](#page-107-1) IBM MQ" on page 96 and "Enhanced flexibility in [interactions](#page-37-1) with IBM MQ " on [page](#page-37-1) 26.

Multiple integration nodes can specify the same queue manager. You can also specify a queue manager to be used by an existing integration node, by modifying the node.conf.yaml configuration file for the integration node. You must then restart the integration node for the changes to take effect.

The mode in which IBM App Connect Enterprise is running can affect the number of integration servers and message flows that you can deploy. For more information, see ["Restrictions](#page-16-0) that apply in each [operation](#page-16-0) mode" on page 5.

To create an integration node, complete the steps in "Creating an [integration](#page-126-0) node by using the command line" on [page](#page-126-0) 115.

If you want to configure the integration node as an IBM MQ trusted application, see ["Using IBM MQ](#page-128-0) trusted [applications"](#page-128-0) on page 117.

# <span id="page-126-0"></span>**Creating an integration node by using the command line**

On Linux, UNIX and Windows, you can create integration nodes on the command line.

# **Before you begin**

- If you want to configure the integration node as an IBM MQ trusted application, see ["Using IBM MQ](#page-128-0) trusted [applications"](#page-128-0) on page 117.
- Read ["Controlling](#page-2644-1) access to IBM App Connect Enterprise" on page 2633.
- Check which operation mode you are licensed to use. If you do not set a mode, the automatic default is advanced mode; see ["Operation](#page-14-0) modes" on page 3.

# **About this task**

When you create an integration node, you can optionally specify a queue manager for the integration node. If you do not specify a queue manager, features that require access to IBM MQ will be unavailable. For more information about using IBM MQ with IBM App Connect Enterprise, see ["Enhanced](#page-37-1) flexibility in [interactions](#page-37-1) with IBM MQ " on page 26 and ["Installing](#page-107-1) IBM MQ" on page 96.

When you create an integration node, a subdirectory is created to store files for the integration node (and its integration servers and the resources deployed to those servers). These files include the integration node's configuration file, node.conf.yaml. By default, the node's subdirectory is created under the IBM App Connect Enterprise working directory, which was set when the product was installed. On the **mqsicreatebroker** command you can optionally use the **-w** *workPath* parameter to specify your own choice of working directory.

For example, for the integration node *node\_name*, the default working directory on Windows is C: \ProgramData\IBM\MQSI\components\*node\_name*, which has the following structure:

C:\ProgramData\IBM\MQSI\components\*node\_name*

C:\ProgramData\IBM\MQSI\components\*node\_name*\node.conf.yaml ...

C:\ProgramData\IBM\MQSI\components\*node\_name*\servers

The *node\_name*\servers directory is created when you later create an integration server for the integration node, and a subdirectory is created under *node\_name*\servers to store files for each integration server. These files include the server's configuration file, server.conf.yaml. For example, two integration servers created under the integration node NODEIPL102:

C:\ProgramData\IBM\MQSI\components\NODEIPL102\servers\N101ISAA

C:\ProgramData\IBM\MQSI\components\NODEIPL102\servers\N102ISAB

When you create an integration node by running the **mqsicreatebroker** command, an overrides subdirectory is also created under the working directory for the integration node. This overrides directory contains an additional node.conf.yaml configuration file, which contains property values that are set by IBM App Connect Enterprise commands, including the **mqsicreatebroker** command. These values override any values that are set for the same properties in the integration node's base node.conf.yaml file.

When you have created the integration node, you can configure it by modifying properties in its node.conf.yaml configuration file (for example, C:\ProgramData\IBM\MQSI\components \*acev11node*\node.conf.yaml). If any commands are run subsequently, which modify settings for the integration node, those modified settings are saved in a node.conf.yaml file in the overrides directory (for example, C:\ProgramData\IBM\MQSI\components\*acev11node*\overrides \node.conf.yaml).

If a property has been set in the integration node's base node.conf.yaml file, and also in the overrides directory (\overrides\node.conf.yaml), the property value that has been set in the overrides directory is used. Therefore, if an integration node does not appear to be using the settings that you would expect, check the node.conf.yaml file in the overrides directory to see if your expected property value has been overridden by a command. If you want to manually override the settings that have resulted from a command, you can either edit the property in the node.conf.yaml file in the overrides directory, or you can remove the entry from the overrides directory and modify the base node.conf.yaml file instead.

To create an integration node by using the command line, complete the following steps:

# **Procedure**

- 1. Ensure that you have the authority to create an integration node by following the steps for your operating system:
	- On Linux and UNIX, ensure that you are logged in using <sup>a</sup> user ID that has authority to run the **mqsicreatebroker** command.

Run the **mqsiprofile** script to set up the command environment for the integration node:

*install\_dir*/server/bin/mqsiprofile

You must run this script before you can run the IBM App Connect Enterprise commands.

For more information, see "Setting up a command [environment"](#page-75-1) on page 64.

• On Windows, open an IBM App Connect Enterprise command prompt for the runtime installation in which you want to create the integration node. For more information about initializing the runtime environment, see "Setting up a command [environment"](#page-75-1) on page 64.

On Windows systems, you must open a command console with elevated privileges. To open a command console with elevated privileges, use the **mqsicommandconsole** command. For more information, see command.

2. Use the **mqsicreatebroker** command to create the integration node.

For example, if you want to create an integration node that is called INODE with a queue manager that is called ACEQMGR, enter the following command:

**mqsicreatebroker** INODE -i wbrkuid -a wbrkpw -q ACEQMGR

Where wbrkuid and wbrkpw are the user name and password under which the integration node runs.

**Note:** You can specify a queue manager name that does not exist, but the specified queue manager must be running before you start your integration node.

When you create your first integration node, the web user interface uses the default port 4414, and for each integration node created after the port number increments automatically by one. You can

change the port number to be used by editing the integration node's node.conf.yaml file. You can also change the port number or disable the web user interface by using the **mqsichangeproperties** command. If administration security is not enabled, web users can access the web user interface as a default user with unrestricted access to data and integration node resources.

For more information about the command parameters, see command.

### **Results**

You have created an integration node.

# **What to do next**

(Optional) If you want to configure properties of the integration node, edit its node.conf.yaml file. For example, you can set a REST administration port and an HTTPS port, you can enable administration security, and you can configure the trace level, activity logging, JVM, and the reporting of statistics and accounting data. For more information, see ["Configuring](#page-129-0) an integration node by modifying the [node.conf.yaml](#page-129-0) file" on page 118.

Start the integration node by using the **mqsistart** *node\_name* command. See ["Starting](#page-258-1) and stopping an [integration](#page-258-1) node on Windows, Linux, and UNIX systems" on page 247.

- 1. If you want to work with the integration node in the IBM App Connect Enterprise Toolkit (or a custom integration application), connect the toolkit to the integration node. For example, connect to the integration node before you can use the Enterprise Toolkit to start the node's web user interface or create integration servers associated with the integration node. See ["Connecting](#page-256-0) to an integration node by using the [Toolkit"](#page-256-0) on page 245.
- 2. If you want to use the web user interface to manage the integration node's integration servers and their resources, start the web user interface using the administration URI (hostname and port) configured for the integration node. The hostname and port are reported by the **mqsilist** command; for example:

#### **mqsilist**

```
...
BIP1325I: Integration node 'NODEIPL101' with administration URI 'http://<host>:4417' is
 running.
```
For more information about using the web user interface to manage integration servers and their resources, see "Managing [integration](#page-260-1) servers" on page 249 and "Managing deployed [resources"](#page-327-0) on [page](#page-327-0) 316.

3. Create integration servers under the integration node; for example, by using the Enterprise Toolkit or the web user interface. For more information, see "Creating an [integration](#page-179-0) server" on page 168.

When you have completed these tasks, you can create the resources that you want to associate with the integration node; for example message flows. You can create and work with resources by using either the IBM App Connect Enterprise Toolkit or the IBM Integration API.

# <span id="page-128-0"></span>**Using IBM MQ trusted applications**

Configure an integration node to run as an IBM MQ trusted application.

# **Before you begin**

You must complete the following tasks:

- Ensure that your user ID is a member of the mqm group. On UNIX and Linux, specify the user ID mqm as the service user ID when you create the integration node. On Windows, use any service user ID that is a member of mqm. Refer to Security requirements for administrative tasks.
- Review the restrictions that IBM MQ places on trusted applications that apply to your environment. See [Connecting](http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_7.5.0/com.ibm.mq.dev.doc/q025920_.htm) to a queue manager using the MQCONNX call in the IBM MQ product [documentation](https://www.ibm.com/support/knowledgecenter/SSFKSJ/com.ibm.mq.helphome.doc/product_welcome_wmq.htm) online.

You can configure an integration node to run as a trusted (fastpath) application on all supported platforms . If the integration node is configured as a trusted application, it runs in the same process as the IBM MQ queue manager agent, and all integration node processes benefit from an improvement in the overall system performance.

An integration node does not run as a trusted application by default; therefore, you must create a trusted application by using the command.

Configuring an integration node as a trusted application does not affect the operation of IBM MQ channel agents or listeners. For more information about running these as trusted applications, see [Running](http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_7.5.0/com.ibm.mq.con.doc/q015780_.htm%23q015780___q015780_1) channels and listeners as trusted [applications](http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_7.5.0/com.ibm.mq.con.doc/q015780_.htm%23q015780___q015780_1) in theIBM MQ product [documentation](https://www.ibm.com/support/knowledgecenter/SSFKSJ/com.ibm.mq.helphome.doc/product_welcome_wmq.htm) online.

Take care when deploying user-defined message flow nodes or parsers. Because a trusted application (the integration node) runs in the same operating system process as the queue manager, a user-defined message flow node or parser might compromise the integrity of the queue manager. Consider fully the restrictions that apply to your environment and test user-defined nodes and parsers in a non-trusted environment before deploying them in a trusted integration node.

You can configure an integration node to run as a trusted application when you create it.

# **Procedure**

• To create an integration node on a command line, run the **mqsicreatebroker** command with the -t flag, which specifies that the integration node is created as a trusted application.

For example, enter the following command to create an integration node called INODE as a trusted application:

**mqsicreatebroker** INODE -q ACEQMGR -i mqm -t

See "Creating an [integration](#page-125-0) node" on page 114 for more detailed information about how to create an integration node for your platform.

# <span id="page-129-0"></span>**Configuring an integration node by modifying the node.conf.yaml file**

You can configure an integration node by setting properties in the node.conf.yaml configuration file for the integration node.

# **Before you begin**

You must have completed the following tasks:

- Ensure that your user ID has the correct authorizations to perform the task; see Security requirements for administrative tasks.
- Create an [integration](#page-125-0) node.

# **About this task**

When you create an integration node, a default node.conf.yaml configuration file is created automatically for the integration node and stored in the working directory for the integration node; for example: C:\ProgramData\IBM\MQSI\components\*acev11node*\node.conf.yaml. You can then configure the operation of the integration node and associated resources, by modifying properties in the node.conf.yaml file. For example, you can set a REST administration port and an HTTPS port, you can enable administration security, and you can configure the trace level, activity logging, JVM, and the reporting of statistics and accounting data.

When you create an integration node, an overrides subdirectory is also created under the integration node's working directory. This overrides directory contains an additional node.conf.yaml configuration file, which contains property values that are set by IBM App Connect Enterprise commands, including the **mqsicreatebroker** command. These values override any values that are set for the same properties in the integration node's base node.conf.yaml file.

When commands are run that modify settings for the integration node, those modified settings are saved in a node.conf.yaml file in the overrides directory (for example, C:\ProgramData\IBM\MQSI \components\*acev11node*\overrides\node.conf.yaml).

If a property has been set in the integration node's base node.conf.yaml file, and also in the overrides directory (\overrides\node.conf.yaml), the property value that has been set in the overrides directory is used. Therefore, if an integration node does not appear to be using the settings that you would expect, check the node.conf.yaml file in the overrides directory to see if your expected property value has been overridden by a command. If you want to manually override the settings that have resulted from a command, you can either edit the property in the node.conf.yaml file in the overrides directory, or you can remove the entry from the overrides directory and modify the base node.conf.yaml file instead.

When you create integration servers that are owned by the integration node, a default server.conf.yaml configuration file is created for each of the integration servers, and they are stored in the file system in subdirectories below the integration node directory. Any properties that you set for the integration node, in the node.conf.yaml file, are inherited by the integration servers that it owns. However, you can change any of the integration server properties by modifying them in the appropriate server.conf.yaml file. For more information about configuring integration servers that are managed by an integration node, see "Configuring an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page [172](#page-183-0).

# **Procedure**

Change the properties of an integration node, by following these steps:

1. Use a YAML editor to open the node.conf.yaml file for the integration node that you want to modify.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor; however, you must ensure that you do not include any tab characters, which are not accepted in YAML and will cause your integration node configuration to fail. If you choose to use a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

For more information about working with YAML, see [http://www.yaml.org/start.html.](http://www.yaml.org/start.html)

- 2. Modify the properties that you want to change:
	- a) Set the administration REST API port for the App Connect Enterprise web user interface and the App Connect Enterprise Toolkit, by setting a value for the **port** property. You can leave this property set to the default value of 4414.
	- b) Specify a value for the **host** property.
	- c) Enable authentication for the integration node, by setting the **basicAuth** property to true:

basicAuth: true

d) Enable administration security and specify an authorization mode, by setting the **authorizationEnabled** and **authorizationMode** properties. For example:

```
authorizationEnabled: true 
authorizationMode: 'file'
```
- e) You can also modify properties to enable the integration node listener, to configure the MQTT server, and to specify a default queue manager.
- 3. Specify the security credentials to be used by the integration node when connecting to a secured resource (such as a database) by using the **mqsisetdbparms** command. When you run this command, the user ID and password are stored securely in the IBM App Connect Enterprise credentials store. For more information about using this command, see command.

4. Restart the integration node.

The properties that you set in the node.conf.yaml file take effect when the integration node is started. If you modify these properties again, you must start the integration node again for the latest changes to take effect. For more information, see "Starting and stopping an [integration](#page-258-0) node" on page [247](#page-258-0).

# <span id="page-131-0"></span>**Verifying an integration node**

Use the **mqsilist** command to display the status of integration nodes.

# **About this task**

If you run the **mqsilist** command with no parameters, that command displays a one line summary for every integration node in the current version of IBM App Connect Enterprise. For example:

#### **mqsilist**

```
...
BIP1325I: Integration node 'ACE01NODE' with administration URI 'http://localhost:4414' is
 running. 
BIP1326I: Integration node 'ACE02NODE' is stopped.
BIP8071I: Successful command completion.
```
You can request further details about all resources by specifying the parameter **-d 2** on the command. You can also specify the **-r** parameter so that the command recursively returns information about integration servers, and the message flows and files that you have deployed to those integration servers.

You can also use this command to display a list of integration nodes that you have created for all concurrent installations on this computer. For example, you might have installed both Version 10.0 and Version 12.0 for assessment and migration. For example:

```
mqsilist -a
...
BIP1325I: Integration node 'ACE01NODE' with administration URI 'http://localhost:4414' is
 running. 
BIP1326I: Integration node 'ACE02NODE' is stopped.
BIP8221I: Broker: IB01NODE (Version 10.0) -
BIP8071I: Successful command completion.
```
# <span id="page-131-1"></span>**Configuring integration nodes for high availability**

If you want to operate your IBM App Connect Enterprise instances in a highly available configuration, you can set up your integration nodes to work with IBM MQ multi-instance queue managers, a replicated data queue manager (RDQM), the HTTP proxy servlet, an existing Windows Cluster (Windows Server), or a high availability manager such as HACMP, HA/XD, or Veritas Cluster Server (VCS).

# **About this task**

The following topics describe how to configure your integration node for high availability:

- "Configuring [multi-instance](#page-132-0) integration nodes" on page 121
- ["Configuring](#page-160-0) the HTTP proxy servlet" on page 149
- "Using an integration node with an RDQM [configuration"](#page-150-0) on page 139
- "Using an [integration](#page-141-0) node with an existing high availability manager" on page 130
- "Using an [integration](#page-149-0) node with an existing Windows Cluster (Windows Server)" on page 138

# **High availability overview**

An overview of the high availability configuration and topology options available in IBM App Connect Enterprise.

In IBM App Connect Enterprise, you can create a high availability solution by using any of the following methods:

#### **Multi-instance integration nodes with IBM MQ**

Use a multi-instance integration node so that the integration node is available in the same location as the IBM MQ multi-instance queue manager in a high availability IBM MQ configuration. The multiinstance integration node can either dynamically start in all locations where the multi-instance queue manager runs, or can be set as an MQ Service dependency.

For more information, see "Configuring [multi-instance](#page-132-0) integration nodes" on page 121.

#### **An existing high availability manager**

Use an external high availability manager by mounting the external resources to the shared file system. Script files are provided for the common tasks that are required to create a multi-instance integration node.

For more information, see "Using an [integration](#page-141-0) node with an existing high availability manager" on [page](#page-141-0) 130.

#### **An RDQM configuration**

Configure an integration node to work with an IBM MQ replicated data queue manager (RDQM).

For more information, see "Using an integration node with an RDQM [configuration"](#page-150-0) on page 139.

#### **An existing Windows Cluster**

Add an integration node to the nodes in a Windows Cluster.

For more information, see "Using an [integration](#page-149-0) node with an existing Windows Cluster (Windows [Server\)"](#page-149-0) on page 138.

#### **The HTTP proxy servlet**

Use the HTTP proxy servlet in a servlet container so that you can support high availability, load distribution, access to the integration node from multiple IP addresses and ports, and a larger number of concurrent HTTP sessions.

For more information, see HTTP proxy servlet [overview.](#page-152-0)

# <span id="page-132-0"></span>**Configuring multi-instance integration nodes**

Use IBM MQ to configure an integration node to run in multi-instance mode for high availability.

# **Before you begin**

• Review the topic [Multi-instance](http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_9.1.0/com.ibm.mq.con.doc/q018140_.htm) queue managers in the IBM MQ product documentation to understand the use of multi-instance queue managers.

# **About this task**

The set of tasks that describe how to configure a multi-instance integration node assumes the following criteria:

- A file server is configured to host both the shared work path directory for the multi-instance integration node and the shared directories for the multi-instance queue manager.
- The file server is shared between two computers, each of which has a licensed copy of the IBM App Connect Enterprise and IBM MQ products installed.

The steps apply to all operating systems that are supported by IBM App Connect Enterprise and IBM MQ.

To configure an integration node to run in multi-instance mode, complete the following steps.

# **Procedure**

1. Create a shared path directory on an NFS or NAS server.

On Windows, you can use a shared UNC path. Follow the steps as described in the IBM MQ product documentation; see [Creating](https://www.ibm.com/support/knowledgecenter/prodconn_1.0.0/com.ibm.scenarios.wmqwasha.doc/topics/ha_mq_sharedmsgstore.htm?cp=SSFKSJ_9.1.0) a shared file system.

- 2. Create or configure the multi-instance queue manager. Follow the appropriate steps for your operating system as described in the IBM MQ product documentation; see Create a [multi-instance](http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_9.1.0/com.ibm.mq.con.doc/q018150_.htm) queue [manager.](http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_9.1.0/com.ibm.mq.con.doc/q018150_.htm)
- 3. Follow the steps to create the multi-instance integration node as described in ["Creating](#page-133-0) a multiinstance [integration](#page-133-0) node" on page 122.

# **What to do next**

After you have created a multi-instance integration node, you can also optionally complete the following actions.

- Use the **mqsilist** command to view integration nodes, and which integration nodes are multi-instance.
- Delete a multi-instance integration node, as described in "Deleting a [multi-instance](#page-136-0) integration node" on [page](#page-136-0) 125.
- Delete a multi-instance queue manager, as described in the IBM MQ product documentation, [Deleting a](http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_9.1.0/com.ibm.mq.con.doc/q018320_.htm) [multi-instance](http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_9.1.0/com.ibm.mq.con.doc/q018320_.htm) queue manager.
- Verify shared file system locks, as described in the IBM MQ product documentation, [Verifying](http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_9.1.0/com.ibm.mq.pla.doc/q005820_.htm) shared file system [behavior.](http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_9.1.0/com.ibm.mq.pla.doc/q005820_.htm)
- Back up, and later restore a multi-instance integration node, as described in "Backing up and [restoring](#page-139-0) a [multi-instance](#page-139-0) integration node" on page 128
- Learn how to fail over multi-instance integration nodes, as described in "Failing over a [multi-instance](#page-140-0) [integration](#page-140-0) node and queue manager" on page 129.

# <span id="page-133-0"></span>*Creating a multi-instance integration node*

If you specify a multi-instance queue manager for an integration node, you must configure that integration node as multi-instance.

# **Before you begin**

- Create the shared directories that you require for the multi-instance integration node, as described in the topic Create a [multi-instance](http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_9.1.0/com.ibm.mq.con.doc/q018150_.htm) queue manager in the IBM MQ product documentation. The examples shown in this topic assume that you have created a shared directory called MQHA.
- Create the IBM MQ multi-instance queue manager. On Windows, the queue manager must be created with the "-a" or "-ar" flag on **crtmqm**, specifying a domain group that IBM MQ can use for securing shared files. If you have the choice, use the "-ar" flag. For more information, see [Create](http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_9.1.0/com.ibm.mq.con.doc/q018150_.htm) a multiinstance queue [manager](http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_9.1.0/com.ibm.mq.con.doc/q018150_.htm) in the IBM MQ product documentation.

# **About this task**

You can use two configurations for a multi-instance integration node:

- Configure the multi-instance integration node with explicit instances where the queue manager can run. The multi-instance integration node runs in all the defined locations where the multi-instance queue manager is available, and is inactive in locations where the queue manager is not running.
- Configure the multi-instance integration node as an MQ Service dependency. When a multi-instance integration node depends on an MQ Service, whenever the multi-instance queue manager becomes unavailable, the integration node stops. When the queue manager starts, the integration node is also started on the same computer that the queue manager is running on.

To create a multi-instance integration node of either configuration, complete the following steps:

- 1. On the computers that will run the instances of the integration node, configure the required users and groups so that they will have access to the directory for the shared file system:
	- On Linux and UNIX, the uid and gid for the mqbrkrs group in /etc/password must be the same on each server. For more information, see Create a [multi-instance](http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_9.1.0/com.ibm.mq.con.doc/q018150_.htm) queue [manager](http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_9.1.0/com.ibm.mq.con.doc/q018150_.htm) in the IBM MQ product documentation.
	- On Windows, create the following users and groups:
		- a. A domain group that is a member of the local mqbrkrs group on both systems. For example, ACE\Domain mqbrkrs.
		- b. A domain user that is a member of the Domain mqbrkrs and mqm groups. This ID is used for running the integration node.
		- c. A domain user that is a member of the Domain mqbrkrs group and a member of the local Administrators group on both machines. This ID is used for creating the integration node. You can use the same ID for both creating and running the integration node, but you do not have to be an Administrator to run the integration node. For example, WMB\mqsiuser-admin. The listed user and groups are using the example domain name ACE.
- 2. Create a directory for the integration node shared files on the file server:
	- On Linux and UNIX systems, create <sup>a</sup> subdirectory (such as mqsi) on the shared drive (MQHA); for example: /MQHA/mqsi. Ensure that this directory is owned by the mqbrkrs user and group, and has the access permissions rwx. The UID of the integration node user ID in /etc/ passwd and the GID for mqbrkrs in /etc/group must be the same on each server.
	- On Windows, update the security permissions of the folder:
		- a. In Windows Explorer, right-click the shared directory that you created, and select **Properties.**
		- b. Click the **Security** tab, then click **Advanced** > **Change Permissions...**
		- c. Clear **include inheritable permissions from this objects parent**.
		- d. In the **Permission entries** window, select the entries for individual users and then click **Remove**. Leave the entries for SYSTEM, Administrators, and CREATOR OWNER.
		- e. Add mqbrkrs with **Full Control**. If this folder is also being used for multi-instance queue manager, then the domain group that is used to secure the queue manager must also be added with **Full Control** set.
		- f. Add the global group domain mqm. Click **Check Names**, and then click **OK**. If this folder is also being used for multi-instance queue manager, then the domain group that is used to secure the queue manager must also be added with **Full Control** set.
		- g. Remove the default **Everyone** user from the list.
- 3. Open the command console or command prompt by running one of the following commands:
	- On Linux and UNIX systems, as <sup>a</sup> non-root user that is in the mqm and mqbrkrs groups, open a command prompt, navigate to the bin directory of the installation, and run the **mqsiprofile** command. For example:

. /opt/ibm/ace-11.0.0.*n*/server/bin/mqsiprofile

• On Windows, as the user mqsiuser-admin, open <sup>a</sup> command prompt with elevated privileges by using the **mqsicommandconsole** command; see command

4. Create a multi-instance integration node on computer A, by running one of the following commands:

• On Linux and UNIX systems:

**mqsicreatebroker** INODE -q QM1 -e /MQHA/mqsi

where INODE is the name of the integration node and the **-e** parameter specifies the name of the shared directory created in step 2.

• On Windows:

**mqsicreatebroker** INODE -i "WMB\mqsiuser" -a *password* -q QM1 -e \\MQHA\\mqsi -B "WMB\Domain mqbrkrs"

where INODE is the name of the integration node, and *password* is the mqsiuser-admin password. The **-e** parameter specifies the name of the shared directory that was created in step 2, and QM1 is the name of the multi-instance queue manager that was created previously.

If you want to start the multi-instance integration node as an MQ Service dependency, specify **-d** as defined on the **mqsicreatebroker** command. For more information, see command.

**Note:** You must be a member of the mqm group to run the **mqsicreatebroker** command with the  **d** parameter.

You must ensure that the shared location exists, and that your user ID has access to the shared location before you run this command.

- 5. Add the details of integration node INODE onto computer B as an instance of that integration node. Use the **mqsiaddbrokerinstance** command, in the appropriate format for your operating system.
	- On Linux and UNIX:

**mqsiaddbrokerinstance** INODE -e /MQHA/mqsi

where the **-e** parameter specifies the name of the shared directory created in step 2.

• On Windows:

**mqsiaddbrokerinstance** INODE -i "WMB\mqsiuser" -a *password* -e \\MQHA\\mqsi

where the **-e** parameter specifies the name of the shared directory created in step 2.

For more information, see command.

Repeat this step for every computer that the multi-instance queue manager runs on.

- 6. Start queue manager QM1 so that it is active on computer A. See Starting and stopping a [multi-instance](http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_9.1.0/com.ibm.mq.con.doc/q018330_.htm) queue manager in the IBM MQ product documentation.
- 7. Start integration node INODE on computer A.

Use the **mqsistart** command:

**mqsistart** INODE

8. Start integration node INODE on computer B.

You can observe that integration node INODE is running in standby mode against the standby queue manager QM1 by running the command **mqsilist**.

- 9. Optional: Optional: test that the integration node works as follows:
	- a) Stop integration node INODE and queue manager QM1 on computer A.
		- Observe on computer B that integration node INODE and queue manager QM1 change from standby to active mode.
	- b) Restart queue manager QM1 and integration node INODE on computer A.
	- Observe on computer A that queue manager QM1 and integration node INODE are in standby mode and, on computer B, queue manager QM1 and integration node INODE remain in active mode.

#### **Results**

You have configured a multi-instance integration node, and created an instance of that integration node. When integration node INODE and queue manager QM1 stop on computer A, the same integration node and queue manager on computer B become active, and return to standby when computer A becomes active again.

If you chose to define the multi-instance integration node as an MQ Service dependency, then the integration node stops whenever the multi-instance queue manager becomes unavailable. The integration node is started again when the queue manager starts.

# <span id="page-136-0"></span>*Deleting a multi-instance integration node*

Delete a multi-instance integration node without affecting the shared multi-instance configuration.

# **About this task**

**Important:** The order of deletion of a multi-instance integration node and its associated instances affects the shared configuration. Take care to use the correct command for each step in the process.

You must remove the integration node instances by using the **mqsiremovebrokerinstance** command before you attempt to remove the integration node itself. This command removes all local references to the integration node instance, but does not affect the shared configuration for the multi-instance integration node on the shared work path. The **mqsiremovebrokerinstance** command cannot be run against the standby integration node instance when it is running; stop the integration node instance before you run this command.

If you unintentionally remove an integration node instance, it can be re-created by using the **mqsiaddbrokerinstance** command, providing that the **mqsideletebroker** command was not already used to delete the integration node.

If the multi-instance integration node was removed by using the **mqsideletebroker** command before the associated integration node instances were removed, it will not be possible to start the integration node instances. To recover from this situation, re-create the multi-instance integration node by using the **mqsicreatebroker** command with the **-e** parameter, specifying the original shared work path location.

The following procedure gives an overview of how to delete a multi-instance integration node:

#### **Procedure**

- 1. Stop the multi-instance integration node on computer A.
- 2. Stop the integration node instance on computer B.
- 3. Remove the integration node instance on computer B.

Use the following command, where INODE represents the name of the integration node:

#### **mqsiremovebrokerinstance** INODE

For more information, see command.

Repeat this step for all integration node instances.

4. Remove the multi-instance integration node on computer A.

Use the following command:

#### **mqsideletebroker** INODE

This process removes all references to the integration node on both the local and shared work paths. For more information, see command.

### **Results**

You have deleted the multi-instance integration node, and removed all of its instances.

# *Migrating an integration node to a multi-instance integration node*

Migrate an integration node to a multi-instance integration node by moving the queue manager data to a shared directory, and reconfiguring the integration node on two other servers.

# **Before you begin**

Multi-instance integration nodes require a multi-instance queue manager. You must first check the prerequisites for running a multi-instance queue manager, and migrate your queue manager if it is singleinstance. For more information, see Migrating from a single instance to a [multi-instance](http://www.ibm.com/support/knowledgecenter/SSFKSJ_9.1.0/com.ibm.mq.mig.doc/q007620_.htm) queue manager in the IBM MQ product documentation.

For the latest information about tested environments, see Testing statement for IBM MQ [multi-instance](http://www-01.ibm.com/support/docview.wss?uid=swg21433474) queue [manager](http://www-01.ibm.com/support/docview.wss?uid=swg21433474) file systems. This support statement contains detailed version and prerequisite information for each environment. A test tool is provided with IBM MQ to assist you in testing unsupported environments.

You must provide three servers to run a multi-instance integration node, which provide the following functions:

- A shared file system to store the integration node data and logs.
- Active instances of the integration node.
- Standby instances of the integration node

For more information, see Create a [multi-instance](http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_9.1.0/com.ibm.mq.con.doc/q018150_.htm) queue manager in the IBM MQ product documentation.

# **Procedure**

On the servers that will run the active and standby instances of the integration node, configure the required users and groups so that they have access to a shared directory on the network file system.

- 1. On Windows, create the following users and groups:
	- a) A domain group that is a member of the local mqbrkrs group on both servers. For example, WMB \Domain mqbrkrs
	- b) A domain group that is a member of the local mqm group on both servers. For example, WMB \Domain mqm
	- c) A domain user that is a member of the domain mqbrkrs and mqm groups. This ID is used for running the integration node. For example, WMB\mqsiuser
	- d) A domain user that is a member of the domain mqbrkrs group and a member of the local administrators group on both machines. For example, WMB\mqsiuser-admin. This ID is used for creating the integration node. It can be the same as the previous ID, but you do not have to run the integration node as an administrator.
- 2. On UNIX and Linux, the uid and gid for mqbrkrs in /etc/password must be the same on each server. For more information, see [Creating](https://www.ibm.com/support/knowledgecenter/prodconn_1.0.0/com.ibm.scenarios.wmqwasha.doc/topics/ha_mq_sharedmsgstore.htm?cp=SSFKSJ_9.1.0) a shared file system in the IBM MQ product documentation.

Create a shared directory on the network file system with the correct access permissions. A typical configuration consists of a single shared directory that contains all data for all integration nodes that use the shared file system. Each integration node creates its own data directories under the shared directory.

- 3. On Windows, create a directory on the file server for the files shared by the integration node, for example, C:\mqsishare. Update the security permissions of the directory by completing the following steps:
	- a) In Windows Explorer, right-click the shared directory that you have just created and select **Properties.**
	- b) Click the **Security** tab, then click **Advanced** > **Change Permissions...**
	- c) Clear the "Include inheritable permissions from this object's parent" checkbox.
	- d) In the Permission entries window, select the entries for individual users and click **Remove**. Leave the entries for SYSTEM, Administrators, and CREATOR OWNER.
	- e) Click **Add...**, and then enter the name of the global group domain mqm. Click **Check Names** and click **OK**.
	- f) In the **Permission Entry** window, select the **Allow** checkbox for the **Full Control** entry.
	- g) Repeat the previous two steps for the global group domain mqbrkrs.
	- h) In the **Properties** window, click the **Sharing** tab and then click **Advanced Sharing**. Select the **Share this folder** checkbox, and leave the share name as mqsishare. Click **Permissions.**
	- i) Click **Add**, and enter the name of the global group domain mqbrkrs. Click **Check Names**.
	- j) In the **Group or user names** panel, select the domain mqbrkrs. Select the **Allow** checkbox for the **Full Control** entry, and then click **Apply**.
	- k) Repeat the previous two steps for the global group Administrators.
	- l) In the **Group or user names** panel, remove the group Everyone.
- 4. On Linux and UNIX, complete the following steps:
	- a) Create /HA/mqsi on the shared drive.

Ensure that /HA/mqsi is owned by the user and group mqbrkrs, and has the access permissions rwx.

b) If you are using an NFS v4 file server, add the following line to the /etc/exports file:

/IBHA \* rw,sync,no\_wdelay,fsid=0)

Start the NFS daemon by using the following command:

/etc/init.d/nfs start

Copying the integration node data to the share is a manual procedure. Before you continue, ensure that you have backed up your integration node. For more information, see "Backing up the [integration](#page-488-1) node" on [page](#page-488-1) 477.

5. Stop the integration node.

Move the IBM App Connect Enterprise configuration directories.

6. On Windows, run the following commands:

a) **mkdir** \\*<server\_name>*\mqsishare\mqsi\

where *<server\_name>* is the name of your server.

- b) **xcopy** /e /i /q /z C:\ProgramData\IBM\MQSI\components\*<int\_node\_name>* \ \*<server\_name>*\mqsishare\mqsi\components\*<int\_node\_name>* where *<int\_node\_name>* is the name of your integration node.
- c) **xcopy** /e /i /q /z C:\ProgramData\IBM\MQSI\registry\*<int\_node\_name>* \ \*<server\_name>*\mqsishare\mqsi\registry\*<int\_node\_name>*
- d) **rmdir** C:\ProgramData\IBM\MQSI\components\*<int\_node\_name>* /q /s
- e) **rmdir** C:\ProgramData\IBM\MQSI\registry\*<int\_node\_name>* /q /s
- 7. On Linux and UNIX, run the following commands:
	- a) **mkdir** -p /HA/mqsi/components/
	- b) **mkdir** -p /HA/mqsi/registry/
	- c) **mv** /var/mqsi/components/*<int\_node\_name>*\ /HA/mqsi/components/
	- d) **mv** /var/mqsi/registry/*<int\_node\_name>*\ /HA/mqsi/registry/

Create a file called HASharedWorkPath that contains the location of the new shared directory and place it with the integration nodes registry directory. The file must not contain any newline characters.

8. On Windows, run the following commands:

- a) **mkdir** C:\ProgramData\IBM\MQSI\registry\*<int\_node\_name>*
- b) <nul set /p =\\*<server\_name>*\mqsishare\mqsi> C:\ProgramData\IBM\MQSI \registry\*<int\_node\_name>*\HASharedWorkPath.dat

9. On Linux and UNIX, run the following commands:

- a) **mkdir** /var/mqsi/registry/*<int\_node\_name>*
- b) **chmod** 770 /var/mqsi/registry/*<int\_node\_name>*

```
c) echo –n /HA/mqsi> /var/mqsi/registry/<int_node_name>/HASharedWorkPath
```
On the standby server, add the standby instance using **mqsiaddbrokerinstance**. For more information, see command.

- 10. Configure the standby integration node:
	- a) On Windows, run the following command: **mqsiaddbrokerinstance** *<int\_node\_name>* -i *<user\_name>* -a *<password>* -e \\*<server\_name>*\mqsishare
	- b) On Linux and UNIX, run the following command: **mqsiaddbrokerinstance** *<int\_node\_name>* -e /HA/
- 11. On the active server, run the following command: **mqsistart** *<int\_node\_name>*
- 12. On the standby server, run the following command: **mqsistart** *<int\_node\_name>*

# **Results**

Your single-instance integration node has been converted to a multi-instance integration node. You can verify this by using the **mqsilist** command. See command.

### <span id="page-139-0"></span>*Backing up and restoring a multi-instance integration node*

Back up the registry and configuration of the multi-instance integration node and its associated resources, and re-create that integration node from the backup.

# **Before you begin**

To ensure that the backup is complete and correct, back up the integration node when the integration node is stopped, or when it is not processing a configuration change (such as a deployment or property change).

# **About this task**

When you back up a multi-instance integration node, you back up the registry and configuration from the shared work path of the integration node and its associated instances. Therefore, the backup procedure that is described in this topic applies to the multi-instance integration node only. No additional steps exist for backing up the associated instances of the integration node.

When you restore a multi-instance integration node, you re-create associated instances by using the **mqsiaddbrokerinstance** command.

1. Back up a multi-instance integration node by using the **mqsibackupbroker** command. For example:

```
mqsibackupbroker INODE -d /BackupDirectory/ACE
```
where:

- INODE is the name of the integration node.
- /BackupDirectory/ACE is the directory in which the backup file is created.

The command detects a multi-instance integration node and backs up the registry and configuration from the shared work path of the integration node.

2. Restore a multi-instance integration node by using the **mqsirestorebroker** command.

```
mqsirestorebroker INODE -d /BackupDirectory/ACE -a 20091009.zip
```
where:

- INODE is the name of the integration node.
- /BackupDirectory/ACE is the directory in which the backup file is stored.
- 20091009.zip is the name of the backup (archive) file.

The command detects a multi-instance integration node and restores the registry and configuration to the shared work path of the integration node.

3. Re-create associated instances of the multi-instance integration node by using the **mqsiaddbrokerinstance** command.

For more information, see the command.

#### <span id="page-140-0"></span>*Failing over a multi-instance integration node and queue manager*

An active integration node instance fails over when its associated active multi-instance queue manager either terminates unexpectedly, or stops in a controlled manner. The action of stopping an active integration node instance on an active multi-instance queue manager does not by itself cause a standby integration node instance to become active.

# **About this task**

The following examples list the 3 failover scenarios, and how to failover:

# **Procedure**

- Controlled failover.
	- Switch over to a standby instance by stopping an active queue manager with the **endmqm** command:

endmqm -s *QueueManager*

where *QueueManager* is the name of the queue manager that you are stopping. As the active instance of the queue managers goes down, the standby instance starts.

- Immediate failover.
	- Stop an active queue manager process with the **kill** command on Linux and UNIX, or end the process with the Windows task manager on Windows:

kill -9 amqzxma0 *ProcessID*

where *ProcessID* is the process ID of the amqzxma0 process that you need to kill. The standby instance of the queue manager becomes active.

- Shutting down the server.
	- Restart the server that the active instance of the queue manager is running on. The standby instance of the queue manager becomes active.

# **Results**

If the multi-instance integration node was configured as dependent on an MQ Service, when the multiinstance queue manager restarts, the integration node instance will also start on the computer on which the queue manager is running. Otherwise, the integration node that is in standby node becomes active.

# <span id="page-141-0"></span>**Using an integration node with an existing high availability manager**

You can use IBM App Connect Enterprise with an existing high availability manager, for example HACMP, HA/XD, Veritas Cluster Server (VCS), or HP-UX Serviceguard.

# **About this task**

The provision of multi-instance nodes facilitates the configuration of IBM App Connect Enterprise with a high availability (HA) manager.

This topic summarizes how to complete the following tasks:

- 1. Create an integration node.
- 2. Add an integration node instance.
- 3. Start an integration node.
- 4. Stop an integration node.
- 5. Monitor an integration node.
- 6. Delete an integration node.

# **Procedure**

1. To create an integration node, mount the shared resource onto your primary node and use the following **mqsicreatebroker** command with the **-e** parameter to specify your shared resource location.

```
mqsicreatebroker INODE -e /MQHA/MyIntNode/
```
where:

- INODE is the name of the integration node.
- /MQHA/INODE/ is the directory for your shared resource.
- 2. To add another integration node instance, mount the shared resource onto your secondary nodes and use the following **mqsiaddbrokerinstance** command.

```
mqsiaddbrokerinstance INODE -e /MQHA/MyIntNode/
```
where:

- INODE is the name of the integration node.
- /MQHA/INODE/ is the directory for your shared resource.
- 3. To start an integration node, you can use one of the following script files:

#### **hamqsi\_start\_broker**

```
#!/bin/ksh
# Module:
# hamqsi_start_broker
#
# Args:
# BROKER = name of integration node to start
#
```

```
# Description:
# This script attempts to start the MQSI integration node
#
# Runs as the userid which runs integration node, and must have 
# the user's environment (i.e. invoke from "su - $MQUSER ..")
#
BROKER=$1
if [ -z "$BROKER" ]
then
 echo "hamqsi_start_broker: ERROR! No integration node name supplied"
 echo " Usage: hamqsi_start_broker <BROKER>" 
 exit 1
fi
# Ensure that the integration node is not already running. In this test
# we look for any integration node-related processes, which might have
# been left around after a previous failure. Any that remain
# must now be terminated. This is a severe method of cleaning 
# up integration node processes.
# We stop the processes in the following order:
# bipservice - first so it cannot issue restarts
# bipbroker - next for same reason
# biphttplistener
# bipMQTT
# startDataFlowEngine
# DataFlowEngine - last
#
echo "hamqsi_start_broker: Ensure $BROKER not already running"
for process in bipservice bipbroker biphttplistener startDataFlowEngine DataFlowEngine
do
 # Output of kill redirected to /dev/null in case no processes
 ps -ef | grep "$process $BROKER" | grep -v grep | \
 awk '{print $2}'| xargs kill -9 > /dev/null 2>&1
done
# Start the integration node 
echo "hamqsi_start_broker: Start integration node " $BROKER
mqsistart $BROKER > /dev/null 2>&1
if [ $? -ne "0" ]
then 
 echo "hamqsi_start_broker: Bad result from mqsistart for $BROKER"
 exit 1
fi
# Check to see if the integration node service has started. This loop 
# uses a fixed online timeout of approx. 10 seconds.
TIMED_OUT=yes
i=0
while [ $i -lt 10 ]
do
 # Check for integration node start. We look for bipservice and 
 # bipbroker to be running; there might be no message flows
 # deployed.
 # Look to see whether bipservice is running
 cnt=`ps -ef | grep "bipservice $BROKER" | grep -v grep | wc -l`
 if [ $cnt -gt 0 ]
 then
 # Look to see whether bipbroker is running
 cnt=`ps -ef | grep "bipbroker $BROKER" | grep -v grep | wc -l`
 if [ $cnt -gt 0 ]
 then
 # Integration node is online
 echo "hamqsi_start_broker: ${BROKER} is running"
 TIMED_OUT=no
 break # out of timing loop
 fi
 fi
 # Manage the loop counter
 i=`expr $i + 1`
 sleep 1
done
# Report error if integration node failed to start in time
if [ ${TIMED_OUT} = "yes" ]
then 
 echo "hamqsi_start_broker: Integration node service failed to start: " $BROKER
 exit 1
fi
```
exit 0

#### **hamqsi\_start\_broker\_as**

```
#
#!/bin/ksh
# Module:
# hamqsi_start_broker_as
#
# Args:
# integration node = integration node name
# qm = name of integration node queue manager
# mquser = user account under which QM and Integration node are run
#
# Description:
# Starting an MQSI integration node requires the following services:
# (1) The MQSeries Queue Manager which supports the integration node 
# (2) The MQSI integration node service 
# This script provides a single source to initiate the required 
# services in sequence. 
# 
# Queue Manager:
# This script uses the strmqm script supplied by MQSeries V7
# 
# Integration node:
# This script then invokes the hamqsi_start_broker script which 
# checks that the integration node is fully stopped and then starts it.
#
# The hamqsi_start_broker_as script should be run as root.
# Check running as root
if [ `id -u` -ne 0 ]
then
 echo "Must be running as root"
 exit 1
fi
BROKER=$1
QM=$2
MQUSER=$3
# Check all parameters exist
if [ -z "$BROKER" ]
then
 echo "hamqsi_start_broker_as: ERROR! No integration node name supplied"
 echo " Usage: hamqsi_start_broker_as <BROKER> <QM> <MQUSER>"
 exit 1
fi
if [ -z "$QM" ]
then
 echo "hamqsi_start_broker_as: ERROR! No queue manager name supplied"
 echo " Usage: hamqsi_start_broker_as <BROKER> <QM> <MQUSER>"
 exit 1
fi
if [ -z "$MQUSER" ]
then
 echo "hamqsi_start_broker_as: ERROR! No Userid supplied"
 echo " Usage: hamqsi_start_broker_as <BROKER> <QM> <MQUSER>"
 exit 1
fi
# ------------------------------------------------------------------- 
# Start the Queue Manager 
#
echo "hamqsi_start_broker_as: Start Queue manager " $QM 
su $MQUSER -c "/opt/mqm/bin/strmqm $QM"
rc=$?
if [ $rc -ne 0 ]
then
 echo "hamqsi_start_broker_as: Could not start the queue manager"
 exit $rc
fi
# -------------------------------------------------------------------
```

```
# Start the Integration node
#
# Ensure that the integration node is not already running and start the Integration node 
su - $MQUSER -c "/MQHA/bin/hamqsi_start_broker $BROKER"
rc=$?
if [ $rc -ne 0 ]
then
 echo "hamqsi_start_broker_as: Could not start the integration node"
 exit $rc
fi
exit $rc
```
4. To stop an integration node, you can use one of the following script files:

#### **hamqsi\_stop\_broker**

```
#!/bin/ksh
# Module:
# hamqsi_stop_broker
#
# Args:
# integration node = name of integration node
# timeout = max time to allow for each phase of termination
#
# Description:
# This script stops the integration node, forcibly if necessary.
# The script should be run by the user account under which 
# the integration node is run, including environment. 
BROKER=$1
TIMEOUT=$2
if [ -z "$BROKER" ]
then
 echo "hamqsi_stop_broker: ERROR! No integration node name supplied"
 echo " Usage: hamqsi_stop_broker <BROKER> <TIMEOUT>"
 exit 1
fi
if [ -z "$TIMEOUT" ]
then
 echo "hamqsi_stop_broker: ERROR! No timeout supplied"
 echo " Usage: hamqsi_stop_broker <BROKER> <TIMEOUT>"
 exit 1
fi
for severity in normal immediate terminate
do
 # Issue the stop method in the background - we don't
 # want to risk having it hang us up, indefinitely. We
 # want to be able to concurrently run a TIMEOUT timer
 # to give up on the attempt, and try a more forceful 
 # stop. If the kill version fails then there is nothing 
 # more we can do here anyway.

 echo "hamqsi_stop_broker: Attempting ${severity} stop of ${BROKER}"
 case $severity in
 normal)
 # Minimum severity of stop is to issue mqsistop
 mqsistop $BROKER > /dev/null 2>&1 &
 ;;
 immediate)
 # This is an immediate stop.
 mqsistop $BROKER -i > /dev/null 2>&1 &
 ;;
 terminate)
 # This is a severe method of cleaning up integration node processes.
 # We stop the processes in the following order:
 # bipservice - first so it cannot issue restarts
 # bipbroker - next for same reason
 # biphttplistener
 # bipMQTT
 # startDataFlowEngine
 # DataFlowEngine - last
 for process in bipservice bipbroker biphttplistener startDataFlowEngine DataFlowEngine 
 do
 # Output of kill redirected to /dev/null in case no processes
```

```
 ps -ef | grep "$process $BROKER" | grep -v grep | \
 awk '{print $2}'| xargs kill -9 > /dev/null 2>&1
 done
 ;;
 esac
 echo "hamqsi_stop_broker: Waiting for ${severity} stop of ${BROKER} to complete"
 TIMED_OUT=yes
 SECONDS=0
 while (( $SECONDS < ${TIMEOUT} ))
 do
 # See whether there are any integration node processes still running 
 cnt=`ps -ef | \
 grep -E "bipservice $BROKER|bipbroker $BROKER|startDataFlowEngine $BROKER|
DataFlowEngine $BROKER|biphttplistener $BROKER" | \
 grep -v grep | wc -l`
 if [ $cnt -gt 0 ]
 then
 # It's still running...wait for timeout
 sleep 1 # loop granularity
 else
 # It's stopped, as desired
 echo "${BROKER} has stopped"
 TIMED_OUT=no
 break # out of while ..offline timeout loop
 fi
 done # timeout loop
 if [ ${TIMED_OUT} = "yes" ]
 then
 continue # to next level of urgency
 else
 break # instance is stopped, job is done
 fi
done # next level of urgency
if [ ${TIMED_OUT} = "no" ]
then
 echo "hamqsi_stop_broker: Completed"
 exit 0
else
 echo "hamqsi_stop_broker: Completed with errors"
 exit 1
fi
```
#### **hamqsi\_stop\_broker\_as**

```
#!/bin/ksh
# Module:
# hamqsi_stop_broker_as
#
# Arguments are:
# integration node = name of integration node 
# qm = name of integration node queue manager
# mquser = user account under which QM and integration node run
# timeout = max time to allow each phase of stop processing
#
# Description:
# This script stops the integration node, Queue Manager in that sequence.
# 
# Integration node:
# The script invokes the hamqsi_stop_broker script to stop the 
# integration node, which checks that the integration node is fully stopped.
# 
# Queue Manager:
# This script uses the strmqm script supplied by MQSeries V7 
# 
# The hamqsi_stop_broker_as script should be run as root. 
# Check running as root
if [ `id -u` -ne 0 ]
then
 echo "Must be running as root"
 exit 1
fi
```

```
BROKER=$1
QM=$2
MQUSER=$3
TIMEOUT=$4
# Check all parameters
if [ -z "$BROKER" ]
then
 echo "hamqsi_stop_broker_as: ERROR! No Integration node name supplied"
 echo " Usage: hamqsi_stop_broker_as <BROKER> <QM> <MQUSER> <TIMEOUT>"
 exit 1
fi
if [ -z "$QM" ]
then
 echo "hamqsi_stop_broker_as: ERROR! No queue manager name supplied"
 echo " Usage: hamqsi_stop_broker_as <BROKER> <QM> <MQUSER> <TIMEOUT>"
 exit 1
fi
if [ -z "$MQUSER" ]
then
 echo "hamqsi_stop_broker_as: ERROR! No userid supplied"
 echo " Usage: hamqsi_stop_broker_as <BROKER> <QM> <MQUSER> <TIMEOUT>"
 exit 1
fi
if [ -z "$TIMEOUT" ]
then
 echo "hamsi_stop_broker_as: ERROR! No Timeout value supplied"
 echo " Usage: hamqsi_stop_broker_as <BROKER> <QM> <MQUSER> <TIMEOUT>"
 exit 1
fi
METHOD_STATUS="OK"
# ------------------------------------------------------------------- 
# Stop the integration node
#
echo "hamqsi_stop_broker_as: Stop integration node " $BROKER
su - $MQUSER -c "/MQHA/bin/hamqsi_stop_broker $BROKER $TIMEOUT"
if [ $? -ne "0" ]
then
 # Even if the above operation failed, just report and then continue by 
 # stopping other components
 echo "hamqsi_stop_broker_as: Attempt to stop integration node $BROKER failed"
 METHOD_STATUS="Error"
fi
# ------------------------------------------------------------------- 
# Stop the Queue Manager, using script from MQ V7
#
echo "hamqsi_stop_broker_as: Stop Queue Manager $QM"
su $MQUSER -c "/opt/mqm/bin/endmqm -i $QM"
if [ $? -ne "0" ]
then
 # Even if the above operation failed, just report and then continue by 
 # stopping other components
 echo "hamqsi_stop_broker_as: Attempt to stop queue manager $QM failed"
 METHOD_STATUS="Error"
fi
if [ ${METHOD_STATUS} = "OK" ]
then
 exit 0
else
 echo "hamqsi_stop_broker_as: Completed with errors"
 exit 1
fi
```
5. To monitor an integration node, you can use the following script file that checks only for the existence of the main integration node processes and provides a successful return code if they are found:

#### **hamqsi\_monitor\_broker\_as**

#!/bin/ksh # Module: # hamqsi\_monitor\_broker\_as

```
#
# Args:
# BROKER = name of integration node in AppServer
# QM = name of queue manager in AppServer
# MQUSER = userid under which queue manager and integration node run
# 
# Description:
# This is the application monitor script used with HACMP/ES. It 
# needs to be invoked by a parameter-less wrapper script because
# HACMP does not allow parameters to be passed to application
# monitor scripts.
# 
# This hamqsi_monitor_broker_as script is run as root, and uses 
# su as needed to monitor the 3 components of the application server.
# 
# This script is tolerant of a queue manager that is still in
# startup. If the queue manager is still starting this application 
# monitor script will exit with 0 - which indicates
# to HACMP that there's nothing wrong. This is to allow for
# startup time for the queue manager which might exceed the 
# Stabilisation Interval set for the Application Monitor in HACMP/ES.
# 
# 
# Exit codes:
# 0 => Integration node & QM are all running OK or starting
# >0 => One or more components are not responding.
#
# Check running as root
if [ `id -u` -ne 0 ]
then
 echo "Must be running as root"
 exit 1
fi
BROKER=$1
QM=$2
MQUSER=$3
# Check the parameters
if [ -z "$BROKER" ]
then
 echo "hamqsi_monitor_broker_as: ERROR! No integration node name supplied"
 exit 1
fi
if [ -z "$QM" ]
then
 echo "hamqsi_monitor_broker_as: ERROR! No queue manager name supplied"
 exit 1
fi
if [ -z "$MQUSER" ]
then
 echo "hamqsi_monitor_broker_as: ERROR! No mquser supplied"
 exit 1
fi
# Use a state variable to reflect the state of components as they
# are tested. Valid values are "stopped", "starting" and "started"
# Initialise it to "stopped" for safety. 
STATE="stopped"
# ------------------------------------------------------------------
# Check that the queue manager is running or starting.
#
su - $MQUSER -c "echo 'ping qmgr' | runmqsc ${QM}" > /dev/null 2>&1
pingresult=$?
# pingresult will be 0 on success; non-zero on error (man runmqsc)
if [ $pingresult -eq 0 ]
then 
 # ping succeeded
 echo "hamqsi_monitor_broker_as: Queue Manager ${QM} is responsive"
 STATE="started"
else 
 # ping failed
 # Don't condemn the QM immediately, it might be in startup.
 # The following regexp includes a space and a tab, so use tab-friendly
 # editors.
 srchstr=" $QM[ ]*$"
 cnt=`ps -ef | grep strmqm | grep "$srchstr" | grep -v grep \
```

```
 | awk '{print $2}' | wc -l`
 if [ $cnt -gt 0 ]
 then
 # It appears that QM is still starting up, tolerate
 echo "hamqsi_monitor_broker_as: Queue Manager ${QM} is starting"
 STATE="starting"
 else
 # There is no sign of QM start process
 echo "hamqsi_monitor_broker_as: Queue Manager ${QM} is not responsive"
 STATE="stopped"
 fi
fi
# Decide whether to continue or to exit
case $STATE in
 stopped)
 echo "hamqsi_monitor_broker_as: Queue manager ($QM) is not running correctly"
 exit 1 
 ;;
 starting)
 echo "hamqsi_monitor_broker_as: Queue manager ($QM) is starting"
 echo "hamqsi_monitor_broker_as: WARNING - Stabilisation Interval might be too short"
 echo "hamqsi_monitor_broker_as: WARNING - No test of integration node $BROKER will be
 conducted"
 exit 0 
 ;;
 started)
 echo "hamqsi_monitor_broker_as: Queue manager ($QM) is running"
 continue 
 ;;
esac
# ------------------------------------------------------------------
# Check the MQSI integration node is running 
# 
# Re-initialise STATE for safety
STATE="stopped"
#
# The integration node runs as a process called bipservice which is responsible
# for starting and re-starting the admin agent process (bipbroker). 
# The bipbroker is responsible for starting any DataFlowEngines. The 
# bipbroker starts the DataFlowEngines using the wrapper script 
# startDataFlowEngine. If no integration servers have been assigned to 
# the integration node there will be no DataFlowEngine processes. There should 
# always be a bipservice and bipbroker process pair. This monitor 
# script only tests for bipservice, because bipservice should restart 
# bipbroker if necessary - the monitor script should not attempt to 
# restart bipbroker and it might be premature to report an absence 
# of a bipbroker as a failure.
#
cnt=`ps -ef | grep "bipservice $BROKER" | grep -v grep | wc -l`
if [ $cnt -eq 0 ]
then 
 echo "hamqsi_monitor_broker_as: MQSI integration node $BROKER is not running"
 STATE="stopped"
else
 echo "hamqsi_monitor_broker_as: MQSI integration node $BROKER is running" 
 STATE="started"
fi
# Decide how to exit
case $STATE in
 stopped)
 echo "hamqsi_monitor_broker_as: Integration node ($BROKER) is not running correctly"
 exit 1 
 ;;
 started)
 echo "hamqsi_monitor_broker_as: Integration node ($BROKER) is running"
 exit 0 
 ;;
esac
```
If you require more information than that supplied by the preceding example, you can code your monitor to do the following actions:

- Subscribe to IBM App Connect Enterprise accounting and statistics, and analyze the results.
- Put a dummy message through the integration node and analyze the results.

6. Before you delete the integration node on the primary node, you must delete any integration nodes on the standby nodes. For more information, see "Deleting an [integration](#page-176-0) node" on page 165.

# <span id="page-149-0"></span>**Using an integration node with an existing Windows Cluster (Windows Server)**

You can use IBM App Connect Enterprise with the existing high availability manager for Windows Server (Failover Cluster Manager).

# **About this task**

For more information about the versions of Windows Server that are supported by IBM App Connect Enterprise, see the IBM App Connect Enterprise system [requirements](https://www.ibm.com/support/pages/node/6456781) web page.

This topic summarizes how to complete the following tasks:

- 1. Complete the prerequisite setup.
- 2. Configure a local group.
- 3. Create an integration node.
- 4. Add integration node instances to the additional nodes.
- 5. Add the integration node service to the cluster configuration
- 6. Start and stop an integration node.
- 7. Delete an integration node.

# **Procedure**

- 1. To complete the prerequisite setup, complete the following steps:
	- a) Validate your Failover Cluster Manager configuration.
	- b) Complete all of the steps documented in 'Supporting the Microsoft Cluster Service' of the IBM MQ documentation to create a cluster configuration that contains the queue manager on which you want the integration node to run.
	- c) Note the haregtyp.exe command as a prerequisite for creating IBM MQ resources in the cluster.
- 2. To configure a local group, ensure that the domain user under which you want the integration node to run exists in the local mqbrkrs group on all nodes on which you want the integration node to run.
- 3. To create an integration node, use the following **mqsicreatebroker** command on the node on which your cluster is currently running.

**mqsicreatebroker** INODE -q MQ1 -e E:\ACE\Workspace

where:

- INODE is the name of the integration node.
- MQ1 is the name of the queue manager.
- E:\ACE\Workspace is the directory of a shared disk (nonquorum) in your cluster configuration.
- 4. To add this integration node instance to the other nodes in your cluster, switch your cluster to each node in turn. When a node is active, use the following **mqsiaddbrokerinstance** command.

**mqsiaddbrokerinstance** INODE -e E:\ACE\Workspace

where:

- INODE is the name of the integration node.
- E:\ACE\Workspace is the directory of a shared disk (nonquorum) in your cluster configuration.
- 5. To add an integration node generic service resource to the cluster which contains the integration node queue manager, complete the following steps:
	- a) Select the IBM App Connect Enterprise component integration\_node service when asked. All other settings can be left unchanged.
	- b) Add a dependency on the IBM MQ resource, to ensure that the queue manager is started before the integration node.
- 6. To start and stop the integration node resource, use Failover Cluster Manager.
- 7. To delete an integration node resource from the Failover Cluster Manager, take the following steps:
	- a) Delete the integration node generic service from the cluster configuration.
	- b) Use the **mqsiremovebrokerinstance** command on all nodes but one, moving the cluster between nodes before running each command.
	- c) On the final node, use the **mqsideletebroker** command to completely remove the integration node configuration.

### **Results**

For further information about configuring IBM MQ with a high availability manager for Windows Server, see the IBM MQ product [documentation](https://www.ibm.com/support/knowledgecenter/SSFKSJ/com.ibm.mq.helphome.doc/product_welcome_wmq.htm) online.

See the following topics:

- Introducing MSCS clusters
- Supporting the Microsoft Cluster Service (MSCS)
- Setting up IBM MQ for MSCS clustering

# <span id="page-150-0"></span>**Using an integration node with an RDQM configuration**

You can use IBM App Connect Enterprise with an IBM MQ replicated data queue manager (RDQM), to provide a high availability (HA) solution.

# **About this task**

An RDQM configuration consists of three servers configured in a high availability (HA) group, each with an instance of the queue manager. One instance is the running queue manager, which synchronously replicates its data to the other two instances. If the server running this queue manager fails, another instance of the queue manager starts and has current data to work with. The three instances of the queue manager share a floating IP address, so clients need to be configured with only a single IP address. Only one instance of the queue manager can run at any one time, even if the HA group becomes partitioned due to network problems. The server running the queue manager is known as the primary, and each of the other two servers is known as a secondary.

For more information about RDQM, see the IBM MQ product [documentation](https://www.ibm.com/support/knowledgecenter/SSFKSJ/com.ibm.mq.helphome.doc/product_welcome_wmq.htm) online.

You can configure an integration node to work with an RDQM high availability solution, by completing the following steps:

### **Procedure**

- 1. Install IBM App Connect Enterprise on all hosts that are part of the RDQM cluster.
- 2. On all hosts, add the mqm user ID and your login user ID to the **mqbrkrs** group.
- 3. Restart the queue manager to ensure that it gains the **mqbrkrs** group membership.
- 4. Create a directory in the queue manager vols directory for the integration node, as shown in the following example:

# mkdir /var/mqm/vols/ha1/userdata/ace

# chown mqm:mqbrkrs /var/mqm/vols/ha1/userdata/ace

# chmod 775 /var/mqm/vols/ha1/userdata/ace

5. Use the **mqsicreatebroker** command to create an integration node called ACEHA1, set the new data directory, and specify that the integration node is to be started and stopped as an MQ service when the queue manager starts and stops:

# mqsicreatebroker -e /var/mqm/vols/ha1/userdata/ace -d defined -q HA1 ACE1HA1

6. Configure the integration node by editing its node.conf.yaml configuration file:

# vi /var/mqm/vols/ha1/userdata/ace/mqsi/components/ACEHA1/node.conf.yaml

If your system has a limited amount of memory, consider reducing the amount of memory required by IBM App Connect Enterprise by setting the **startListener** property in the **NodeHttpListener** section to false to turn off the biphttplistener process:

NodeHttpListener: startListener: false

7. Start the integration node by running the **mqsistart** command:

# mqsistart ACEHA1

8. Verify that the integration node is running by using the **mqsilist** command:

# mqsilist

A response similar to the following message confirms that the integration node is running:

```
BIP1376I: Integration node 'ACEHA1' is an active multi-instance or High Availability
 integration node that is running on queue manager 'HA1'. 
The administration URI is 'http://admin.myloc.company.com:4414'
BIP8071I: Successful command completion.
```
If the integration node does not start, check for FDC files in the /var/mqm/errors directory and the contents on the queue manager error log. Also check the contents of the service log file:

/var/mqsi/common/log/ACEHA1.mqservice.log

9. Create an integration server on integration node ACEHA1:

# mqsicreateexecutiongroup -e default ACEHA1

10. Create the instances on the other nodes by using the **mqsiaddbrokerinstance** command. This command cannot be run unless the /var/mqm/vols/ha1 filesystem exists, so you must fail over to each node in turn by using the IBM MQ **rdqmadm** command and then add the broker instance by using the **mqsiaddbrokerinstance** command.

For each node, complete the following steps:

a) Run the IBM MQ command **rdqmadm**, specifying the name of the queue manager (for example, HA1):

# rdqmadm -p -m HA1

b) Run the IBM App Connect Enterprise command **mqsiaddbrokerinstance**, specifying the integration node name (for example, ACEHA1) and the filesystem to be used:

# mqsiaddbrokerinstance ACEHA1 -e /var/mqm/vols/ha1/userdata/ace

11. You have now configured an RDQM solution.

# <span id="page-152-0"></span>**HTTP proxy servlet overview**

By using the HTTP proxy servlet in a servlet container, you can support high availability, load distribution, access to the integration node from multiple IP addresses and ports, and a larger number of concurrent HTTP sessions.

The HTTP proxy servlet is a Java servlet that you can use in a servlet container, such as WebSphere Application Server Liberty Profile or Apache Tomcat, or in an application server such as IBM WebSphere Application Server. The HTTP proxy servlet receives HTTP requests from web services client applications and replaces the support that is provided by the integration node and embedded (integration server) HTTP listeners.

The HTTP proxy servlet supports SSL (HTTPS) secure protocol when it is deployed in a servlet container that is configured to support SSL.

If you are deploying a web browser-based JavaScript application that uses the JavaScript client API to call an IBM App Connect Enterprise integration service, then you must deploy the proxy servlet on the same web application server as your JavaScript application. For more information about the JavaScript client API, see ["Integration](#page-2006-1) service JavaScript client API " on page 1995.

You cannot use the HTTP proxy servlet if you configure your integration node environment to use multiinstance IBM MQ queue managers, because the HTTP proxy servlet cannot connect to the standby queue manager when it becomes active.

For a detailed description of the HTTP proxy servlet, see "HTTP proxy servlet [operation"](#page-152-1) on page 141.

Before you install and test the HTTP proxy servlet, ensure that you understand the following concepts:

- ["Working](#page-803-0) with HTTP flows" on page 792
- "HTTP [listeners"](#page-806-0) on page 795
- "HTTP proxy servlet [operation"](#page-152-1) on page 141
- ["Importance](#page-158-0) of the context root when you configure the HTTP proxy servlet" on page 147

When you have gained an understanding of the HTTP proxy servlet concepts, read the following topics to help you configure, install, and test the HTTP proxy servlet:

- ["Configuring](#page-160-0) the HTTP proxy servlet" on page 149
- ["Deploying](#page-170-0) the HTTP proxy servlet on a servlet container" on page 159
- ["Testing](#page-175-0) the HTTP proxy servlet" on page 164

### <span id="page-152-1"></span>*HTTP proxy servlet operation*

Before you deploy the HTTP proxy servlet, ensure that you understand how the HTTP proxy servlet manages the communication between IBM App Connect Enterprise applications and web services clients in a number of supported configurations.

The HTTP proxy servlet is a Java Web Application Archive (.war) file that is part of the runtime environment, and can be found in the following directory:

*install\_dir*/tools

where *install\_dir* is the name of your App Connect Enterprise runtime installation directory.

The HTTP proxy servlet is a Java servlet that receives HTTP requests. The HTTP proxy servlet matches the received web address with the web address that the HTTP or SOAP input nodes are monitoring, then passes the HTTP request message to the correct HTTP or SOAP input node flow by using IBM MQ.

The HTTP proxy servlet receives response messages from the HTTP or SOAP reply nodes and sends them back to the client applications over HTTP or HTTPS. The integration node has several internal IBM MQ queues (SYSTEM.BROKER.WS.\* queues), which are used for the communication between the HTTP proxy servlet and the HTTP or SOAP input and reply nodes.

The HTTP proxy servlet is deployed in a *servlet container*. A servlet container (or web container) is the runtime environment for servlets and Java Server Pages (JSP). Apache Tomcat is an example of a servlet container. WebSphere Application Server is an example of an application server, which includes the

functions of a servlet container. The HTTP proxy servlet can be deployed in a local servlet container that is running on the same machine as IBM App Connect Enterprise or on a remote servlet container that is running on a different machine to IBM App Connect Enterprise. The servlet container must allow the HTTP proxy servlet to configure and call the IBM MQ classes for Java.

After the HTTP proxy servlet is deployed and running on the servlet container, it uses the HTTP listener of the servlet container to receive HTTP requests. If the servlet container is configured to support SSL (HTTPS), web services requests are received by the message flows by using SSL.

The following topics describe some common scenarios that are based on typical IBM App Connect Enterprise deployments, and the HTTP proxy servlet configuration parameters that are required:

- The HTTP proxy servlet is on the same machine as IBM App Connect [Enterprise](#page-153-0)
- The HTTP proxy servlet is on a different machine to IBM App Connect [Enterprise](#page-154-0)
- The HTTP proxy servlet is on a machine with its own queue [manager](#page-155-0)
- The HTTP proxy servlet is deployed in an environment with a network [local-balancer](#page-156-0)

<span id="page-153-0"></span>*HTTP proxy servlet is deployed to a servlet container on the same machine as IBM App Connect Enterprise* You can configure the HTTP proxy servlet for a deployment where the HTTP proxy servlet is deployed to a servlet container on the same machine as IBM App Connect Enterprise.

In the following figure, the HTTP proxy servlet is running on the same machine as the integration node. The HTTP proxy servlet connects to the integration node queue manager by using bindings mode (local connection).

![](_page_153_Figure_9.jpeg)

In this configuration example, you must configure the following HTTP proxy servlet configuration parameters. For information about configuring the HTTP proxy servlet, see ["Configuring](#page-160-0) the HTTP proxy [servlet"](#page-160-0) on page 149.

- Set **useClientMode** to false.
- Set **useQueueManagerDataInsteadOfConfigFile** to "".
- Set **configFile** to the location of the configuration file, for example, C:\ProgramData\IBM\MQSI \components\*my\_node*\config\wsplugin6.conf.

where *my\_node* is the name of your integration node.

Before you configure, deploy, and test the HTTP proxy servlet, ensure that you understand the following concepts:

- ["Working](#page-803-0) with HTTP flows" on page 792
- "HTTP [listeners"](#page-806-0) on page 795
- "HTTP proxy servlet [operation"](#page-152-1) on page 141
- ["Importance](#page-158-0) of the context root when you configure the HTTP proxy servlet" on page 147

When you have gained an understanding of the HTTP proxy servlet concepts, read the following topics to help you configure, deploy, and test the HTTP proxy servlet:

- ["Configuring](#page-160-0) the HTTP proxy servlet" on page 149
- ["Deploying](#page-170-0) the HTTP proxy servlet on a servlet container" on page 159
- ["Testing](#page-175-0) the HTTP proxy servlet" on page 164

<span id="page-154-0"></span>*HTTP proxy servlet is deployed to a servlet container that is on a different machine to IBM App Connect Enterprise*

You can configure the HTTP proxy servlet for a deployment where the HTTP proxy servlet is deployed to a servlet container on a different machine to IBM App Connect Enterprise, with an IBM MQ client link to the integration node queue manager.

In the following figure, the HTTP proxy servlet is running on a remote machine to the integration node. The HTTP proxy servlet connects to the integration node queue manager by using an IBM MQ client connection, the HTTP proxy servlet can be configured to access HTTP or SOAP nodes, and the HTTP or SOAP node configuration is retrieved from the SYSTEM.BROKER.WS.ACK queue.

![](_page_154_Figure_13.jpeg)

In this configuration example, you must configure the following HTTP proxy servlet configuration parameters. For information about configuring the HTTP proxy servlet, see ["Configuring](#page-160-0) the HTTP proxy [servlet"](#page-160-0) on page 149.

• Set **useClientMode** to true.

- Set **useQueueManagerDataInsteadOfConfigFile** to \* or the integration node queue manager name.
- Set **clientModeHostname**, **clientModeChannelName**, and **clientModePortNumber** to the correct values as detailed in "HTTP proxy servlet [configuration](#page-162-0) parameters" on page 151.

The HTTP proxy servlet attempts to connect to the remote queue manager for the integration node by reading the required configuration data from the IBM MQ client connection. For the client connection to succeed, you must start the SYSTEM.DEFAULT.LISTENER.TCP listener in the queue manager. For more information, search for *START LISTENER* in the IBM MQ product documentation.

Before you configure, deploy, and test the HTTP proxy servlet, ensure that you understand the following concepts:

- ["Working](#page-803-0) with HTTP flows" on page 792
- "HTTP [listeners"](#page-806-0) on page 795
- "HTTP proxy servlet [operation"](#page-152-1) on page 141
- ["Importance](#page-158-0) of the context root when you configure the HTTP proxy servlet" on page 147

When you have gained an understanding of the HTTP proxy servlet concepts, read the following topics to help you configure, deploy, and test the HTTP proxy servlet:

- ["Configuring](#page-160-0) the HTTP proxy servlet" on page 149
- ["Deploying](#page-170-0) the HTTP proxy servlet on a servlet container" on page 159
- ["Testing](#page-175-0) the HTTP proxy servlet" on page 164

<span id="page-155-0"></span>*HTTP proxy servlet is deployed to a servlet container on a machine with its own queue manager* You can configure the HTTP proxy servlet for a deployment where the HTTP proxy servlet is deployed to a servlet container that is on a machine with its own queue manager and an IBM MQ channel link to the integration node queue manager.

In this configuration example, you must configure the following HTTP proxy servlet configuration parameters. For information about configuring the HTTP proxy servlet, see ["Configuring](#page-160-0) the HTTP proxy [servlet"](#page-160-0) on page 149.

- Set **useClusterMode** to true.
- Set **clusterModeQueueManagerName** to the queue manager of the Web servlet container.
- Set **clusterModeReplyToQ** to a queue that exists on that queue manager.

The HTTP proxy servlet attempts to open the queue SYSTEM.BROKER.WS.INPUT on the specified queue manager by using the queue manager name from the configuration file. Therefore, you must set up channels and transmit queues beforehand to ensure that the messages arrive on the queue manager of the integration node.

You must copy the configuration files from the integration node machine in this scenario.

Before you configure, deploy, and test the HTTP proxy servlet, ensure that you understand the following concepts:

- ["Working](#page-803-0) with HTTP flows" on page 792
- "HTTP [listeners"](#page-806-0) on page 795
- "HTTP proxy servlet [operation"](#page-152-1) on page 141
- ["Importance](#page-158-0) of the context root when you configure the HTTP proxy servlet" on page 147

When you have gained an understanding of the HTTP proxy servlet concepts, read the following topics to help you configure, deploy, and test the HTTP proxy servlet:

- ["Configuring](#page-160-0) the HTTP proxy servlet" on page 149
- ["Deploying](#page-170-0) the HTTP proxy servlet on a servlet container" on page 159
- ["Testing](#page-175-0) the HTTP proxy servlet" on page 164

<span id="page-156-0"></span>*HTTP proxy servlet is deployed to a servlet container that is on a different machine to IBM App Connect Enterprise with a network load-balancer for distributing work to several integration nodes* You can configure the HTTP proxy servlet for a deployment where the HTTP proxy servlet is deployed to a servlet container that is on a different machine to IBM App Connect Enterprise, and the servlet container has an IBM MQ client link to the integration node queue manager. In this configuration, a network loadbalancer is used to distribute work to several integration nodes.

In the following figure the HTTP proxy servlet is configured to load balance IBM MQ connections across multiple integration nodes. A network load balancer is required for this configuration.

When the HTTP proxy servlet is configured to connect to multiple integration nodes, the integration nodes must be identical clones of each other, which means that the same HTTP and SOAP flows are deployed with the same web addresses.

The HTTP proxy servlet sends the HTTP requests over the IBM MQ connections to distribute the load between the active integration node connections.

![](_page_157_Figure_0.jpeg)

The configuration is the same as that described in "HTTP proxy servlet is deployed to a servlet [container](#page-154-0) that is on a different machine to IBM App Connect [Enterprise"](#page-154-0) on page 143, but the network loadbalancer replaces the integration node machine. Configuration files cannot be used because there are several integration nodes behind one virtual IP address, and each one has a different configuration file. The HTTP proxy servlet loads information for each connection, and uses the relevant configuration information for each integration node.

In this configuration example, you must configure the following HTTP proxy servlet configuration parameters. For information about configuring the HTTP proxy servlet, see ["Configuring](#page-160-0) the HTTP proxy [servlet"](#page-160-0) on page 149.

• Set **useClientMode** to true.

- Set **useQueueManagerDataInsteadOfConfigFile** to \* or the integration node queue manager name.
- Set **clientModeHostname**, **clientModeChannelName**, and **clientModePortNumber** to the correct values as detailed in "HTTP proxy servlet [configuration](#page-162-0) parameters" on page 151.

If failover is one of the reasons for deploying this configuration, it is recommended that you configure the following additional HTTP proxy servlet configuration parameters:

- Set **clientModeConnectRetryCount** to a value equal or higher than the number of integration nodes. This setting ensures that a single failed server does not cause intermittent errors, even if the load-balancer does simple round-robin scheduling. The HTTP proxy servlet uses the first available integration node.
- Set **reconnectActiveLinksAge** to a value less than the firewall timeout. This setting prevents the reuse of old connections that might have been discarded by firewalls between the HTTP proxy servlet and the load-balancer (or between the load-balancer and the integration nodes).

You can set **testConnectionBeforeReuse** to true as an alternative way to manage dropped IBM MQ connections between the HTTP proxy servlet and integration node queue managers. However, this option causes an MQINQ call to be performed before any attempt to send data to the integration node. If the MQINQ call fails, a new connection is established, and the data is sent over the new connection. Because the configuration adds another operation to the MQPUT and MQGET calls, it results in significant processing for every message; use this option only if no alternative options are available. For information about MQINQ, MQPUT, and MQGET calls, search for *Function calls* in the IBM MQ product documentation.

Before you configure, deploy, and test the HTTP proxy servlet, ensure that you understand the following concepts:

- ["Working](#page-803-0) with HTTP flows" on page 792
- "HTTP [listeners"](#page-806-0) on page 795
- "HTTP proxy servlet [operation"](#page-152-1) on page 141
- ["Importance](#page-158-0) of the context root when you configure the HTTP proxy servlet" on page 147

When you have gained an understanding of the HTTP proxy servlet concepts, read the following topics to help you configure, deploy, and test the HTTP proxy servlet:

- ["Configuring](#page-160-0) the HTTP proxy servlet" on page 149
- ["Deploying](#page-170-0) the HTTP proxy servlet on a servlet container" on page 159
- ["Testing](#page-175-0) the HTTP proxy servlet" on page 164

# <span id="page-158-0"></span>*Importance of the context root when you configure the HTTP proxy servlet*

You must assign a context root to the HTTP proxy servlet when you deploy the HTTP proxy servlet to a servlet container. The choice of context root determines the message flow nodes or integration service URLs with which the HTTP proxy servlet can communicate.

Web addresses, or Universal Resource Locators (URLs), have an important role when HTTP or SSL (HTTPS) protocols are used.

The HTTP proxy servlet passes the requests from the servlet container to the integration node and vice versa.

Each HTTP or SOAP input node expects to receive requests from a specific web address (or web addresses when wildcard characters are used). The servlet container also uses the web address to locate the servlets that are going to process the HTTP or HTTPS requests that the servlet container receives on behalf of the integration node.

The web address is structured in the following way:

```
schema://host_name:port/url_path
```
where:

#### *schema*

Specifies the protocol (HTTP or HTTPS).

#### *host\_name*

Specifies the host name or IP address of the server where the servlet container is running.

*port*

Specifies the port number on which the servlet container is listening.

#### *url\_path*

Specifies the URL path; a series of tokens (separated by slashes /) that identify both the HTTP proxy servlet, and the HTTP or SOAP input nodes.

When you use the HTTP proxy servlet, the URL path is partitioned as follows:

*context\_root*/*node\_url\_path*

#### where:

#### *context\_root*

Specifies the part of the URL path (context root) that is allocated to the proxy servlet by the servlet container when the proxy servlet is deployed.

#### *node\_url\_path*

Specifies the part of the URL path that makes the web address unique to a specific HTTP or SOAP input node.

**Note:** You can set *context\_root* to / in which case *url\_path* and *node\_url\_path* are the same.

The entire URL path must be configured in the properties of the HTTPInput or SOAPInput node. For more information, see node and node.

For example, you might have HTTPInput nodes that are configured to receive requests for the following web addresses:

- Node1: http://myhost.com/app1
- Node2: http://myhost.com/public/app2
- Node3: http://myhost.com/public/app3
- Node4: http://myhost.com/private/app4

If you set the context root for your HTTP proxy servlet to /public, then you can communicate with Node2 and Node3 via the HTTP proxy servlet.

If you set the context root for your HTTP proxy servlet to /private, then you can communicate with Node4 via the HTTP proxy servlet.

If you set the context root for your HTTP proxy servlet to /, then you can communicate with all of the HTTPInput nodes via the HTTP proxy servlet.

#### **Choosing a context root for the HTTP proxy servlet**

- If you have many existing applications that you want to access with the HTTP proxy servlet, and the input nodes or integration services do not use URLs with a common root, you might want to set the context root for the HTTP proxy servlet to /. Then you do not need to modify the URLs used by your input nodes or integration services. However, if you set the context root for the HTTP proxy servlet to /, then the HTTP proxy servlet becomes the default application for the servlet container, and the HTTP proxy servlet attempts to process all requests that do not match the context root of any other applications that are hosted by the servlet container.
- If you want to access a subset of your existing applications with the HTTP proxy servlet, you might configure the URLs for the input nodes or integration services to start with a consistent value, for example /public. Then you must set the context root of the HTTP proxy servlet to the same value.
- If you are building applications from scratch, then consider the requirements of the HTTP proxy servlet when you plan the structure of the URLs you configure for your input nodes or integration services.

Before you install and test the HTTP proxy servlet, ensure that you understand the following concepts:

- ["Working](#page-803-0) with HTTP flows" on page 792
- "HTTP [listeners"](#page-806-0) on page 795
- "HTTP proxy servlet [operation"](#page-152-1) on page 141

When you have gained an understanding of the HTTP proxy servlet concepts, read the following topics to help you configure, install, and test the HTTP proxy servlet:

- ["Configuring](#page-160-0) the HTTP proxy servlet" on page 149
- ["Deploying](#page-170-0) the HTTP proxy servlet on a servlet container" on page 159
- ["Testing](#page-175-0) the HTTP proxy servlet" on page 164

# <span id="page-160-0"></span>*Configuring the HTTP proxy servlet*

Configure the HTTP proxy servlet with the details of the integration node environment to which the HTTP proxy servlet connects. The HTTP proxy servlet must be configured before you deploy the HTTP proxy servlet to a servlet container.

# **Before you begin**

In order that the HTTP proxy servlet can access the SOAPInput and SOAPReply nodes, you must enable the integration node listener for each integration server where message flows with SOAP nodes are deployed. See "HTTP [listeners"](#page-806-0) on page 795 and "Switching from [embedded](#page-809-0) listeners to an integration node [listener"](#page-809-0) on page 798.

# **About this task**

The HTTP proxy servlet proxyservlet.war file is part of the runtime environment, and can be found in the following directory:

*install\_dir*/server/tools

where *install\_dir* specifies the name of your runtime installation directory.

Complete the following steps to configure the web deployment descriptor (web.xml) for the HTTP proxy servlet by using the IBM App Connect Enterprise Toolkit.

- 1. To import and configure a .war file, you must have the Eclipse Java EE developer Tools feature installed in the IBM App Connect Enterprise Toolkit. This feature is not included in the IBM App Connect Enterprise Toolkit by default but can be installed by completing the following instructions:
	- a) From the IBM App Connect Enterprise Toolkit menu, click **Help** > **Install New Software**.
	- b) Enter the following URL in the "Work with" field:
		- http://download.eclipse.org/releases/juno
	- c) Click **Add** and enter a name for the site. For example, Eclipse Juno downloads.
	- d) Click **OK** and wait until the available features are listed.
	- e) Expand the **Web, XML, Java EE and OSGi Enterprise Development** category, select the **Eclipse Java EE Developer Tools** feature and click **Next**.

The **Install Details** dialog is displayed.

- f) Click **Next**, accept the license, and then click **Finish**. The feature is installed.
- g) Click **Yes** when you are prompted to restart the IBM App Connect Enterprise Toolkit.

The **Eclipse Java EE Developer Tools** feature is now available in the IBM App Connect Enterprise Toolkit.

- 2. From the IBM App Connect Enterprise Toolkit menu, switch to the Java EE perspective by clicking **Window** > **Open Perspective** > **Other** and clicking **Java EE**.
- 3. Click **File** > **Import**, expand the **Web** section, select **WAR file** in the list, and click **Next**.
- 4. Click **Browse** to find the proxyservlet.war file in *install\_dir*\server\tools, where *install\_dir* specifies the name of your IBM App Connect Enterprise installation directory (for example, C:\Program Files\IBM\ACE\12.0.*n*.0\server\tools\proxyservlet.war), and click **Open**.
- 5. Set the name of the Web project to proxyservlet and click **Finish**.

The HTTP proxy servlet is now ready for configuring by using the Java EE perspective.

- 6. In the **Project Explorer** view, expand **proxyservlet** and double-click **Deployment Descriptor** to view the web deployment descriptor.
- 7. Find the **Servlets and JSPs** section in the Web Deployment Descriptor, and click the servlet link called **WBIMBServlet** to display the servlet web address mappings and initialization parameters.

The same parameters in the web.xml file can be configured through JNDI in WebSphere Application Server. This alternative method means that you set up at the application server side only once for any future deployment of the proxy servlet. This operation is possible because the JNDI configuration parameters take precedence over the initialization parameters in the web.xml file. For more information about setting up the JNDI interface for the proxy servlet, see ["Setting](#page-167-0) up the JNDI [interface](#page-167-0) for the proxy servlet" on page 156.

- 8. Click the **Source** tab, which is found at the bottom of the **Deployment Descriptor** view. The source of the web deployment descriptor (web.xml) displays the HTTP proxy servlet parameters.
- 9. Edit the HTTP proxy servlet parameters as required; see "HTTP proxy servlet [configuration](#page-162-0) [parameters"](#page-162-0) on page 151.
- 10. When the configuration is complete, save the changes to the web.xml file by pressing **Ctrl+S**.
- 11. Export the configured HTTP proxy servlet ready for deployment to a servlet container by completing the following steps:
	- a) In the **Project Explorer** view, right-click the **Deployment Descriptor** for the proxyservlet Web project, and click **Export** > **WAR file**.

The **WAR Export** dialog window is displayed.

- b) Click **Browse** and specify a location and a name for the configured WAR file. For example, myproxyserlet.war.
- c) Click **Save** and then click **Finish**.

# **Results**

You have now configured the HTTP proxy servlet with the initialization parameters.

# **What to do next**

Deploy and configure the HTTP proxy servlet on the web application server that will host the JavaScript application, see ["Deploying](#page-170-0) the HTTP proxy servlet on a servlet container" on page 159.

#### <span id="page-162-0"></span>*HTTP proxy servlet configuration parameters*

Before you can deploy the HTTP proxy servlet to the servlet container, you must configure it with the following initialization parameters for the integration node environment to which the HTTP proxy servlet connects.

The parameters that you can configure for the HTTP proxy servlet are detailed in the following sections. For information about how to configure the HTTP proxy servlet, see ["Configuring](#page-160-0) the HTTP proxy servlet" on [page](#page-160-0) 149.

- ["General](#page-163-0) options" on page 152
- ["Information](#page-164-0) options" on page 153
- ["ReplyToQ](#page-164-1) and QMgr options" on page 153
- "SSL [connection](#page-164-2) options" on page 153
- "MQ [connection](#page-165-0) options" on page 154

The following topics describe some common scenarios and the HTTP proxy servlet configuration parameters that are required.

- "HTTP proxy servlet is deployed to a servlet [container](#page-153-0) on the same machine as IBM App Connect [Enterprise"](#page-153-0) on page 142
- "HTTP proxy servlet is deployed to a servlet [container](#page-154-0) that is on a different machine to IBM App Connect [Enterprise"](#page-154-0) on page 143
- "HTTP proxy servlet is deployed to a servlet container on a machine with its own queue [manager"](#page-155-0) on [page](#page-155-0) 144
- "HTTP proxy servlet is deployed to a servlet [container](#page-156-0) that is on a different machine to IBM App Connect Enterprise with a network [load-balancer](#page-156-0) for distributing work to several integration nodes" on [page](#page-156-0) 145

<span id="page-163-0"></span>

| Parameter<br>name             | Default<br>value                                         | Description                                                                                                                                                                                                                                                                                                                                                                   |
|-------------------------------|----------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| brokerName                    | *                                                        | Set<br>to<br>*<br>or<br>the<br>name<br>of<br>your<br>integration<br>node.                                                                                                                                                                                                                                                                                                     |
|                               |                                                          | Use<br>this<br>parameter<br>to<br>specify<br>the<br>name<br>that<br>is<br>used<br>for<br>error<br>messages;<br>the<br>value<br>is<br>auto-detected<br>if<br>set<br>to<br>"*"'.                                                                                                                                                                                                |
|                               |                                                          | Specify<br>a<br>value<br>if<br>several<br>integration<br>nodes<br>are<br>being<br>used<br>by<br>the<br>HTTP<br>proxy<br>servlet,<br>and<br>a<br>single<br>name<br>is<br>required<br>for<br>error<br>messages.                                                                                                                                                                 |
| configFilePath                | /var/mqsi/<br>components/INODE/<br>config/wsplugin6.conf | Specify<br>the<br>full<br>path<br>of<br>the<br>configuration<br>file.                                                                                                                                                                                                                                                                                                         |
|                               |                                                          | If<br>the<br>integration<br>node<br>that<br>is<br>used<br>by<br>the<br>HTTP<br>proxy<br>servlet<br>is<br>local,<br>set<br>this<br>parameter<br>to<br>the<br>wsplugin6.conf<br>file.                                                                                                                                                                                           |
|                               |                                                          | This<br>value<br>is<br>used<br>only<br>when<br>the<br>parameter<br>useQueueManagerDataInsteadOfConfigFile is<br>set<br>to<br>blank.<br>The<br>configuration<br>file<br>is<br>used<br>only<br>when<br>the<br>HTTP<br>proxy<br>servlet<br>is<br>running<br>on<br>the<br>same<br>server<br>as<br>the<br>integration<br>node,<br>and<br>it<br>has<br>access<br>to<br>the<br>file. |
|                               |                                                          | In Windows,<br>the<br>file<br>is<br>stored<br>in<br>C:<br>\install_dir\config\wsplugin.conf or<br>C:\Documents and Settings\All Users<br>\IBM\MQSI\components\NodeName\config<br>\wsplugin6.conf<br>where<br>NodeName<br>is<br>the<br>name<br>of<br>your<br>integration<br>node.                                                                                              |
|                               |                                                          | On Linux and UNIX,<br>the<br>file<br>is<br>stored<br>in<br>/var/<br>mqsi/config/wsplugin.conf or in /var/<br>mqsi/components/NodeName/config/<br>wsplugin6.conf<br>where<br>NodeName<br>is<br>the<br>name<br>of<br>your<br>integration<br>node.                                                                                                                               |
| useFastpathBindingsConnection | false                                                    | Specify<br>true or false.                                                                                                                                                                                                                                                                                                                                                     |
|                               |                                                          | Set<br>the<br>value<br>to<br>true<br>to<br>make<br>the<br>HTTP<br>proxy<br>servlet<br>connect<br>in<br>fastpath<br>mode<br>if<br>the<br>HTTP<br>proxy<br>servlet<br>is<br>using<br>a<br>local<br>queue<br>manager.                                                                                                                                                            |
| traceFileName                 |                                                          | Specify<br>the<br>full<br>path<br>of<br>the<br>trace<br>file.                                                                                                                                                                                                                                                                                                                 |
|                               |                                                          | If<br>this<br>parameter<br>is<br>not<br>specified<br>the<br>trace<br>is<br>sent<br>to<br>stdout.                                                                                                                                                                                                                                                                              |
| turnTraceOn                   | 0                                                        | Set<br>to<br>0, 1, or 2.                                                                                                                                                                                                                                                                                                                                                      |
|                               |                                                          | Set 0<br>for<br>no<br>trace,<br>1<br>for<br>normal<br>trace,<br>or<br>2<br>for<br>debug<br>trace.                                                                                                                                                                                                                                                                             |

<span id="page-164-0"></span>*Information options*

| Parameter<br>name      | Default<br>value | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|------------------------|------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| enableStatusPage       | false            | Set<br>to<br>true or false.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|                        |                  | Set<br>the<br>value<br>to<br>true,<br>to<br>make<br>the<br>page<br>accessible<br>at http://HostName:Port/ContextRoot/<br>messagebroker/httpproxy/statuspage<br>where<br>HostName<br>is<br>the<br>name<br>of<br>your<br>servlet<br>container,<br>Port<br>is<br>the<br>port<br>for<br>your<br>servlet<br>container,<br>and<br>ContextRoot<br>is<br>the<br>context<br>root<br>you<br>have<br>set<br>for<br>your<br>HTTP<br>proxy<br>servlet.<br>For<br>more<br>information<br>about<br>the<br>context<br>root,<br>see<br>"Importance<br>of<br>the<br>context<br>root<br>when<br>you<br>configure<br>the<br>HTTP<br>proxy<br>servlet"<br>on<br>page<br>147. |
| enableInfoHeadersfalse |                  | Set<br>to<br>true or false.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|                        |                  | Set<br>the<br>value<br>to<br>true<br>to<br>make<br>the<br>HTTP<br>proxy<br>servlet<br>add<br>extra<br>headers<br>in<br>the<br>response<br>message.<br>These<br>headers<br>are:                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
|                        |                  | •<br>X-WMB-Broker-Name                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|                        |                  | •<br>X-WMB-QM-Name                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
|                        |                  | •<br>X-WMB-MQ-URL-CorrelId                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
|                        |                  | The<br>headers<br>also<br>contain<br>details<br>of<br>the<br>configuration<br>that<br>is<br>used<br>for<br>the<br>response<br>message.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |

<span id="page-164-1"></span>*ReplyToQ and QMgr options*

| Parameter<br>name           | Default<br>value                     | Description                                                                                                                                                                                                                                                                                                                               |
|-----------------------------|--------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| useClusterMode              | false                                | Set<br>to<br>true or false.                                                                                                                                                                                                                                                                                                               |
|                             |                                      | Set<br>to<br>true<br>if<br>the<br>HTTP<br>proxy<br>servlet<br>is<br>required<br>to<br>put<br>reply-to<br>queue<br>and<br>queue<br>manager<br>information<br>in<br>the<br>MQMD<br>of<br>sent<br>messages<br>to<br>enable<br>the<br>integration<br>node<br>to<br>respond<br>to<br>the<br>correct<br>queue<br>manager<br>in<br>a<br>cluster. |
| clusterModeQueueManagerName | SOME_OTHER_<br>QUEUE_MANAGER         | Set<br>to<br>the<br>queue<br>manager<br>name<br>for<br>initial<br>MQCONN<br>and<br>ReplyToQMgr.                                                                                                                                                                                                                                           |
|                             | clusterModeReplyToQOUR.REPLYTO.QUEUE | Set<br>to<br>the<br>reply<br>queue<br>name<br>on<br>which<br>to<br>listen.                                                                                                                                                                                                                                                                |

<span id="page-164-2"></span>*SSL connection options*

| Parameter<br>name      | Default<br>value | Description                                                                                                                                                                                                                                                                                                                                                      |
|------------------------|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| useSecuredChannelfalse |                  | Set<br>to<br>true or false.                                                                                                                                                                                                                                                                                                                                      |
|                        |                  | Set<br>to<br>true<br>if<br>SSL<br>is<br>configured<br>on<br>the<br>MQ<br>channel.<br>If<br>set<br>to<br>true,<br>the<br>proxy<br>servlet<br>attempts<br>to<br>establish<br>a<br>secured<br>connection<br>to<br>the<br>MQ<br>channel<br>by<br>using<br>the keyStore, keyStorePassword, trustStore,<br>trustStorePassword, and cipherSuite<br>parameter<br>values. |

| Parameter<br>name          | Default<br>value | Description                                                                                                                                   |
|----------------------------|------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| keyStore                   |                  | Set<br>to<br>the<br>full<br>path<br>of<br>the<br>keystore<br>file.                                                                            |
|                            |                  | The<br>fully<br>qualified<br>path<br>to<br>the<br>keystore<br>file,<br>which<br>is<br>of<br>type<br>"JKS".                                    |
|                            |                  | For<br>example,<br>in<br>Windows: C:\\Program Files\<br>\IBM\\MQSI\\keystore.jks                                                              |
|                            |                  | On Linux and UNIX: /var/mqsi/keystore.jks                                                                                                     |
| keyStorePassword           | changeit         | Set<br>to<br>the<br>password<br>of<br>the<br>keystore<br>file.                                                                                |
| trustStore                 |                  | Set<br>to<br>the<br>full<br>path<br>of<br>the<br>truststore<br>file.                                                                          |
|                            |                  | The<br>fully<br>qualified<br>path<br>to<br>the<br>truststore<br>file,<br>which<br>is<br>of<br>type<br>"JKS".                                  |
|                            |                  | For<br>example,<br>on<br>Windows: C:\\Program Files\<br>\IBM\\MQSI\\truststore.jks                                                            |
|                            |                  | On Linux and UNIX: /var/mqsi/truststore.jks                                                                                                   |
|                            |                  | This<br>field<br>is<br>mandatory<br>if<br>useSecuredChannel is set<br>to<br>true.                                                             |
| trustStorePasswordchangeit |                  | Set<br>to<br>the<br>password<br>of<br>the<br>truststore<br>file.                                                                              |
| cipherSuite                |                  | Set<br>to<br>the<br>encryption<br>type<br>that<br>is<br>configured<br>in<br>the<br>MQ<br>channel.<br>For<br>example:<br>SSL_RSA_WITH_NULL_MD5 |
|                            |                  | This<br>field<br>is<br>mandatory<br>if<br>useSecuredChannel is set<br>to<br>true.                                                             |

#### <span id="page-165-0"></span>*MQ connection options*

| Parameter<br>name           | Default<br>value   | Description                                                                                                                                                                                                                                                                                                                                                                 |
|-----------------------------|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| useClientMode               | false              | Set<br>to<br>true or false.                                                                                                                                                                                                                                                                                                                                                 |
|                             |                    | Set<br>the<br>value<br>to<br>true<br>to<br>use<br>the<br>IBM<br>MQ<br>client<br>or<br>set<br>the<br>value<br>to<br>false<br>to<br>use<br>the<br>bindings<br>connection.<br>Normally,<br>useQueueManagerDataInsteadOfConfigFile<br>would<br>also<br>be<br>set<br>to<br>the<br>integration<br>node<br>queue<br>manager<br>if<br>this<br>parameter<br>is<br>set<br>to<br>true. |
| clientModeHostnamelocalhost |                    | Set<br>to<br>the<br>host<br>name<br>or<br>the<br>IP<br>address<br>for<br>the<br>queue<br>manager.                                                                                                                                                                                                                                                                           |
| clientModeChannelName       | SYSTEM.DEF.SVRCONN | Set<br>to<br>the<br>IBM MQ<br>SVRCONN<br>channel<br>name                                                                                                                                                                                                                                                                                                                    |
| clientModePortNumber        | 1414               | Set<br>to<br>the<br>port<br>number<br>of<br>the<br>IBM MQ<br>listener.                                                                                                                                                                                                                                                                                                      |

| Parameter<br>name           | Default<br>value                       | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
|-----------------------------|----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| clientModeConnectRetryCount | 1                                      | Specify<br>the<br>number<br>of<br>times<br>to<br>retry<br>the<br>IBM MQ<br>connect<br>call.                                                                                                                                                                                                                                                                                                                                                                                                                               |
|                             |                                        | Use<br>this<br>parameter<br>in<br>cases<br>where<br>a<br>network<br>dispatcher<br>or<br>load<br>balancer<br>is<br>used<br>to<br>distribute<br>work<br>to<br>a<br>set<br>of<br>queue<br>managers<br>and<br>one<br>of<br>the<br>queue<br>managers<br>fails.<br>A<br>new<br>connect<br>call<br>might<br>fail<br>the<br>first<br>time,<br>but<br>succeed<br>the<br>second<br>time.<br>The<br>retry<br>count<br>must<br>be<br>set<br>to<br>a<br>high<br>number<br>to<br>provide<br>the<br>greatest<br>chance<br>of<br>success. |
|                             | useQueueManagerDataInsteadOfConfigFile | Set<br>to<br>the<br>queue<br>manager<br>name,<br>*<br>(remote<br>proxy),<br>or<br>leave<br>blank<br>(local<br>proxy).                                                                                                                                                                                                                                                                                                                                                                                                     |
|                             |                                        | Set<br>this<br>value<br>to<br>the<br>queue<br>manager<br>name<br>to<br>make<br>the<br>HTTP<br>proxy<br>servlet<br>retrieve<br>web<br>address<br>data<br>from<br>a<br>queue,<br>and<br>avoid<br>the<br>need<br>for<br>a<br>configuration<br>file<br>to<br>be<br>accessible<br>by<br>the<br>HTTP<br>proxy<br>servlet.                                                                                                                                                                                                       |
| sleepBeforeGet              | 0                                      | Set<br>to<br>the<br>time<br>(in<br>seconds)<br>to<br>wait<br>before<br>the<br>HTTP<br>proxy<br>servlet<br>issues<br>an<br>MQGET<br>call<br>for<br>a<br>response<br>message<br>from<br>the<br>integration<br>node.                                                                                                                                                                                                                                                                                                         |
| disconnectBeforeSleep       | true                                   | Set<br>to<br>true or false.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
|                             |                                        | Set<br>the<br>value<br>to<br>true<br>to<br>release<br>the<br>IBM MQ<br>handle<br>while<br>sleeping<br>and<br>minimize<br>the<br>number<br>of<br>simultaneous<br>IBM MQ<br>connections.                                                                                                                                                                                                                                                                                                                                    |
| reconnectActiveLinksAge     | -1                                     | Set<br>to<br>a<br>time<br>(in<br>seconds),<br>0, or -1                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|                             |                                        | Set<br>the<br>value<br>to<br>a<br>number<br>greater<br>than<br>zero<br>to<br>force<br>IBM MQ<br>connections<br>to<br>be<br>disconnected<br>and<br>reconnected<br>if<br>they<br>have<br>been<br>inactive,<br>because<br>of<br>low<br>traffic<br>volumes,<br>for<br>more<br>than<br>the<br>specified<br>number<br>of<br>seconds.                                                                                                                                                                                            |
|                             |                                        | Set<br>the<br>value<br>to<br>-1<br>to<br>prevent<br>any<br>reconnection.                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|                             |                                        | Set<br>the<br>value<br>to<br>0<br>to<br>force<br>all<br>connections<br>to<br>be<br>used<br>only<br>one<br>time.                                                                                                                                                                                                                                                                                                                                                                                                           |
|                             |                                        | This<br>parameter<br>is<br>useful<br>if<br>the<br>connection<br>to<br>IBM MQ<br>goes<br>through<br>a<br>firewall<br>that<br>closes<br>connections<br>after<br>a<br>period<br>of<br>inactivity.                                                                                                                                                                                                                                                                                                                            |
|                             |                                        | Set<br>the<br>value<br>to<br>a<br>value<br>less<br>than<br>the<br>firewall<br>timeout<br>to<br>prevent<br>clients<br>from<br>receiving<br>IBM MQ 2009<br>(connection<br>broken)<br>error<br>code<br>responses.                                                                                                                                                                                                                                                                                                            |

| Parameter<br>name                  | Default<br>value | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
|------------------------------------|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| testConnectionBeforeReuse<br>false |                  | Set<br>to<br>true or false.                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
|                                    |                  | Set<br>the<br>value<br>to<br>true,<br>to<br>make<br>the<br>HTTP<br>proxy<br>servlet<br>attempt<br>an<br>MQINQ<br>before<br>it<br>does<br>the<br>MQPUT<br>of<br>the<br>HTTP<br>data<br>message.<br>All<br>problems<br>with<br>a<br>cached<br>IBM<br>MQ<br>client<br>connection<br>are<br>detected<br>at<br>that<br>point,<br>and<br>a<br>new<br>connection<br>is<br>established<br>for<br>the<br>MQPUT<br>of<br>the<br>actual<br>data<br>(and<br>MQGET<br>of<br>the<br>response). |
|                                    |                  | This<br>parameter<br>causes<br>significant<br>extra<br>network<br>traffic,<br>and<br>must<br>be<br>used<br>only<br>if<br>there<br>are<br>problems<br>with<br>dropped<br>connections,<br>which<br>are<br>usually<br>seen<br>as<br>IBM MQ<br>2009<br>errors,<br>indicating<br>that<br>the<br>connection<br>is<br>broken.                                                                                                                                                           |
| maximumConnectionAge               | -1               | Set<br>to<br>a<br>time<br>(in<br>seconds),<br>0, or -1                                                                                                                                                                                                                                                                                                                                                                                                                           |
|                                    |                  | Set<br>the<br>value<br>to<br>a<br>number<br>greater<br>than<br>zero<br>to<br>disconnect<br>and<br>reconnect<br>IBM MQ<br>connections<br>if<br>they<br>are<br>older<br>than<br>the<br>specified<br>number<br>of<br>seconds.                                                                                                                                                                                                                                                       |
|                                    |                  | Set<br>the<br>value<br>to<br>to<br>prevents<br>any<br>reconnections.<br>-1                                                                                                                                                                                                                                                                                                                                                                                                       |
|                                    |                  | Set<br>the<br>value<br>to<br>0<br>to<br>use<br>all<br>connections<br>only<br>one<br>time.                                                                                                                                                                                                                                                                                                                                                                                        |
|                                    |                  | This<br>parameter<br>is<br>of<br>most<br>use<br>if<br>the<br>frequent<br>changes<br>to<br>the<br>IBM MQ<br>connection<br>parameters<br>are<br>expected<br>due<br>to<br>redeployment<br>of<br>the<br>IBM App Connect<br>Enterprise<br>flows,<br>and<br>you<br>require<br>the<br>HTTP<br>proxy<br>servlet<br>to<br>reflect<br>these<br>changes<br>within<br>the<br>specified<br>number<br>of<br>seconds.                                                                           |

<span id="page-167-0"></span>*Setting up the JNDI interface for the proxy servlet*

The JNDI interface for the proxy servlet requires a one time setup of the WebSphere Application Server full profile.

# **About this task**

The proxy servlet initialization parameters must be configured for the integration node environment that the proxy servlet is connecting to each time the proxy servlet is deployed to the servlet container. It is now possible to configure the web.xml parameters only once through the JNDI in WebSphere Application Server, regardless of how many future deployments there might be of the proxy servlet. Because the JNDI configuration parameters take precedence over the initialization parameters in the web.xml file, using this method means that you need to set up at the application server side only once for any future deployments of the proxy servlet.

These setup tasks must all be completed in the WebSphere Application Server administrative console.

*Creating a resource environment provider*

# **About this task**

Configure a resource environment provider, which encapsulates the referenceables that convert resource environment entry data into resource objects. These resource objects can then be accessed by applications.

1. Select **Resources** > **Resource Environment** > **Resource Environment Providers**.

The **Resource environment providers** wizard opens.

2. Click **New**.

The **Configuration** panel opens so that you can configure a new resource environment provider.

3. Type a name for the resource environment provider in the **Name** filed. For example, MyResourceEnvironmentProvider. It is recommended that you enter a meaningful description in the **Description** field, but it is not required. Click **OK** to continue and then save the changes.

# **Results**

The new resource environment provider is listed in the wizard.

*Creating a referenceable object*

# **About this task**

Configure a new referenceable, which specifies the factory class that converts data in the Java Naming and Directory Interface (JNDI) name space into an object that represents your resource to WebSphere Application Server.

# **Procedure**

1. Select **Resources** > **Resource Environment** > **Resource Environment Providers**.

The **Resource environment providers** wizard opens.

- 2. From the **Resource environment providers** panel, select the provider that you created in the previous task: In this example, it is called *MyResourceEnvironmentProvider*.
- 3. Click **Referenceables**.

The **Referenceables** panel opens.

4. Click **New**.

The **Configuration** panel opens.

- 5. In the **Configuration** panel, type the following values:
	- a) In the **Factory class name** field, type: com.ibm.broker.httpproxy.MQResourceConnectionFactory
	- b) In the **Class name** field, type: com.ibm.broker.httpproxy.MQResourceConnection
- 6. Click **OK** and save the changes.

*Creating resource environment entries*

# **About this task**

Configure resource environment entries, which are objects that contain information about a resource, and represent it in the JNDI name space.

# **Procedure**

1. Select **Resources** > **Resource Environment** > **Resource Environment Providers** > *MyResourceEnvironmentProvider*.

The **Resource environment providers** wizard opens at the configuration panel for your provider.

- 2. Click **Resource environment entries**.
	- The **Resource environment entries** panel opens.
- 3. Click **New**.

The **Configuration** panel opens.

- 4. In the **Configuration** panel, type your values. In this example, the values are:
	- a) In the **Name** field, type for example: MQResourceReference
	- b) In the **JNDI name** field, type for example: proxyservlet/reference/MQResourceReference

This JNDI name is used during application deployment resource mapping.

- c) In the **Referenceables** drop-down list, ensure that com.ibm.broker.httpproxy.MQResourceConnectionFactory is selected.
- 5. Click **OK** and save the changes.

*Creating custom properties or define the parameters to be configured*

# **About this task**

Specify custom properties that your enterprise information system (IES) requires for the resource providers and resource factories that you configure. For example, most database vendors require extra custom properties for data sources that access the database.

# **Procedure**

.

1. Select **Resources** > **Resource Environment** > **Resource Environment Providers** > *MyResourceEnvironmentProvider* > **ResourceEnvironment Entries** > *MQResourceReference*. where *MyResourceEnvironmentProvider* and *MQResourceReference* are your own specified values.

The **Resource environment providers** wizard opens at the configuration panel for your entry.

2. Click **Custom properties**.

The **Configuration** panel opens.

- 3. Click **New**.
- 4. In the **Configuration** panel, you must type your values for all the resources that are administered through the administrative console. For example: The integration node name, the configuration file path, the client mode channel name, and the client mode port number. For each resource, you must provide values for **Name**, **Value**, **Description**, and **Type**. The following example is for the integration node name:

| Option      | Description                                                                                                                                        |
|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| Name        | This<br>field<br>refers<br>to<br>the<br>value<br>in<br>the<br>"<param<br>name> </param-name>" tag in the web.xml.<br>For<br>example:<br>brokerName |
| Value       | This<br>field<br>refers<br>to<br>the<br>value<br>in<br>the<br>"<param<br>value> </param-value>" tag in the web.xml.<br>For<br>example:<br>RRB      |
| Description | Optional.<br>It<br>is<br>recommended<br>that<br>you<br>provide<br>a<br>meaningful<br>description.                                                  |
| Type        | Specify<br>the<br>type.<br>For<br>example:<br>java.lang.String                                                                                     |

- 5. Click **OK** to save the configuration.
- 6. Click **New** to create a new configuration for the remaining resources.

### **Results**

You have a list of configured resources that is similar to the following table, but with the values that you specified:

| Name          | Value | Description              |       | Required |
|---------------|-------|--------------------------|-------|----------|
| brokerNamRRBe |       | Integration<br>node name | false |          |

| Name          | Value                                                                                                                                               | Description                      | Required |
|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------|----------|
|               | configFilePCa:\t\hDocuments<br>and<br>Settings\\All<br>Users.WINDOWS\<br>\Application Data\\IBM\\MQSI\\components\\RRB\<br>\config\soapplugin6.conf | Configuration<br>file<br>path    | false    |
|               | clientModeChannelName<br>SYSTEM.DEF.SVR.CONN                                                                                                        | Client mode channel name         | false    |
| clientMod2908 | ePortNumber                                                                                                                                         | Client<br>mode<br>port<br>number | false    |

The WebSphere Application Server wizard does not provide an option to specify the **Required** attribute and so the default value is set to false. This attribute can be ignored.

# **What to do next**

After you complete these tasks, you must deploy the proxyservlet.war file. During the deployment, you must provide the JNDI reference name for the **Resource Environment** reference that is defined in the web.xml file. For example: proxyservlet/reference/MQResourceReference.

After the deployment, proxyservlet gives precedence to the values configures in the Resource Environment Entries. If there is an environment change, the values must be modified in the custom properties of the Resource Environment Entries. After you modify a value, restart the Proxyservlet application in WebSphere Application Server for the new values to take effect.

# <span id="page-170-0"></span>*Deploying the HTTP proxy servlet on a servlet container*

Load and install the HTTP proxy servlet file on a servlet container, such as Apache Tomcat, WebSphere Application Server Liberty Profile, or an application server such as WebSphere Application Server.

# **Before you begin**

Before you deploy the HTTP proxy servlet, you must complete the following tasks:

- Enable the integration node listener for each integration server where message flows with SOAP nodes are deployed. See "HTTP [listeners"](#page-806-0) on page 795 and ["Switching](#page-809-0) from embedded listeners to an [integration](#page-809-0) node listener" on page 798.
- ["Configuring](#page-160-0) the HTTP proxy servlet" on page 149

# **About this task**

#### **Supported operating systems**

This documentation describes the installation on Windows, but the HTTP proxy servlet can be installed on any operating system that is supported by the servlet container.

#### **Prerequisite components**

In addition to IBM App Connect Enterprise, the HTTP proxy servlet requires the following components:

- A supported version of IBM MQ. For the latest details of all supported levels of hardware and software, see the IBM App Connect Enterprise system [requirements](https://www.ibm.com/support/pages/node/6456781) website.
- A servlet container, such as WebSphere Application Server Liberty Profile or Apache Tomcat, or an application server, such as WebSphere Application Server.

The following topics describe how to deploy the HTTP proxy servlet onto WebSphere Application Server Liberty Profile, Apache Tomcat, and WebSphere Application Server; however, the process is similar for other servlet containers or web servers:

- "Deploying the HTTP proxy servlet on [WebSphere](#page-171-0) Application Server Liberty Profile" on page 160
- ["Deploying](#page-172-0) the HTTP proxy servlet on Apache Tomcat" on page 161
- "Deploying the HTTP proxy servlet on [WebSphere](#page-174-0) Application Server" on page 163

# **Results**

You have deployed the HTTP proxy servlet on a servlet container or web server

# **What to do next**

Test the HTTP proxy servlet. For information about how to complete this task, see ["Testing](#page-175-0) the HTTP proxy [servlet"](#page-175-0) on page 164.

<span id="page-171-0"></span>*Deploying the HTTP proxy servlet on WebSphere Application Server Liberty Profile* Load and install the HTTP proxy servlet file on WebSphere Application Server Liberty Profile.

# **Before you begin**

Before you deploy the HTTP proxy servlet, you must complete the following tasks:

- ["Configuring](#page-160-0) the HTTP proxy servlet" on page 149
- [Enabling the integration](#page-809-0) node listener for SOAP nodes

# **About this task**

Install and customize a WebSphere Application Server Liberty Profile (Liberty) server, and then deploy the HTTP proxy servlet by completing the following steps. The instructions assume that IBM App Connect Enterprise is installed and running on the same machine as the Liberty server.

# **Procedure**

To deploy the HTTP proxy servlet on the Liberty server, complete the following steps:

- 1. Follow the instructions on the [WebSphere](https://developer.ibm.com/wasdev/downloads/#asset/runtimes-wlp-webProfile8) Application Server Liberty Profile download page to download and install a Liberty server.
- 2. Create the following sub directory in your Liberty server installation: *Liberty\_installation\_path*\wlp\usr\shared\resources\wmq.
- 3. Copy the following IBM MQ JAR files from *WebSphere\_MQ\_installation\_path*\Java\lib to *Liberty\_installation\_path*\wlp\usr\shared\resources\wmq:
	- com.ibm.mq.commonservices.jar
	- com.ibm.mq.headers.jar
	- com.ibm.mq.jar
	- com.ibm.mq.jmqi.jar
	- com.ibm.mq.pcf.jar
	- connector.jar

The HTTP proxy servlet uses IBM MQ to communicate with IBM App Connect Enterprise.

- 4. Copy the HTTP proxy servlet .war file that you exported from IBM App Connect Enterprise (for example, myproxyservlet.war) to *Liberty\_installation\_path*\wlp\usr\shared\apps.
- 5. In the Eclipse workspace for the Liberty server, click the **Servers** tab and open the server.xml file by double-clicking the **Server Configuration** entry.
- 6. Add the following lines to server.xml to define the shared library that contains the IBM MQ .jar files:

```
<library id="wmq" name="wmq">
 <fileset dir="${shared.resource.dir}/wmq" includes="*.jar"/>
</library>
```
7. Add the following lines to server.xml to set the context root for the HTTP proxy servlet and link the HTTP proxy servlet with the IBM MQ shared library. For information about the context root, see ["Importance](#page-158-0) of the context root when you configure the HTTP proxy servlet" on page 147.

```
<application id="proxyservlet" location="servlet_file_name.war"
 name="proxyservlet" type="war" context-root="context_root">
 <classloader privateLibraryRef="wmq"/> 
</application>
```
where:

#### *servlet\_file\_name*

Specifies the name of the HTTP proxy servlet file that you exported from IBM App Connect Enterprise.

#### *context\_root*

Specifies the context root you want to assign to the HTTP proxy servlet.

**Note:** If you want the HTTP proxy servlet to use an empty context root set context-root="/".

- 8. Save and close server.xml, and start the Liberty server.
- 9. To test if the HTTP proxy servlet is active, enter the following URL in a web browser:

http://*host\_name*:*port*/*context\_root*

where:

#### *host\_name*

Specifies the host name of your Liberty server.

*port*

Specifies the port number of your Liberty server.

#### *context\_root*

Specifies the context root that you assigned to the HTTP proxy servlet.

For example: http://localhost:9080/.

If the HTTP proxy servlet can reach the integration node, then you should get an HTTP Status 404 response with the following error message:

URI / does not map to any message flow in integration node *integration\_node*

where *integration\_node* is the name of your integration node.

# **Results**

The HTTP proxy servlet is deployed on the WebSphere Application Server Liberty Profile server.

# **What to do next**

The HTTP proxy servlet is now ready to be tested with an integration node that receives HTTP (not HTTPS) requests and passes them to a message flow. For information about how to complete this task, see ["Testing](#page-175-0) the HTTP proxy servlet" on page 164.

<span id="page-172-0"></span>*Deploying the HTTP proxy servlet on Apache Tomcat* Load and install the HTTP proxy servlet file on Apache Tomcat.

# **Before you begin**

Before you deploy the HTTP proxy servlet, you must complete the following tasks:

- ["Configuring](#page-160-0) the HTTP proxy servlet" on page 149
- [Enabling the integration](#page-809-0) node listener for SOAP nodes

Install and customize Apache Tomcat, and then deploy the HTTP proxy servlet by completing the following steps. The instructions assume that IBM App Connect Enterprise is installed and running on the same machine as Apache Tomcat.

# **Procedure**

- 1. Download Apache Tomcat from the Apache Tomcat 9 [download](http://tomcat.apache.org/download-90.cgi) page.
- 2. Run the Apache Tomcat installer and follow the instructions to complete the installation.

**Note:** When prompted for the path to a Java virtual machine (JVM) you can use the JVM that is deployed with IBM App Connect Enterprise, for example C:\Program Files\IBM\ACE \12.0.*n*.0\common\jdk\jre.

3. Find the file catalina.properties.

This can be found at the following location:

*Tomcat\_installation\_path*/conf/catalina.properties

where *Tomcat\_installation\_path* is the name of your Apache Tomcat installation directory.

4. Edit catalina.properties and locate the following line:

shared.loader=

5. Edit the line so that it includes the following text:

shared.loader=\${catalina.home}/shared/lib,\${catalina.home}/shared/lib/\*.jar

- 6. Create the directory *Tomcat\_installation\_path*/shared/lib.
- 7. Copy the following IBM MQ JAR files from *WebSphere\_MQ\_installation\_path*\Java\lib to *Tomcat\_installation\_path*\shared\lib:
	- com.ibm.mq.commonservices.jar
	- com.ibm.mq.headers.jar
	- com.ibm.mq.jar
	- com.ibm.mq.jmqi.jar
	- com.ibm.mq.pcf.jar
	- connector.jar

The HTTP proxy servlet uses IBM MQ to communicate with IBM App Connect Enterprise.

- 8. Start the Apache Tomcat Windows service.
- 9. Open a web browser and enter the web address http://localhost:*port* where *port* is the HTTP port number you specified in the Apache Tomcat installation.

The default value for the port is 8080.

The Apache Tomcat home page is displayed.

- 10. Click **Tomcat Manager** and enter the admin user ID and password.
- 11. Scroll down to the section **WAR file to deploy** and click **Browse**.
- 12. Navigate to the HTTP proxy servlet file that you exported from IBM App Connect Enterprise. For example, myproxyservlet.war.

**Note:** By default in Apache Tomcat, the context root that is used by the HTTP proxy servlet is the same as the .war file name. You can rename the .war file before you deploy the HTTP proxy servlet in order to assign a different context root to the HTTP proxy servlet. For information about the context root, see ["Importance](#page-158-0) of the context root when you configure the HTTP proxy servlet" on page 147. If you want the HTTP proxy servlet to use an empty context root (/), then you must rename the .war file to ROOT.war and uninstall the current default web application (the Tomcat Welcome page).

13. Click **Deploy**.

14. To test if the HTTP proxy servlet is active, enter the following URL in a web browser:

```
http://host_name:port/context_root
```
where:

#### *host\_name*

Specifies the host name of your Apache Tomcat server.

*port*

Specifies the port number of your Apache Tomcat server.

#### *context\_root*

Specifies the context root that you assigned to the HTTP proxy servlet.

For example: http://localhost:8080/.

If the HTTP proxy servlet can reach the integration node, you should get an HTTP Status 404 response with the following error message:

URI / does not map to any message flow in integration node *integration\_node*

where *integration\_node* is the name of your integration node.

# **Results**

The proxy servlet is deployed on your Apache Tomcat server.

# **What to do next**

The HTTP proxy servlet is now ready to be tested with an integration node that receives HTTP (not HTTPS) requests and passes them to a message flow. For information about how to complete this task, see ["Testing](#page-175-0) the HTTP proxy servlet" on page 164.

<span id="page-174-0"></span>*Deploying the HTTP proxy servlet on WebSphere Application Server* Load and install the HTTP proxy servlet file on WebSphere Application Server.

# **Before you begin**

Before you deploy the HTTP proxy servlet, you must complete the following tasks:

- Configure the HTTP proxy servlet, as described in ["Configuring](#page-160-0) the HTTP proxy servlet" on page 149
- Enable the integration node listener, as described in Enabling the [integration](#page-809-0) node listener for SOAP [nodes](#page-809-0)
- Identify or install a WebSphere Application Server installation that can host the HTTP proxy servlet.

# **Procedure**

To deploy the HTTP proxy servlet on WebSphere Application Server, complete the following steps:

1. Deploy the HTTP proxy servlet file that you exported from IBM App Connect Enterprise, by following the instructions for deploying a web application in the [WebSphere](http://www.ibm.com/support/knowledgecenter/SSEQTP_8.5.5/as_ditamaps/was855_welcome_base_dist_iseries.html) Application Server Version 8.5 product [documentation](http://www.ibm.com/support/knowledgecenter/SSEQTP_8.5.5/as_ditamaps/was855_welcome_base_dist_iseries.html) online.

Ensure that you select the correct context root for your HTTP proxy servlet, as described in ["Importance](#page-158-0) of the context root when you configure the HTTP proxy servlet" on page 147.

2. To test if the HTTP proxy servlet is active, enter the following URL in a web browser:

```
http://host_name:port/context_root
```
where:

#### *host\_name*

Specifies the host name of your WebSphere Application Server

*port*

Specifies the port number of your WebSphere Application Server

#### *context\_root*

Specifies the context root that you assigned to the HTTP proxy servlet

For example: http://localhost:9080/.

If the HTTP proxy servlet can reach the integration node, you will see an HTTP Status 404 response with the following error message:

URI / does not map to any message flow in integration node *integration\_node*

where *integration\_node* is the name of your integration node.

# **Results**

The HTTP proxy servlet is deployed on WebSphere Application Server.

# **What to do next**

The HTTP proxy servlet is now ready to be tested with an integration node that receives HTTP (not HTTPS) requests and passes them to a message flow. For information about how to complete this task, see ["Testing](#page-175-0) the HTTP proxy servlet" on page 164.

# <span id="page-175-0"></span>*Testing the HTTP proxy servlet*

Test the HTTP proxy servlet with an integration node that receives HTTP requests and passes them to a message flow.

# **Before you begin**

To test the HTTP proxy servlet, use an existing web services client application or write your own SSL test client application by using Java.

Before you test the HTTP proxy servlet, you must have completed the following tasks:

- ["Configuring](#page-160-0) the HTTP proxy servlet" on page 149
- Enabling the [integration](#page-809-0) node listener for SOAP nodes for the proxy servlet to access
- ["Deploying](#page-170-0) the HTTP proxy servlet on a servlet container" on page 159

# **Procedure**

To test the HTTP proxy servlet, complete the following steps:

- 1. Install a client application that can send HTTP or SSL (HTTPS) requests. For example,:
	- An open source tool available from the OpenSSL [downloads](http://www.openssl.org/) website that can be used to send HTTPS requests to the servlet container.
	- An integration node message flow that has an HTTPRequest or SOAPRequest node, which can generate and send HTTP requests to an HTTP listener.
	- A web browser, by using web pages or Java Server Pages (JSP), that can send HTTP POST requests. Most web browsers support HTTP and HTTPS.
	- A client application that sends requests by using HTTP, HTTPS, or both HHTP and HTTPS.

2. Configure a message flow with HTTP and SOAP input and reply nodes. The HTTPInput and SOAPInput nodes must be configured with a URL that matches the context root of the HTTP proxy servlet; for more information, see ["Importance](#page-158-0) of the context root when you configure the HTTP proxy servlet" on [page](#page-158-0) 147.

The message flow receives the messages from the HTTP proxy servlet. If an HTTP or SOAP reply node is configured, responses are sent back to the HTTP proxy servlet.

# **Results**

You have tested the HTTP proxy servlet.

# <span id="page-176-0"></span>**Deleting an integration node**

Delete an integration node by either using the command line on the system where IBM App Connect Enterprise is installed, or use the IBM App Connect Enterprise Toolkit.

# **Before you begin**

Check that your user ID has the correct authorizations to delete the integration node; for details, see Security requirements for administrative tasks.

On Windows, Linux, and UNIX systems, you must set up your command-line environment before you delete an integration node, by running the product profile or console; see "Setting up a [command](#page-75-1) [environment"](#page-75-1) on page 64.

# **About this task**

On Windows, Linux, and UNIX systems, you can delete an integration node by using the IBM App Connect Enterprise Toolkit.

You cannot delete a remote integration node by using the IBM App Connect Enterprise Toolkit, but you can remove the connection to the remote integration node from your workspace. To remove the connection to a remote integration node in the IBM App Connect Enterprise Toolkit, right-click the integration node in the Integration Explorer view, and click **Remove Connection**.

You can delete an integration node in the following ways:

- "Deleting an [integration](#page-176-1) node by using the command line" on page 165
- "Deleting an [integration](#page-177-2) node by using the IBM App Connect Enterprise Toolkit" on page 166.

# <span id="page-176-1"></span>**Deleting an integration node by using the command line**

# **Procedure**

- 1. Stop the integration node by using the **mqsistop** command.
- 2. Delete the integration node by doing one of the following, dependent on your operating system:
	- Enter the following command to delete the integration node:

#### **mqsideletebroker** INODE

where INODE is the integration node name.

- 3. If you created integration server profiles for this integration node, delete these profiles if they are no longer required.
- 4. Any empty integration server shared-classes directories (under *workpath*/ config/*<my\_int\_node\_name>*/*<my\_int\_server\_label>*) are automatically deleted. Otherwise, if no longer required, it is left to the user to manually delete the directories and contents.

5. If the integration node level shared-classes directory (under *workpath*/ config/*<my\_int\_node\_name>*) is empty, it is automatically deleted. Otherwise, if no longer required, it is left to the user to manually delete the directory and contents.

# **Results**

On completion of this task:

- On Linux, and UNIX, the integration node definition is removed.
- Stopped and deleted the Windows service that runs the integration node.
- Removed any integration server profile scripts that are no longer needed.
- Removed any empty integration server shared-classes directories.
- Removed any empty integration node shared-classes directory.

# <span id="page-177-2"></span>**Deleting an integration node by using the IBM App Connect Enterprise Toolkit**

# **Procedure**

- 1. Open the IBM App Connect Enterprise Toolkit, and switch to the Integration Development perspective.
- 2. In the Integration Explorer view, right-click the integration node, and click **Delete**. If the integration node is a remote integration node, the connection to the integration node is removed from your workspace.
	- If the integration node is a local integration node, the **Delete Local Broker** wizard is displayed.
- 3. Click **Finish** to delete the integration node.

If the integration node is running, the wizard stops the integration node.

# **Results**

You have deleted the integration node.

# <span id="page-177-0"></span>**Configuring an integration node as an IBM MQ service**

Use these topics to make changes when your integration node is operating as an IBM MQ service.

# **About this task**

The topics in this section describe how to configure your system for high availability.

• "Starting and stopping an [integration](#page-177-1) node as an IBM MQ service" on page 166

# <span id="page-177-1"></span>**Starting and stopping an integration node as an IBM MQ service**

Configuring an integration node to start and stop as an IBM MQ service.

# **Before you begin**

Ensure that you make the mqm user ID a member of the mqbrkrs group. On Windows systems, you must restart your workstation for the change to take effect.

# **Procedure**

To configure an integration node to run as an IBM MQ service, complete the following steps.

1. Create an integration node to start as an IBM MQ service by using the **mqsicreatebroker** command with the **-d** parameter.

**Note:** You must be a member of the mqm group to run the **mqsicreatebroker** command with the  **d** parameter.

For example,

**mqsicreatebroker** MyBroker -q MyQMGR -d defined

where

#### **MyBroker**

Is the name of the integration node that you want to start and stop as an IBM MQ service.

#### **MyQMGR**

Is the name of the queue manager that is associated with the integration node.

<span id="page-178-1"></span>2. Optional: If you want to create an App Connect Enterprise vault to hold the credentials that are used by the integration node when secured resources are accessed, use the **mqsivault** command.

For example,

**mqsivault** MyBroker --create --vault-key 12345678

where

#### **MyBroker**

Is the name of the integration node that you want to start and stop as an IBM MQ service.

- 3. Optional: If you created an IBM App Connect Enterprise vault by running the **mqsivault** command at step "2" on [page](#page-178-1) 167, you must configure your environment by running one of the following steps:
	- a) Set the vault key as an environment variable. For example, on Windows:set MQSI\_VAULT\_KEY=12345678
	- b) Add the vault key to an .mqsivaultrc file and copy the file into the home directory of the user who starts the IBM MQ queue manager.

For more information about IBM App Connect Enterprise vaults and the .mqsivaultrc file, see command and command.

4. Stop the queue manager.

# **Results**

When you configure an integration node to start and stop as an IBM MQ service:

- The integration node starts and stops automatically when its associated queue manager starts and stops. For a multi-instance integration node, this action can occur during failover of the active queue manager.
- A multi-instance integration node cannot be started in standby mode when its IBM MQ service is defined as active.
- You can stop the integration node manually by using the **mqsistop** command, but the integration node does not restart until the queue manager is stopped and started again.
- On UNIX and Linux systems, the integration node environment is inherited from IBM MQ. Set any required environment variables (such as ODBCINI) by using a script in the work\_path/common/ profiles directory. For more information, see "Setting up a command [environment"](#page-75-1) on page 64.

# <span id="page-178-0"></span>**Configuring integration servers**

Create and configure the integration servers that you want to use on the operating system of your choice.

# **Before you begin**

Ensure that the following requirements are met:

- Your user ID has the correct authorizations to perform the task. The authorizations are defined in Security requirements for administrative tasks.
- You have initialized the command environment on distributed systems; see "Setting up a [command](#page-75-1) [environment"](#page-75-1) on page 64.

You can create an integration server by using the IBM App Connect Enterprise Toolkit, the web user interface, or App Connect Enterprise commands, and you can then configure it by modifying the server.conf.yaml file.

When you have created and configured your integration servers, you can administer them and their resources by using the web user interface, the command line, or programmatically by using the App Connect Enterprise REST API. For more information, see "Managing [integration](#page-260-1) servers" on page 249, "Managing resources by using the [administration](#page-345-0) REST API" on page 334, and ["Accessing](#page-100-0) the web user [interface"](#page-100-0) on page 89.

# **Procedure**

- 1. Create an integration server by following in the instructions in "Creating an [integration](#page-179-0) server" on page [168](#page-179-0).
- 2. Modify the integration server properties by following the instructions in ["Configuring](#page-183-0) an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172.

If you use any App Connect Enterprise commands that modify the integration server, an overrides directory is created under the working directory for the integration server. This overrides directory contains an additional server.conf.yaml configuration file, which includes property values that have been set by commands; for example, <work\_directory>/overrides/server.conf.yaml. The values of properties in this overrides/server.conf.yaml file override any values that you have set in the integration server's server.conf.yaml file (<work directory>/ server.conf.yaml).

- 3. Optional: Configure a default application for an integration server, by following the instructions in ["Configuring](#page-192-0) a default application for an integration server" on page 181.
- 4. Optional: If you want to delete an integration server, follow the instructions in "Deleting an [integration](#page-186-0) [server"](#page-186-0) on page 175.

# <span id="page-179-0"></span>**Creating an integration server**

You can create integration servers by using the IBM App Connect Enterprise Toolkit, the web user interface, or commands.

#### **About this task**

You must create an integration server before you can deploy integration solutions and related resources.

You can create one or more independent integration servers, each with their own identity, and deploy them either to containers in the cloud or in an on-premises environment. If you are planning to run App Connect Enterprise directly on a physical machine or virtual machine image, you are advised to define integration servers under an integration node, which will manage its associated integration servers.

For information about why you might want to create multiple integration servers, see Integration servers and integration nodes.

The mode in which IBM App Connect Enterprise is running can affect the number of integration servers that you can use; see ["Restrictions](#page-16-0) that apply in each operation mode" on page 5.

For an independent integration server, you create the server's work directory and then configure the server's properties, as described in "Creating an [integration](#page-180-0) server work directory by using the [mqsicreateworkdir](#page-180-0) command " on page 169.

You can also create and start a local independent integration server by using the IBM App Connect Enterprise Toolkit, as described in "Creating and starting a local, [independent](#page-181-0) integration server by using the [Toolkit"](#page-181-0) on page 170.

To create an integration server under an integration node, first start the integration node, and then use one of the following methods:

- "Creating an integration server that is managed by an [integration](#page-182-0) node, by using the Toolkit" on page [171](#page-182-0)
- "Creating an integration server that is managed by an [integration](#page-182-1) node, by using the web user interface" on [page](#page-182-1) 171
- "Creating an integration server that is managed by an [integration](#page-183-1) node, by using the [mqsicreateexecutiongroup](#page-183-1) command" on page 172

You can also use the IBM Integration API to create integration servers on all platforms; see ["Managing](#page-455-0) resources by using the IBM [Integration](#page-455-0) API" on page 444.

# <span id="page-180-0"></span>**Creating an integration server work directory by using the mqsicreateworkdir command**

To create a work directory to be used by an independent integration server, use the **mqsicreateworkdir** command.

# **Procedure**

- 1. Open a command window for your current installation.
- 2. Create a work directory for your independent integration server, by running the **mqsicreateworkdir** command, specifying the full path to the directory that you want to create. For example:

```
mqsicreateworkdir c:\myaceworkdir\myserver
```
This command creates the specified work directory, which contains a default configuration file called server.conf.yaml. This YAML file contains the default settings for your new integration server. The command also creates subdirectories, which will be used by the integration server when it is running. These include a log directory and a run directory. The log directory contains files of log messages, which can be used to review the status of your integration server. The run directory is where you can place your BAR files prior to starting your integration server, or while it is running. The resources from the BAR file are extracted and started by the integration server.

If you have a BAR file with resources that contain graphical data maps, XML schemas, or DFDL schemas, these resources can be compiled using the command, prior to starting the integration server. This precompilation reduces the time that it takes for the deployed application to start processing messages.

See the **mqsicreateworkdir** command for more information.

3. Configure your integration server by setting properties in the server.conf.yaml file, as described in "Configuring an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172.

# **Results**

The integration server is created and the updated server.conf.yaml configuration file is stored in integration server's subdirectory in the file system.

# **What to do next**

You can now start the integration server by running the command, as described in "Starting an [integration](#page-261-0) [server"](#page-261-0) on page 250.

You can deploy resources to your integration server, as described in Chapter 7, ["Deploying](#page-2474-0) integration [solutions,"](#page-2474-0) on page 2463.

# <span id="page-181-0"></span>**Creating and starting a local, independent integration server by using the Toolkit**

You can use the IBM App Connect Enterprise Toolkit to create and start a local, independent integration server.

# **About this task**

You can create and start a local, independent integration server by using a wizard in the IBM App Connect Enterprise Toolkit. The wizard starts a process on the operating system for the independent integration server. The Toolkit does not manage the process for an independent integration server in the same way that an integration node manages the integration servers that are associated with it. When you stop the Toolkit, any independent integration server processes that were started from the Toolkit are stopped. However, if the Toolkit stops unexpectedly, or if its Eclipse process is stopped, the independent integration server processes continue to run on your operating system, and you will need to use an operating system process management tool to stop them.

# **Procedure**

Create and start a local, independent integration server by completing the following steps:

- 1. In the Integration Explorer view, right-click **Integration servers** and then click **Create a local integration server**.
- 2. In the **Connection details** wizard, enter the following information:

### • **Name**

Enter the name of the local independent integration server that you want to create and start. When you run the wizard for the first time, the default name for the integration server is TEST\_SERVER. If you run the wizard again, the TEST\_SERVER will already exist so you must specify an alternative name for the new integration server.

# • **REST Administration Port**

Specify the port to be used for REST administration. By default, you can allow the wizard to find a port that is available to use. If you want to specify a different port, first ensure that it is not being used by another process, then deselect the checkbox and enter the required port number. The port that you specify cannot be used by the integration server if it is already in use by another process.

# • **HTTP Port**

Specify the port that is used by the HTTPConnector resource manager when an HTTP-based message flow is deployed as part of an application. By default, you can allow the wizard to find a port that is available to use. If you want to specify a different port, first ensure that it is not being used by another process, then deselect the checkbox and enter the required port number. The port is then used when the message flow is deployed. The wizard finds an available port when the integration server is started. If the message flow is deployed at a much later date, the port might no longer be available, in which case an error message is shown at deployment time to indicate that the HTTP listener could not be started for that port. If this happens, specify the correct port used by the HTTPConnector in the server.conf.yaml file in the overrides directory, and then stop and start the integration server.

#### • **JVM Debug Port**

Specify the port to be used for debugging a message flow. By default, you can allow the wizard find a port that is available to use. If you want to specify a different port, first ensure that it is not being used by another process, then deselect the checkbox and enter the required port number. This sets the **jvmDebugPort** property in the server.conf.yaml file for the JVM resource manager to use.

If you do not want to debug a message flow, you can disable the JVM debug port by deselecting the checkbox and entering the value 0 in the field.

• Click **Finish**.

A confirmation message shows that a configuration directory has been created in the workspace and that the integration server has been started using the details in the configuration directory. The configuration directory that is created in your workspace has the same name as the integration server that has been created and started. This is the same configuration directory that is created by the **mqsicreateworkdir** command. The configuration directory is shown under **Independent Resources** in your workspace. The wizard creates an override file for the server.conf.yaml that is used by the integration server. This override file contains the values of the ports that will be used by the integration server.

- 3. Optional: When you have created and started the integration server, you can deploy an application or library to it.
- 4. Optional: You can view the console.log file for the integration server. The location of the console.log file is under the main configuration directory.
- 5. Optional: You can stop the integration server by right-clicking it and then clicking **Stop**, which stops the integration server process. You can restart the integration server by right-clicking it and then clicking **Start** to start the integration server process.
- 6. Optional: You can remove the connection for the integration server when it has been stopped, but the configuration directory is not deleted from your workspace automatically; however, you can delete the directory manually.

If you have previously stopped the integration server and removed the connection for it, you can create it again and it will use the configuration directory in your workspace, if it exists. In this case, a message informs you that the existing configuration directory in your workspace will be used.

# <span id="page-182-0"></span>**Creating an integration server that is managed by an integration node, by using the Toolkit**

# **Procedure**

To create an integration server under an integration node, you can use the IBM App Connect Enterprise Toolkit:

- 1. Optional: If you are working with a remote integration node, connect to the integration node; see Connect to a remote [integration](#page-256-0) node.
- 2. Make sure that the integration node is running.
- 3. In the Integration Explorer view, right-click the integration node, and then select **New Integration Server**.
- 4. In the **New Integration Server** dialog, enter the integration server name.
- 5. Click **OK** to create the integration server.

# **Results**

The integration server is added to the selected integration node.

# <span id="page-182-1"></span>**Creating an integration server that is managed by an integration node, by using the web user interface**

# **Procedure**

To create an integration server under an integration node, you can use the web user interface:

- 1. Make sure that the integration node is running.
- 2. Start the web user interface, as described in ["Accessing](#page-100-0) the web user interface" on page 89.
- 3. Select the **Servers** tab, and then click **Create**.
- 4. In the **New Integration Server** dialog, enter the integration server name.
- 5. Click **OK** to add the integration server.
- 6. Optional: Configure your integration server by setting properties in the server.conf.yaml file, as described in "Configuring an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172.

# **Results**

The integration server is created.

# <span id="page-183-1"></span>**Creating an integration server that is managed by an integration node, by using the mqsicreateexecutiongroup command**

To create integration server under an integration node, you can use the **mqsicreateexecutiongroup** command.

# **Procedure**

- 1. If you are creating an integration server on Linux or Windows systems:
	- a) Open a command window for your current installation.
	- b) Enter the **mqsicreateexecutiongroup** command, and specify the parameters for the integration server that you want to create.
		- If the integration node is local, specify the integration node name. For example:

```
mqsicreateexecutiongroup INODE -e IServer_2
```
• If the integration node is remote, you can specify a configuration file. For example:

**mqsicreateexecutiongroup** -n INODE.broker -e IServer\_2

• If the integration node is remote, you can alternatively specify the connection parameters **-i** and **-p**. For example:

**mqsicreateexecutiongroup** -n INODE -e IServer\_2 -p 4414 -i *host*

See the **mqsicreateexecutiongroup** command description for more details about these options.

- 2. If you are creating an integration server on z/OS:
	- a) Configure the BIPCREG job to specify the properties for the integration server that you want to create.
	- b) Run the BIPCREG job.
- 3. Optional: Configure your integration server by setting properties in the server.conf.yaml file, as described in "Configuring an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172.

# **Results**

The integration server has been created under the specified integration node.

#### **What to do next**

Deploy resources to your integration server; see Chapter 7, ["Deploying](#page-2474-0) integration solutions," on page [2463](#page-2474-0).

# <span id="page-183-0"></span>**Configuring an integration server by modifying the server.conf.yaml file**

You can configure your IBM App Connect Enterprise integration server by modifying properties in a server.conf.yaml configuration file. The location of the server.conf.yaml file that you need to modify depends on whether you are configuring an independent integration server or an integration server that is managed by an integration node.

# **Before you begin**

Ensure that you set up your command environment, as described in "Setting up a command [environment"](#page-75-1) on [page](#page-75-1) 64.

# **About this task**

When you have created an integration server, you set properties in the server.conf.yaml file to configure the operation of the integration server and associated resources. For example, you can set a REST administration port and an HTTPS port, and you can configure the trace level, activity logging, JVM, and the reporting of statistics data for your integration server. You can also configure the integration server to record all messages that pass through a message flow, and then use these recorded messages to generate unit tests.

**For an independent integration server**, the server.conf.yaml configuration file is created for you automatically when you use the **mqsicreateworkdir** command to create an integration server work directory. The server.conf.yaml file is created in the root of the specified work directory: <work directory>/server.conf.yaml.

If you use any commands that modify the integration server, an overrides directory is created under the working directory for the integration server. This overrides directory contains an additional server.conf.yaml configuration file, which contains property values that are set by commands; for example, <work directory>/overrides/server.conf.yaml. The values of properties in this overrides/server.conf.yaml file override any values that you have set in the integration server's server.conf.yaml file (<work directory>/server.conf.yaml).

If a property has been set in the integration server's server.conf.yaml file, and also in the overrides directory (/overrides/server.conf.yaml), the property value that has been set in the overrides directory is used. Therefore, if an integration server does not appear to be using the settings that you would expect, check the server.conf.yaml file in the overrides directory to see if your expected property value has been overridden by a command. If you want to manually override the settings that have resulted from a command, you can either edit the property in the server.conf.yaml file in the overrides directory, or you can remove the entry from the overrides directory and modify the base server.conf.yaml file instead.

**For integration servers that are managed by an integration node**, each server has its own server.conf.yaml configuration file that overrides common settings from the integration node's node.conf.yaml configuration file. When you create an integration node, the node.conf.yaml file is located at: \$MQSI\_WORKPATH/components/<Node name>/node.conf.yaml.

If you use commands to modify the integration node, the changes are saved in the integration node's override node.conf.yaml file. This file is located at: \$MQSI\_WORKPATH/components/<Node name>/ overrides/node.conf.yaml, as described in "Creating an [integration](#page-126-0) node by using the command line" on [page](#page-126-0) 115. When you create a managed integration server for an integration node, serverspecific settings are created for it in its own server.conf.yaml file. The server-specific file is located at: \$MQSI\_WORKPATH/components/<Node name>/servers/<Server name>/server.conf.yaml.

If you use commands to modify this integration server, the changes are saved in: \$MQSI\_WORKPATH/ components/<Node name>/servers/<Server name>/overrides/server.conf.yaml. The values of properties in this overrides/server.conf.yaml file override any values that you have set in the <Node name>/servers/<Server name>/server.conf.yaml file.

# **Procedure**

1. If the integration server does not exist already, you can create it by following the instructions in "Creating an [integration](#page-179-0) server" on page 168.

2. Use a YAML editor to open the server.conf.yaml file.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor. However, you must ensure that you do not include any tab characters, which are not accepted in YAML and would cause your integration server configuration to fail. If you choose to use a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

For more information about working with YAML, see [http://www.yaml.org/start.html.](http://www.yaml.org/start.html)

- 3. Modify the properties that you want to change in the file. For example:
	- In the RestAdminListener section, set a value for the **Port** property to be used by the REST administration port, which is the primary method of communicating with the integration server. (Default value of 7600.)
	- In the ResourceManagers / HTTPConnector section, set a value for the **ListenerPort** so that you can send messages to a flow that is using a HTTPInput node. (Default value of 7800.)
	- In the ResourceManagers / JVM section, set a value for the **jvmDebugPort** so that you can use the Flow Debugger. For example, set this property to 6511.

You can also configure the integration server to record all messages that pass through a message flow, by setting properties in the **RecordedMessageManager** section of the server.conf.yaml file. You can then use these recorded messages to generate unit tests for the flow, as described in ["Generating](#page-1919-0) tests from recorded [messages](#page-1919-0) in a message flow" on page 1908.

4. Save your changes to the server.conf.yaml file.

If you run any commands that modify the integration server at any time after you set properties in the server.conf.yaml file, an overrides directory is created under the working directory for the integration server. This overrides directory contains another server.conf.yaml configuration file, which contains property values that are set by commands; for example, <work directory>/overrides/server.conf.yaml. The values of properties in this overrides/ server.conf.yaml file override any values that you have set in the integration server's server.conf.yaml file (<work directory>/server.conf.yaml). If you want to manually override the settings that have resulted from a command, you can either edit the property in the server.conf.yaml file in the overrides directory, or you can remove the entry from the overrides directory and modify the base server.conf.yaml file instead.

5. Specify the security credentials to be used by the integration server when you connect to a secured resource (such as a database) by using the **mqsisetdbparms** command. Use the **-w** parameter to specify the integration server's work directory that you created in step 1: For example:

**mqsisetdbparms** -w c:\myaceworkdir -n jdbc::secID -u iibuser -p password

When you run this command, the user ID and password are stored securely in the IBM App Connect Enterprise credentials store. For more information about using the **mqsisetdbparms** command, see command.

Alternatively, you can configure an independent integration server to connect to secured resources by using credentials that are stored in encrypted form in an App Connect Enterprise vault. You can configure security credentials by using the command or the administrative REST API. These encrypted credentials are stored in the integration server's vault, which you configure by using the command. For more information, see ["Configuring](#page-188-0) encrypted security credentials" on page 177.

- 6. Optional: You can configure applications to run when the integration server starts, by pre-loading the BAR file into the run folder of the integration server's work directory. For information, see command.
- 7. Restart the integration server. The properties that you set in the server.conf.yaml file take effect when the integration server is started. If you modify these properties again, you must start the integration server again for the subsequent changes to take effect. For more information, see ["Starting](#page-261-0) an [integration](#page-261-0) server" on page 250.

If the integration server fails to restart, check to see whether the failure was caused by a YAML parsing error. For an independent integration server, parsing errors are reported to the stderr log. For an

integration server that is managed by an integration node, YAML parsing errors are reported to the integration server's console.txt file. For more information, see Standard system logs.

# <span id="page-186-0"></span>**Deleting an integration server**

Delete integration servers by using IBM App Connect Enterprise Toolkit, the web user interface, or a command.

# **Before you begin**

Check that the integration server is running; you cannot delete an integration server that is stopped.

# **About this task**

Use one of the following methods to complete this task:

- "Deleting an [integration](#page-186-1) server by using the IBM App Connect Enterprise Toolkit" on page 175
- "Deleting an [integration](#page-186-2) server by using the web user interface" on page 175
- "Deleting an integration server by using the [mqsideleteexecutiongroup](#page-187-0) command" on page 176

You can also use the IBM Integration API to delete integration servers on all platforms; see ["Managing](#page-455-0) resources by using the IBM [Integration](#page-455-0) API" on page 444.

# <span id="page-186-1"></span>**Deleting an integration server by using the IBM App Connect Enterprise Toolkit**

# **Procedure**

Complete the following steps to delete an integration server:

- 1. Open the IBM App Connect Enterprise Toolkit, and switch to the Integration Development perspective.
- 2. In the Integration Explorer view, expand your integration node.
- 3. Right-click the integration server that you want to delete, and click **Delete** > **Integration Server**.

# **Results**

Your integration server and all resources that are deployed to it are deleted.

- If you created any integration server profiles for this integration server, delete them manually if they are no longer required.
- If the shared-classes directory (under *workpath*/ config/*<my\_int\_node\_name>*/*<my\_int\_server\_label>*) is empty, this directory is automatically deleted.

**Note:** If the shared-classes directory is not empty but is no longer required, the directory can be deleted manually.

# <span id="page-186-2"></span>**Deleting an integration server by using the web user interface**

# **Procedure**

Complete the following steps to delete an integration server:

1. Start the web user interface for your integration node; see ["Accessing](#page-100-0) the web user interface" on page [89](#page-100-0).

The navigator is displayed on the left side of the pane, showing the servers (integration servers), message flows, and other resources that are owned by your integration node.

2. Expand the **Servers** folder, click the down arrow beside the integration server you want to delete to display the menu, and then click **Delete**.

3. Click **Yes** to confirm that you want to delete the integration server.

# **Results**

Your integration server and all resources that are deployed to it are deleted.

- If you created any integration server profiles for this integration server, delete them manually if they are no longer required.
- If the shared-classes directory (under *workpath*/ config/*<my\_int\_node\_name>*/*<my\_int\_server\_label>*) is empty, this directory is automatically deleted.

**Note:** If the shared-classes directory is not empty but is no longer required, the directory can be deleted manually.

# <span id="page-187-0"></span>**Deleting an integration server by using the mqsideleteexecutiongroup command**

# **Procedure**

Complete the following steps to delete an integration server:

- 1. If you are deleting an integration server on Linux, UNIX, and Windows systems:
	- a) Open a command window for your installation.
	- b) Enter the **mqsideleteexecutiongroup** command, and specify the parameters for the integration server that you want to delete.
		- If the integration node is local, specify the integration node name; for example:

**mqsideleteexecutiongroup** -n INODE -e IServer\_2

• If the integration node is remote, you can specify a configuration file; for example:

**mqsideleteexecutiongroup** -n INODE.broker -e EGroup\_2

• If the integration node is remote, you can alternatively specify the connection parameters **-i** and **-p**; for example:

**mqsideleteexecutiongroup** -e IServer\_2 -n INODE -e IServer\_2 -p 4414 -i

See the **mqsideleteexecutiongroup** command description for more details about these options.

- 2. If you are deleting an integration server on z/OS:
	- a) Configure the BIPDLEG job to specify the properties for the integration server that you want to delete.
	- b) Run the BIPDLEG job.

# **Results**

Your integration server and all resources that are deployed to it are deleted.

- If you created any integration server profiles for this integration server, delete them manually if they are no longer required.
- If the shared-classes directory (under *workpath*/ config/*<my\_int\_node\_name>*/*<my\_int\_server\_label>*) is empty, this directory is automatically deleted.

**Note:** If the shared-classes directory is not empty but is no longer required, the directory can be deleted manually.

# <span id="page-188-0"></span>**Configuring encrypted security credentials**

You can configure integration nodes and integration servers to connect to secured resources by using credentials that are stored in encrypted form in an IBM App Connect Enterprise vault.

You can configure security credentials by using the command or the administrative REST API, and you can view credentials by using the web user interface. The encrypted credentials are stored in a vault, which you can configure by using the command, or by specifying a vault key on the command.

Alternatively, you can use the **mqsisetdbparms** command to associate credentials with resources that are accessed by an integration server or an integration node. For more information, see command.

Video: Storing encrypted security credentials in a vault using App Connect Enterprise

This video demonstrates create a vault in App Connect Enterprise and then store credentials in it in encrypted form.

#### **Note:**

<span id="page-188-1"></span>This video was created for App Connect Enterprise 11.0, but also applies to App Connect Enterprise 12.0.

# **Creating a vault by using the mqsivault command**

Before you can store encrypted credentials for an integration node or integration server, you must configure an App Connect Enterprise vault. You create a separate vault for each independent integration server, and for each integration node. Each independent integration server has its own vault, with its own vault key. Each integration node has its own vault, with its own vault key, which is shared by all the integration servers that it manages. Each integration server that is managed by an integration node has its own credentials stored in the vault, but all the credentials in the vault are accessed by the same vault key.

You can use the **mqsivault** command to create or destroy a vault, to change or verify a vault key, or to retrieve credentials from the vault. The vault stores the credentials (in encrypted form), and the integration node or server uses them to access secured resources.

For more information about how to use the command, see command.

# **Creating a vault by using the mqsicreatebroker command**

If you create an integration node by running the **mqsicreatebroker** command, you can create a vault for that integration node by specifying either the **--vault-key** or **--vaultrc-location** parameter on the command. For more information about how to use the command, see command.

# <span id="page-188-2"></span>**Configuring encrypted credentials by using the mqsicredentials command**

You can use the **mqsicredentials** command to configure an integration node or integration server to use encrypted credentials for connecting to a secured resource.

You use the **mqsicredentials** command to create, update, report, and delete credentials for an independent integration server or for an integration node and the integration servers that it manages. You can use the command to create and report credentials when the integration server is running or stopped, but you must stop the integration server before you can update or delete credentials.

For information about how to use the command, see command.

# **Creating and viewing credentials by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to create or report security credentials for an integration node or server. For information about using the administration REST API, see REST API for [administering](https://github.com/ot4i/ace-admin-api/blob/master/11.0.0.5/openapi-appconnectenterpriseserver.yaml) integration servers.

# **Viewing credentials by using the web user interface**

You can use the IBM App Connect Enterprise web user interface to view credentials for an integration node or server.

To display information about the credential, start the web user interface to view the relevant integration server, and then click the tile for the credential that you want to view. The properties for that credential are displayed, including the user name, authentication type, credentials provider, whether the credential is read-only, and whether a password has been set. For information about how to start the web user interface, see ["Accessing](#page-100-0) the web user interface" on page 89.

# <span id="page-189-0"></span>**Configuring security credentials for an independent integration server in the server.conf.yaml file**

You can configure an independent integration server to connect to secured resources by using credentials that are defined in the integration server's server.conf.yaml configuration file.

You can configure credentials for each credential type by setting properties in the **ServerCredentials** section of the server.conf.yaml file. You can specify the credential type, name, and each of the properties that you want to set; for example:

```
ServerCredentials:
 odbc:
 USERDB:
 username: "user1"
 password: "pass"
 DATAFLOW:
 username: "usr2"
 password: "myLongPassword"
 salesforce:
 mysf1:
 username: "aName"
 password: "passw0rd"
 clientId: "clientEye"
 clientSecret: "worldsBiggestSecret"
 jdbc:
 db:
 username: "myusername"
```
If you want to change the credentials when they have been set, you must update the properties in the server.conf.yaml file and then restart the integration server. The credentials are read when the integration server starts, and can be used by the message flows that are running on the integration server.

The credentials are accessible through the web user interface, the REST API, and the **mqsicredentials** command (when the integration server is running). The **credentialProvider** field for credentials that are defined in this way is shown as servercredentials.

You can specify the following credential types and properties in the server.conf.yaml file:

• **cd**:

Specify this type to set credentials for connecting an IBM Sterling Connect:Direct ® CDOutput node to its Connect:Direct server.

You can set the **username** and **password** properties for connecting to a Connect:Direct server.

• **cics**:

Specify this type to set credentials for connecting a CICSRequest node to a CICS® Transaction Server for z/OS server.

You can set the **username** and **password** properties for connecting to a CICS Transaction Server for z/ OS server. Password is optional.

• **eis**:

Specify this type to set credentials for connecting to an external Enterprise Information System (EIS), such as SAP, Siebel, JD Edwards, or PeopleSoft.

You can set the **username** and **password** properties for connecting to an EIS.

• **email**:

Specify this type to set credentials for connecting to an email server.

You can set the **username** and **password** properties for connecting to an email server.

• **ftp**:

Specify this type to set credentials for connecting to an FTP server.

You can set the **username** and **password** properties for connecting to an FTP server.

• **http**:

Specify this type to set credentials for static ID identity propagation with SOAP or HTTP request nodes when using basic authentication (basicAuth).

You can set the **username** and **password** properties for SOAP or HTTP request nodes (SOAPRequest, SOAPAsyncRequest, HTTPRequest, and HTTPAsyncRequest nodes).

• **httpproxy**:

Specify this type to set credentials for connecting to a secured HTTP proxy server.

You can set the **username** and **password** properties for connecting to an HTTP server.

• **ims**:

Specify this type to set credentials for connecting from an IMSRequest node to the IMS server.

You can set the **username** and **password** properties for connecting to an IMS server.

• **jdbc**:

Specify this type to set credentials for a JDBC type 4 connection.

You can set the **username** and **password** properties for connecting to a JDBC resource.

• **jms**:

Specify this type to set credentials for connecting to JMS resource.

You can set the **username** and **password** properties for connecting to a JMS resource.

• **jndi**:

Specify this type to set credentials for connecting to a JNDI resource.

You can set the **username** and **password** properties for connecting to a JNDI resource.

• **kafka**:

Specify this type to set credentials for connecting to a secured Kafka cluster.

You can set the **username** and **password** properties for connecting to a Kafka cluster.

• **kerberos**:

Specify this type to set credentials for connecting to the Kerberos Key Distribution Center (KDC).

You can set the **username** and **password** properties for connecting to a Kerberos KDC.

• **keystore**:

Specify this type to set credentials for opening the web user interface keystore.

You can set the **password** property for opening the web user interface keystore.

#### • **keystorekey**:

Specify this type to set credentials for opening a key inside the web user interface keystore.

You can set the **password** property for opening the key inside the keystore (for use when the key inside the keystore is protected by a password that is different from the password used to open the keystore).

• **ldap**:

Specify this type to set Lightweight Directory Access Protocol (LDAP) bind credentials.

You can set the **username** and **password** properties for binding to an LDAP server.

• **loopback**:

Specify this type to set credentials for a connection that is made through a LoopBack® connector.

You can set either the **username** and **password** or the **username**, **password**, **clientId**, and **clientSecret** properties for connecting through a LoopBack connector.

• **mq**:

Specify this type to set credentials for connecting to a secured IBM MQ queue manager.

You can set the **username** and **password** properties for connecting to an IBM MQ queue manager.

• **mqtt**:

Specify this type to set credentials for connecting to a secured external MQTT server, which the integration server uses to publish its event messages.

You can set the **username** and **password** properties for connecting to an external MQTT server.

• **odbc**:

Specify this type to set credentials for an Open Database Connectivity (ODBC) data source name (DSN) that is accessed from a message flow.

You can set the **username** and **password** properties for accessing an ODBC DSN from a message flow.

• **odm**:

Specify this type to set credentials for an Operational Decision Manager (ODM) Rule Execution Server that is accessed from a message flow.

You can set the **username** and **password** properties for accessing an ODM Rule Execution Server from a message flow.

• **rest**:

Specify this type to set credentials for authenticating a connection to an external REST API.

You can set the following properties for connecting to an external REST API:

- **apiKey**
- **username** and **password**
- **username**, **password**, and **apiKey**
- **salesforce**:

Specify this type to set credentials for authenticating a connection to a Salesforce system.

You can set the **username**, **password**, **clientId**, and **clientSecret** properties for accessing a Salesforce system.

• **sftp**:

Specify this type to set credentials for authenticating a connection to an SFTP server.

To access an SFTP server, you must specify either the **password** or **sshIdentityFile** property, but not both. If you specify an identity file, you can also specify a passphrase with the **passphrase** property.

• **smtp**:

Specify this type to set credentials for authenticating a connection to an SMTP server.

You can set the **username** and **password** properties for connecting to an SMTP server.

• **soap**:

Specify this type to set credentials for static ID identity propagation with SOAP request and reply nodes when using WS-Security while connecting to or replying from a web service (SOAPRequest, SOAPAsyncRequest, and SOAPReply nodes).

You can set the **username** and **password** properties to specify the credentials for these connections.

• **truststore**:

Specify this type to set credentials for connecting to an integration server truststore.

You can set the **password** property for connecting to a truststore.

• **truststorekey**:

Specify this type to set credentials for opening a key inside the integration server truststore.

You can set the **password** property for opening the key inside the truststore (for use when the key inside the truststore is protected by a password that is different from the password used to open the truststore).

• **wsrr**:

Specify this type to set credentials for connecting to a WebSphere Service Registry and Repository

You can set the **username** and **password** properties for accessing a WebSphere Service Registry and Repository.

• **wxs**:

Specify this type to set credentials for connecting to a secure WebSphere eXtreme Scale grid.

You can set the **username** and **password** properties for accessing a WebSphere eXtreme Scale grid.

For more information about configuring an integration server, see ["Configuring](#page-183-0) an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172.

# <span id="page-192-0"></span>**Configuring a default application for an integration server**

You can configure a default application for an integration server by setting the application name in the integration server's server.conf.yaml configuration file.

# **Before you begin**

- Create an integration server, as described in "Creating an [integration](#page-179-0) server" on page 168.
- Configure the integration server, by following the instructions in ["Configuring](#page-183-0) an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172.

# **About this task**

All resources that are run by the IBM App Connect Enterprise run time must be located in an application. Any independent resources (located in an independent resource project), are automatically placed in the integration server's default application. You can specify the default application when you create the integration server, by specifying the **--default-application-name** parameter on the command. Alternatively, you can specify a default application for an existing integration server, by setting the **defaultApplication** property in the integration server's server.conf.yaml configuration file. When an integration server has been configured to use a default application, independent resources are placed under the specified default application so that they can be accessed.

To configure a default application for an integration server, complete the following steps:

1. Use a YAML editor to open the server.conf.yaml file.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor. However, you must ensure that you do not include any tab characters, which are not accepted in YAML and would cause your integration server configuration to fail. If you choose to use a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

For more information about working with YAML, see [http://www.yaml.org/start.html.](http://www.yaml.org/start.html)

2. Set the **defaultApplication** property in the Defaults section of the server.conf.yaml file, by removing the comment (#) from the start of the defaultApplication line and specifying a name for the default application that will be used by the integration server:

```
Defaults:
 defaultApplication: 'myDefaultApp' # Name a default application under which independent
 resources will be placed
```
3. Restart the integration server. The properties that you set in the server.conf.yaml file take effect when the integration server is started. If you modify these properties again, you must also start the integration server again for the subsequent changes to take effect. For more information, see ["Starting](#page-261-0) an [integration](#page-261-0) server" on page 250.

# <span id="page-193-0"></span>**Configuring the environment to access external applications and resources**

If you are developing message flows that access external resources such as databases, Enterprise Information Systems, IMS, or email servers, you must set up your environment to support these applications.

# **About this task**

The topics in this section describe how to configure your environment to support specific applications.

**Note:** You can also use policies to control certain aspects of message flow and message flow node behavior at run time. For more information, see ["Overriding](#page-335-0) properties at run time with policies" on page [324](#page-335-0).

# <span id="page-193-1"></span>**Configuring databases**

Configure databases to hold application or business data that you can access from your message flows.

# **About this task**

Databases that hold application or business data can be read from and written to by nodes within the message flows that you deploy to one or more integration nodes in your domain.

For more information about the requirement for, and set up of, databases, and the restrictions that apply, see ["Databases](#page-1142-0) overview" on page 1131.

To make databases available, complete the following steps:

#### **Procedure**

1. If you want to access databases from your deployed message flows, create and configure the databases and the connections to them.

- 2. On distributed platforms, create and configure connections to the databases that you have created:
	- a) If your message flows use an ODBC connection to a database, enable an ODBC [connection](#page-195-0) for that database.

Repeat this step for each database that you want to access in this way.

Note that you can use the **mqsicvp** command as an ODBC test tool; see ["Enabling ODBC](#page-195-0) [connections](#page-195-0) to the databases" on page 184 for further information.

b) If your message flows use a JDBC connection to a database, enable a JDBC [connection](#page-211-0) for that database.

Repeat this step for each database that you want to access in this way.

# <span id="page-194-1"></span>**Securing database connections**

Set up security for a database connection, whether it is required by the database provider or optional.

# **Before you begin**

- If you are using a JDBC provider, you must first set up the JDBC provider. See Set up your JDBC [provider](#page-212-0) [definition.](#page-212-0)
- If you are using an ODBC connection, you must first connect to the database. See ["Enabling ODBC](#page-195-0) [connections](#page-195-0) to the databases" on page 184.

### **About this task**

Some databases require that all access is associated with a known user ID, for others this association is optional. For example, DB2 requires a data source login name and password on all connections.

Use the **mqsisetdbparms** command to specify a user ID and password that the integration node can use to access each database. If a user ID and password have not been specified for database access using the mqsisetdbparms command, default values for user ID and password are used which are platform specific:

- 1. On Windows: The integration node service ID and password that you specified on the **mqsicreatebroker** command.
- 2. On Linux and UNIX: The user ID mqsiUser and password \*\*\*\*\*\*\*\* (these values are fixed).

Steps for setting up security are specific to the type of database connection that you are using. Choose your database connection type to see the steps:

- "ODBC [connections"](#page-194-0) on page 183
- "JDBC [connections"](#page-195-1) on page 184

# <span id="page-194-0"></span>*ODBC connections*

# **About this task**

If your ODBC data source requires you to define secure access, or if you want to implement security where this is optional, complete the following steps:

- 1. Identify the user IDs that you want to associate with the database connection, or create a user ID with a password, following the appropriate instructions for your operating system and database.
- 2. Define the user IDs and passwords that the integration node can use to access a particular data source.

3. Run the **mqsisetdbparms** command to create user IDs and passwords that can be used to access the data source from an integration node.

Use the following format:

mqsisetdbparms broker\_name -n data\_source\_name -u database\_userID -p database\_userID\_password

4. Optional: If you want to use the same user ID and password for more than one database as a default set of credentials, you can specify dsn::DSN in the **-n** parameter, as shown in the following example:

mqsisetdbparms broker\_name -n dsn::DSN -u default\_userID -p default\_password

### **Results**

You have secured access to your ODBC data source.

#### <span id="page-195-1"></span>*JDBC connections*

# **About this task**

If your database requires you to define secure access, or if you want to implement security where this is optional, complete the following steps:

# **Procedure**

- 1. Identify the user ID that you want to associate with the database connection, or create a user ID with a password, following the appropriate instructions for your operating system and database.
- 2. Define the user IDs and passwords that the integration node can use for the JDBC connections:
	- Use the following command format:

mqsisetdbparms broker\_name -n jdbc::security\_identity -u userID -p password

For example, if you want a user ID *myuserid* with a password of *secretpw* to access a database on integration node *INODE1*, run the following command:

mqsisetdbparms INODE1 -n jdbc::mySecurityIdentity -u myuserid -p secretpw

The jdbc:: prefix indicates that the **security\_identity** is to be used for JDBC connections.

• If you want to use the same user ID and password for more than one database as a default set of credentials, you can specify dsn::DSN in the **-n** parameter, as shown in the following example:

mqsisetdbparms INODE1 -n jdbc::JDBC -u default\_userID -p default default\_password

• Update the corresponding Security identity property for the JDBC Providers policy to associate the connection with the security identity that you have defined (see JDBC Providers policy (JDBCProviders)).

### **Results**

You have secured access to your JDBC databases. If you need to define user credentials that can be shared across a business area or account, you can reuse the same security identity that you defined in the previous steps in different JDBC Providers policies.

# <span id="page-195-0"></span>**Enabling ODBC connections to the databases**

Set up the resources and environment that the integration node requires for Open Database Connectivity (ODBC) connections to databases on distributed systems.

# **Before you begin**

Read the following topic: ["Configuring](#page-193-1) databases" on page 182.

**Note:** In IBM App Connect Enterprise, you do not need to install the IBM Integration ODBC Database Extender program to use database nodes in your applications. The program code is installed as part of the IBM App Connect Enterprise installation.

# **About this task**

You can configure both ODBC and Java Database Connectivity (JDBC) connections for access to databases:

• To set up ODBC connections to databases, follow the instructions in this section.

Optionally, after configuring the ODBC connection parameters, run the command to verify that the integration node can connect to the data source, and to provide useful information about the data source and its interface.On Linux and UNIX systems, this command also checks that the ODBC environment is set up correctly.

• On Linux and UNIX systems, IBM Integration ODBC Database Extender, which encapsulates unixODBC, is provided as the driver manager. IBM App Connect Enterprise provides DataDirect ODBC drivers for interfacing with Oracle, Sybase, and SQLServer databases. For other databases, you must provide the appropriate ODBC driver.

On Windows, the ODBC driver manager is provided by the operating system. IBM App Connect Enterprise provides DataDirect ODBC drivers for interfacing with Oracle and Sybase. For other databases, you must provide the appropriate ODBC driver.

- To set up JDBC connections to databases, see "Enabling JDBC [connections](#page-211-0) to the databases" on page [200.](#page-211-0)
- On Linux and UNIX systems, delete the ODBCINI64 environment variable if it exists; it is not required by IBM Integration Bus 10.0. For more information, see "Database [connections"](#page-1142-1) on page 1131. The sample odbc.ini and odbcinst.ini files that are supplied, and the information that is contained in these configuration topics, include all the connection parameters that are supported for connections to your databases. Any additional parameters that are provided by your chosen database drivers are not tested or supported in an IBM App Connect Enterprise environment; consider your requirements carefully before specifying other parameters in your tailored ODBC .ini files.

To enable connections on distributed systems:

# **Procedure**

Define the ODBC DSNs according to your platform:

### **On Windows:**

Follow the instructions in ["Connecting](#page-196-0) to a database from Windows systems" on page 185.

#### **On Linux and UNIX systems:**

For all supported databases, follow the instructions in ["Connecting](#page-200-0) to a database from Linux and UNIX systems by using the IBM [Integration](#page-200-0) ODBC Database Extender" on page 189.

You have now configured the ODBC DSNs for your databases.

### **Results**

You have now enabled the integration node to make connections to your databases.

#### <span id="page-196-0"></span>*Connecting to a database from Windows systems*

To enable an integration node to connect to a database, define the ODBC data source name (DSN) for the database.

# **Before you begin**

Check that you have set up your environment so that the integration node can connect to the database. Most database managers set up the required environment when you install, but others supply a database profile that you must run. For information about environments and running database profiles, see "Running database setup scripts before starting an [integration](#page-94-1) node" on page 83.

# **About this task**

Configure an ODBC data source by using the ODBC Data Source Administrator:

- 1. Click **Start** > **Control Panel** > **Administrative Tools** > **Data Sources (ODBC)**.
- 2. Click the **System DSN** tab and click **Add**.
- 3. Complete the steps in the following sections for the databases that you are working with.

If you need more information about a particular database product, see the product-specific documentation.

#### **DB2 UDB**

Define a data source for DB2 UDB:

- 1. Select the driver IBM DB2 ODBC DRIVER.
- 2. Enter the data source name (DSN) and description.
- 3. Select the correct database alias from the list.
- 4. Click **Finish** to save your definition.
- 5. Click **OK** to close the ODBC Data Source Administrator.
- 6. If you need to use Global Coordination with your database from IBM App Connect Enterprise on Windows systems, the next task is to set up the 32-bit environment that is needed by IBM MQ, see "Setting your [environment](#page-211-1) to support access to databases" on page 200.

You must register the data source as a system data source.

If you prefer, you can use the Configuration Assistant instead of the ODBC Data Source Administrator:

- 1. Open the DB2 Configuration Assistant.
- 2. Right-click the database and select **Change Database**.
- 3. Select **Data Source**.
- 4. Select **Register this database for ODBC**. Select the system data source option.
- 5. Click **Finish**.
- 6. The **Test Connection** dialog opens automatically and you can test the various connections.

#### **Informix® Dynamic Server**

Define a data source for Informix Dynamic Server:

- 1. Select the driver IBM INFORMIX ODBC DRIVER.
- 2. On the **Connection** tab, specify:
	- The Informix server name.
	- The server host name.
	- The Informix network service name (as defined in the services file).
	- The network protocol (for example, olsoctcp).
	- The Informix data source name.
	- The user identifier to access the data source within.
	- The password for that user identifier.
- 3. Click **Apply**.
- 4. Click **Test Connection** to check your supplied values.
- 5. Click **OK** to close the ODBC Data Source Administrator.

#### **Microsoft SQL Server**

Define a data source for Microsoft SQL Server:

- 1. Select the driver for the version of SQL Server that you are using:
	- SQL Native Client 10.0 for SQL Server 2008.
	- SQL Native Client 11.0 for SQL Server 2012, 2014, and 2016.
- 2. Specify a name and description.
- 3. Select the correct server from the list.
- 4. To specify the authentication mode that is used by the server:
	- a. Click **Next**.
	- b. Select the authentication mode.
	- c. Click **Back** to move back to the first panel.
- 5. Click **Finish** to save your definition.
- 6. Click **OK** to close the ODBC Data Source Administrator.

#### **Oracle**

Define a data source for Oracle:

1. • Select the driver IBM App Connect Enterprise (10.0.0.*n*) DataDirect Technologies 64-BIT Oracle Wire Protocol where *n* is the level of the installed fix pack.

The **ODBC Oracle Driver Setup** dialog box opens.

- 2. On the **General** tab:
	- a. Enter the DSN name, description, and host name of the machine where Oracle is running, the port number on which Oracle is listening, and the Oracle Service Name that you want to connect to.
- 3. On the **Advanced** tab:
	- a. Select **Enable SQLDescribeParam**.
	- b. Select **Procedure Returns Results**. The resultant ODBC definition in the Windows registry has a string value that is called **ProcedureRetResults** with the value 1.
	- c. Select **Login Timeout** and set the value to 0.
	- d. Ensure that **Enable N-CHAR** is not selected.
	- e. If you are using TIMESTAMP WITH TIMEZONE columns, select **Enable Timestamp With Timezone**.
	- f. In **Extended Options**, enter:

WorkArounds=536870912;

#### **Oracle using Secure Socket Layer (SSL) authentication**

Complete the steps for Oracle above.

Then, complete these additional steps:

1. Reopen the **ODBC Oracle Driver Setup** dialog box, see Step 1 for Oracle above.

- 2. On the **Security** tab:
	- a. In the **Authentication section**, set the **Authentication Method** to Encrypt Password.
	- b. In the **Encryption Section**, set the **Encryption Method** to SSL Auto.
	- c. Select the check box if you want to **validate the Server certificate**.
	- d. Enter a fully qualified path for your **Trust Store**.
	- e. Enter your **Trust Store Password**.
	- f. Enter a fully qualified path for your **Key Store**.
	- g. Enter your **Key Store Password**.
	- h. Enter your **SSL Key Password**.
- 3. Click **OK** to close the ODBC Data Source Administrator.

#### **Oracle using Advanced Security (OAS)**

Complete the steps for Oracle above.

Then, complete these additional steps:

- 1. Reopen the **ODBC Oracle Driver Setup** dialog box, see Step 1 for Oracle above.
- 2. On the **Advanced Security** tab:
	- a. Select the Encryption Level that you want to use. Choose from the following options:
		- 0 Rejected. If rejected, or no match is found between the driver and server encryption types, data that is sent between the driver and the database server is not encrypted or decrypted. If the Oracle server has its **sqlnet.encryption\_server** setting set to "REQUIRED" and this option is selected, then the connection to the Oracle database fails.
		- 1 Accepted. Encryption is used on data that is sent between the driver and the database server if the database server requests or requires it.
		- 2 Requested. Data that is sent between the driver and the database server is encrypted and decrypted if the database server permits it.
		- 3 Required. Data that is sent between the driver and the database server must be encrypted and decrypted. If the Oracle server has its **sqlnet.encryption\_server** setting set to "REJECTED" and this option is selected, then the connection to the Oracle database fails.
	- b. Select the Encryption Types that you want to use.
	- c. Select the Data Integrity Level you want to use. Choose from the following options:
		- 0 Rejected. A data integrity check on data that is sent between the driver and the database server is refused. If the Oracle server has its **sqlnet.crypto\_checksum** setting set to "REQUIRED" and this option is selected, then the connection to the Oracle database fails.
		- 1 Accepted. A data integrity check can be made on data that is sent between the driver and the database server. Data integrity is used if the database server requests or requires it.
		- 2 Requested. The driver enables a data integrity check on data that is sent between the driver and the database server if the database server permits it.
		- 3 Required. A data integrity check must be performed on data that is sent between the driver and the database server. If the Oracle server has its **sqlnet.crypto\_checksum** setting set to "REJECTED" and this option is selected, then the connection to the Oracle database fails.
	- d. Select the Data Integrity Types that you want to use.
- 3. Click **OK** to close the ODBC Data Source Administrator.

#### **Sybase Adaptive Server Enterprise**

Define a data source for Sybase Adaptive Server Enterprise:

- 1. Select the driver IBM App Connect Enterprise (10.0.0.*n*) DataDirect Technologies 64-BIT Sybase Wire Protocol where *n* is the level of the installed fix pack.
- 2. Enter the DSN name, description, and network address of the server, where the network address is made up of **MyHostMachineName,MyHostMachinePortNumber**.
- 3. On the **Advanced** tab:
	- Select **Enable Describe Parameter**.
	- Select **Login Timeout** and set the value to 0.
	- In **Extended Options**, enter:

```
TimestampTruncationBehavior=1;EnableSPColumnTypes=2;XAConnOptBehavior=3;
```
- 4. On the **Performance** tab:
	- Ensure that the **Prepare Method** setting is 1 Partial.

#### **solidDB**

Define a data source for solidDB:

- 1. Select the driver IBM solidDB (Unicode) DRIVER.
- 2. Enter the description.
- 3. Enter the communication port in the network location field, for example, tcp 2315.
- 4. Click **Finish** to save your definition.
- 5. Click **OK** to close the ODBC Data Source Administrator.

# **Results**

You have now configured your ODBC data source names on Windows.

# <span id="page-200-0"></span>*Connecting to a database from Linux and UNIX systems by using the IBM Integration ODBC Database Extender*

IBM Integration ODBC Database Extender encapsulates the unixODBC driver manager. You must set up and configure the integration node to use it.

# **Before you begin**

The following information applies to all supported databases.

- Read the information about the [unixODBC](http://www.unixodbc.org/) Project.
- Create the database.
- Ensure that your database is set up so that the integration node is authorized to access the database.
- Check that you have set up your environment so that the integration node can access the database. You might have to run a database profile that is supplied by the database vendor. For more information, see "Running database setup scripts before starting an [integration](#page-94-1) node" on page 83.

You do not need to install the IBM Integration ODBC Database Extender program to use database nodes in your applications. The program code is installed as part of the IBM App Connect Enterprise installation.

# **Procedure**

1. Copy the odbc.ini sample file that is supplied in the *install\_dir*/server/ODBC/unixodbc/ directory to a location of your choice.

Each integration node service user ID on the system can therefore use its own data source name (DSN) definitions.

**Note:** To prevent problems with the backup and restore procedures, store the copy of the sample file in the /var/mqsi directory, rather than the home directory for your user ID.

- 2. Ensure that your copy of the odbc.ini file is owned by the mqbrkrs group, and has 664 permissions.
- 3. Set the ODBCINI environment variable to point to your copy of the odbc.ini file, specifying a full path and file name. Ensure that you point to the copy of the file; do not point to the odbc.ini file in the installation directory.
- 4. Copy the odbcinst.ini sample file that is supplied in the *install\_dir*/server/ODBC/ unixodbc/ directory to a location of your choice. See the **Note** in step 1.
- 5. Ensure that your copy of the odbcinst.ini file is owned by the mqbrkrs group and has 664 permissions.
- 6. Set the ODBCSYSINI environment variable to point to the directory that contains your copy of the odbcinst.ini file, specifying a full path name. Ensure that you point to the directory containing the copy; do not point to the directory containing the odbcinst.ini file in the installation directory.
- 7. If you are using the Data Server driver for ODBC that is supplied as part of App Connect Enterprise:
	- a) Copy the db2cli.ini sample file that is supplied in the *install\_dir*/server/ODBC/ unixodbc/ directory to a location of your choice.
	- b) Ensure that your copy of the db2cli.ini file is owned by the mqbrkrs group, and that it has 664 permissions.
	- c) Set the DB2CLIINIPATH environment variable to point to the directory that contains your copy of the db2cli.ini file, specifying a full path name. Ensure that you point to the directory containing the copy; do not point to the directory containing the db2cli.ini file in the installation directory.
- 8. If you are connecting directly to DB2 server, solidDB, or Informix databases, set the library search path environment variable to show the location of the libraries for the database manager that you are using. This step is not required if you are using the Data Server driver for ODBC that is supplied as part of App Connect Enterprise.

For more information about the library search path, ask your database administrator (DBA), or see the documentation for your database manager.

The library search path environment variable depends on your platform:

• On Linux, set LD\_LIBRARY\_PATH.

• On AIX, set LIBPATH.

Updates to the library search path are not required for other supported databases.

- 9. If you are using a DB2 database instance that is installed on AIX, a single process can make a maximum of 10 connections that use shared memory to a DB2 database. Use TCP/IP mode to connect to the database instance.
- 10. Edit the final stanza in the odbc.ini file (the [ODBC] stanza), to specify the location of the installed DataDirect ODBC drivers.

To ensure that you edit the correct odbc.ini file, you can open the file in the vi text editor by using the following command:

vi \$ODBCINI

a) In the **InstallDir** field, add the IBM App Connect Enterprise installation location to complete the fully qualified path to the ODBC directory.

Ensure that the path points to the ODBC directory in the IBM App Connect Enterprise installation location. If you do not specify this value correctly, the ODBC definition will not work.

b) Accept the default values shown in the sample odbc.ini file for all the other entries in the stanza.

```
;##########################################
;###### Mandatory information stanza ######
```

```
;##########################################
[ODBC]
InstallDir=/usr/opt/IBM/mqsi/11.0.0.2/server/ODBC/drivers
UseCursorLib=0
IANAAppCodePage=4
UNICODE=UTF-8
```
11. Edit the first stanza in the odbc.ini file (the [ODBC Data Sources] stanza) to list the DSN of each database.

For example, on AIX:

```
;##########################################
;###### List of data sources stanza #######
;##########################################
[ODBC Data Sources]
DB2DB=IBM DB2 ODBC Driver
DB2DSDB=IBM DB2 using the Data Server driver included in ACE
ORACLEDB=DataDirect ODBC Oracle Wire Protocol
ORACLERACDB=DataDirect ODBC Oracle RAC Wire Protocol
ORACLESSLDB=DataDirect ODBC Oracle SSL Wire Protocol
SYBASEDB=DataDirect ODBC Sybase Wire Protocol
SYBASEDBUTF8=DataDirect ODBC Sybase UTF8 Wire Protocol
SQLSERVERDB=DataDirect ODBC SQL Server Wire Protocol
INFORMIXDB=IBM Informix ODBC Driver
SOLIDDB_DB=IBM Solid DB ODBC Driver
```
List all your DSNs in your odbc.ini file, regardless of the database manager. You can define multiple DSNs to resolve to the same database; however, if you are using global coordination of transactions with an Oracle database, do not use this option because it might cause data integrity problems.

12. For each database that you listed in the [ODBC Data Sources] stanza in the odbc.ini file, create a data source stanza in the odbc.ini file. The entries in the stanza depend on the database manager.

#### **For a DB2 database instance:**

a. In the **Driver** field:

- If you are directly connecting to a DB2 server, add the full path of your DB2 installation.
- If you are using the Data Server driver for ODBC supplied with App Connect Enterprise, ensure that the path points to the driver file in the App Connect Enterprise installation location.
- b. In the **Description** field, type a meaningful description of the database. This field is for information only and does not affect the connection.
- c. In the **Database** field, type the DB2 alias. The data source name must be the same as the database alias name. If you are using a remote DB2 database, you must set up your client/ server connection to resolve this alias to the correct database. For more information, see the DB2 documentation.

If the requirement is to have multiple stanzas that refer to the same DB2 database, aliases must be created in DB2 by using the DB2 CATALOG command. These aliases can then have their own stanza in the odbc.ini file.

The odbc.ini file cannot be used to set up aliases for DB2.

For example, connecting directly to a DB2 server on AIX:

```
;# DB2 stanza
[MYDB2DB]
DRIVER=/opt/IBM/db2/V11.1/lib64/db2o.o
Description=IBM DB2 ODBC Database
Database=MYDB2DB
```
Connecting directly to a DB2 server on Linux systems:

```
;# DB2 stanza
[MYDB2DB]
DRIVER=/opt/IBM/db2/V11.1/lib64/libdb2o.so
Description=IBM DB2 ODBC Database
```

```
Database=MYDB2DB
```
Connecting to DB2 using the Data Server Driver on Linux Systems:

```
;# DB2 using DataServer driver included in ACE
[MYDB2DB]
DRIVER=/usr/opt/IBM/mqsi/11.0.0.11/server/ODBC/dsdriver/odbc_cli/clidriver/lib/
libdb2o.so
Description=IBM DB2 ODBC Database
Database=MYDB2DB
```
#### **For an Oracle database:**

For all platforms:

- a. In the **Driver** field, ensure that the path points to the driver file in the IBM App Connect Enterprise installation location, as shown in the following example.
- b. In the **Description** field, type a meaningful description of the database. This field is for information only and does not affect the connection.
- c. In the **HostName** field, type the name or IP address of the machine that is hosting your Oracle system.
- d. In the **PortNumber** field, type the number of the port on which your Oracle server is listening on the machine that you specified in the **HostName** field.
- e. In the **ServiceName**field, type the Oracle service name that you want to connect to on the system you specified in the **HostName** field.
- f. If you are using TIMESTAMP WITH TIMEZONE columns, uncomment the EnableTimestampwithTimezone setting.
- g. Accept the default values shown in the sample odbc.ini file for all the other entries in the stanza.

```
;# Oracle stanza
[MYORACLEDB]
Driver=/usr/opt/IBM/mqsi/11.0.0.2/server/ODBC/drivers/lib/UKora95.so
Description=DataDirect ODBC Oracle Wire Protocol
HostName=my-machine.hursley.ibm.com
PortNumber=1521
ServiceName=my-oracle-service
CatalogOptions=0
EnableStaticCursorsForLongData=0
ApplicationUsingThreads=1
EnableDescribeParam=1
OptimizePrepare=1
WorkArounds=536870912
ProcedureRetResults=1
ColumnSizeAsCharacter=1
LoginTimeout=0
EnableNcharSupport=0
;# Un-comment the next setting if you wish to use Oracle TIMESTAMP WITH TIMEZONE
 columns
```
#### **For an Oracle database that uses Real Application Clusters:**

For all platforms:

- a. In the **Driver** field, ensure that the path points to the driver file in the IBM App Connect Enterprise installation location, as shown in the following example.
- b. In the **Description** field, type a meaningful description of the database. This field is for information only and does not affect the connection.
- c. In the **HostName** field, type the name or IP address of the machine that is hosting your primary (preferred) Oracle instance.
- d. In the **PortNumber** field, type the number of the port on which your Oracle server is listening on the machine that you specified in the **HostName** field.
- e. In the **ServiceName** field, type the Oracle Real Application Cluster service name that you want to connect to on the system that you specified in the **HostName** field.
- f. If you are using TIMESTAMP WITH TIMEZONE columns, uncomment the EnableTimestampwithTimezone setting.
- g. In the **AlternateServers** field, provide a list of alternative locations for this service for situations when the primary location, which is defined in **HostName**, is unavailable. Each location specification consists of three parts, which are separated by colons. Enter these values as one continuous string; the text in this example has been split to improve readability.

HostName=<*Alternative host name*> :PortNumber=<*Oracle listner port on alternative server*> :ServiceName=<*Service name on the alternative server*>

If you want to specify more than one AlternateServer, separate each additional location specification with a comma. Whenever a new database connection is required, for example after an Oracle instance failover, the primary location will be tried first. However, if the primary location is unavailable, the driver will try the list of alternative locations in turn.

h. Accept the default values shown in the sample odbc.ini file for all the other entries in the stanza.

```
;# Oracle Real Application Clusters stanza
[MYORACLERACDB]
Driver=/usr/opt/IBM/mqsi/11.0.0.2/server/ODBC/drivers/lib/UKora95.so
Description=DataDirect ODBC Oracle RAC Wire Protocol
HostName=my-primary-machine.hursley.ibm.com
PortNumber=1521
ServiceName=my-oracle-rac-service
;#This shows one alternate server definition. Add extra ones using a ',' to seperate
 each definition.
AlternateServers=(HostName=my-first-backup-
machine.hursley.ibm.com:PortNumber=1521:ServiceName=my-
oracle-rac-first-backup-service,HostName=my-second-backup-
machine.hursley.ibm.com:PortNumber=1521:ServiceName=my-oracle-rac-second-backup-
service)
CatalogOptions=0
EnableStaticCursorsForLongData=0
ApplicationUsingThreads=1
EnableDescribeParam=1
OptimizePrepare=1
WorkArounds=536870912
ProcedureRetResults=1
ColumnSizeAsCharacter=1
LoginTimeout=0
EnableNcharSupport=0
;# Un-comment the next setting if you wish to use Oracle TIMESTAMP WITH TIMEZONE
 columns
```
#### **For an Oracle database that uses Secure Socket Layer (SSL):**

For all platforms:

- a. In the **Driver** field, ensure that the path points to the driver file in the IBM App Connect Enterprise installation location, as shown in the following example.
- b. In the **Description** field, type a meaningful description of the database. This field is for information only and does not affect the connection.
- c. In the **HostName** field, type the name or IP address of the machine that is hosting your primary (preferred) Oracle instance.
- d. In the **PortNumber** field, type the number of the port on which your Oracle server is listening for SSL connections on the machine you specified in **HostName**.
- e. In the **ServiceName** field, type the Oracle SSL service name that you want to connect to on the system you specified in the **HostName** field.
- f. If you are using TIMESTAMP WITH TIMEZONE columns, uncomment the EnableTimestampwithTimezone setting.
- g. In the **KeyPassword** field, type your SSL key password.
- h. In the **KeyStore** field, type the fully qualified name of your SSL key store.
- i. In the **KeyStorePassword** field, type your SSL key store password.
- j. In the **TrustStore** field, type the fully qualified name of your SSL trust store.
- k. In the **TrustStorePassword** field, type your SSL trust store password.
- l. In the **EncryptionMethod** field, type the method to use to encrypt data sent between the driver and the database server. Valid values are as follows:
	- **0** No encryption. This value is the default.
	- **1** SSL. If the server supports protocol negotiation, the driver and server negotiate the use of the SSL protocols specified in the **CryptoProtocolVersion** connection option.
	- **3** SSL3.
	- **4** SSL2.
	- **5** TLS1.
- m. If the **EncryptionMethod** has been set to 1, use **CryptoProtocolVersion** to specify a comma-separated list of the cryptographic protocols to use. Valid protocols are TLSv1.2, TLSv1.1, TLSv1, SSLv3 and SSLv2. When multiple protocols are specified, the driver uses the highest version supported by the server. The default value is TLSv1.2, TLSv1.1, TLSv1.
- n. In the **ValidateServerCertificate** field, type 1 to enable validation of the certificate that is sent by the database server when SSL encryption is enabled.
- o. Accept the default values shown in the sample odbc.ini file for all the other entries in the stanza.

```
;# Oracle using SSL stanza
[MYORACLESSLDB]
Driver=/usr/opt/IBM/mqsi/11.0.0.2/server/ODBC/drivers/lib/UKora95.so
Description=DataDirect ODBC Oracle Wire Protocol
HostName=my-machine.hursley.ibm.com
PortNumber=2484
ServiceName=my-oracle-ssl-service
CatalogOptions=0
EnableStaticCursorsForLongData=0
ApplicationUsingThreads=1
EnableDescribeParam=1
OptimizePrepare=1
WorkArounds=536870912
ProcedureRetResults=1
ColumnSizeAsCharacter=1
LoginTimeout=0
```

```
AuthenticationMethod=1
KeyPassword=my-password
KeyStore=/Development/ssl/my-store.p12
KeyStorePassword=my-password
TrustStore=/Development/ssl/my-store.p12
TrustStorePassword=my-password
EncryptionMethod=1
CryptoProtocolVersion=TLSv1.2
ValidateServerCertificate=1
EnableNcharSupport=0
;# Un-comment the next setting if you wish to use Oracle TIMESTAMP WITH TIMEZONE
 columns
;# EnableTimestampwithTimezone=1
```
#### **For an Oracle database that uses Advanced Security (OAS):**

For all platforms:

- a. In the **Driver** field, ensure that the path points to the driver file in the IBM App Connect Enterprise installation location, as shown in the following example.
- b. In the **Description** field, type a meaningful description of the database. This field is for information only and does not affect the connection.
- c. In the **HostName** field, type the name or IP address of the machine that is hosting your Oracle system.
- d. In the **PortNumber** field, type the number of the port on which your Oracle server is listening on the machine you specified in **HostName**.
- e. In the **ServiceName** field, type the Oracle service name that you want to connect to on the system that you specified in the **HostName** field.
- f. If you are using TIMESTAMP WITH TIMEZONE columns, uncomment the EnableTimestampwithTimezone setting.
- g. In the **EncryptionLevel** field, enter the level of encryption that you are using. Choose one value from the following options:
	- 0 Rejected. If rejected, or no match is found between the driver and server encryption types, data that is sent between the driver and the database server is not encrypted or decrypted. If the Oracle server has its **sqlnet.encryption\_server** setting set to "REQUIRED" and this option is selected, then the connection to the Oracle database fails.
	- 1 Accepted. Encryption is used on data that is sent between the driver and the database server if the database server requests or requires it.
	- 2 Requested. Data that is sent between the driver and the database server is encrypted and decrypted if the database server permits it.
	- 3 Required. Data that is sent between the driver and the database server must be encrypted and decrypted. If the Oracle server has its **sqlnet.encryption\_server** setting set to "REJECTED" and this option is selected, then the connection to the Oracle database fails.
- h. In the **DataIntegrityLevel** field, choose one value from the following options:
	- 0 Rejected. A data integrity check on data that is sent between the driver and the database server is refused. If the Oracle server has its **sqlnet.crypto\_checksum** setting set to "REQUIRED" and this option is selected, then the connection to the Oracle database fails.
	- 1 Accepted. A data integrity check can be made on data that is sent between the driver and the database server. Data integrity is used if the database server requests or requires it.
	- 2 Requested. The driver enables a data integrity check on data that is sent between the driver and the database server if the database server permits it.
	- 3 Required. A data integrity check must be performed on data that is sent between the driver and the database server. If the Oracle server has its **sqlnet.crypto\_checksum**

setting set to "REJECTED" and this option is selected, then the connection to the Oracle database fails.

i. Accept the default values shown in the sample odbc.ini file for all the other entries in the stanza.

For example, on AIX:

```
;# Oracle using SSL stanza
[MYORACLEOASDB]
Driver=/usr/opt/IBM/mqsi/11.0.0.2/server/ODBC/drivers/lib/UKora95.so
Description=DataDirect ODBC Oracle Wire Protocol
HostName=my-machine.hursley.ibm.com
PortNumber=1586
ServiceName=my-oracle-oas-service
CatalogOptions=0
EnableStaticCursorsForLongData=0
ApplicationUsingThreads=1
EnableDescribeParam=1
OptimizePrepare=1
WorkArounds=536870912
ProcedureRetResults=1
ColumnSizeAsCharacter=1
LoginTimeout=0
EncryptionTypes=AES128,AES192,AES256,RC4_40,RC4_56,RC4_128,RC4_256,DES,3DES112,3DES168
EncryptionLevel=3
DataIntegrityTypes=SHA1,MD5
DataIntegrityLevel=3
EnableNcharSupport=0
;# Un-comment the next setting if you wish to use Oracle TIMESTAMP WITH TIMEZONE
 columns
;# EnableTimestampwithTimezone=1
```
#### **For a Sybase database:**

For all platforms except Linux on Z:

- a. In the **Driver** field, ensure that the path points to the driver file in the IBM App Connect Enterprise installation location, as shown in the following example.
- b. In the **Description** field, type a meaningful description of the database. This field is for information only and does not affect the connection.
- c. In the **Database** field, type the name of the database to which you want to connect by default. If you do not specify a value, the default value is the database that is defined by your system administrator for each user.
- d. In the **NetworkAddress** field, type the network address of your Sybase ASE server (this address is required for local and remote databases). Specify an IP address or server name, in the following format:

*Your Sybase server name or IP address*,*Your Sybase port number*

For example:

Sybaseserver,5000

You can also specify the IP address directly; for example:

199.226.224.34,5000

You can find the port number in the Sybase interfaces file, which is named interfaces.

e. Accept the default values shown in the sample odbc.ini file for all the other entries in the stanza.

```
;# Sybase Stanza
[MYSYBASEDB]
Driver=/usr/opt/IBM/mqsi/11.0.0.2/server/ODBC/drivers/lib/UKase95.so
Description=DataDirect ODBC Sybase Wire Protocol
Database=SYBASEDB1
ApplicationUsingThreads=1
```
EnableDescribeParam=1 OptimizePrepare=1 SelectMethod=0 NetworkAddress=my-machine.hursley.ibm.com:4100 SelectUserName=1 ColumnSizeAsCharacter=1 EnableSPColumnTypes=2 LoginTimeout=0 TimestampTruncationBehavior=1 XAConnOptBehavior=3

If you want to use a UNICODE UTF8 Sybase data source, add the following line to the end of your Sybase stanza:

Charset=UTF8

#### **For remote access to an SQL Server database**

For all platforms:

- a. In the **Driver** field, add the IBM App Connect Enterprise installation location to complete the fully qualified path to the driver shown in the sample odbc.ini file.
- b. In the **Description** field, type a meaningful description of the database. This field is for information only and does not affect the connection.
- c. In the **Database** field, type the name of the database to which you want to connect by default. If you do not specify a value, the default value is the database that is defined by your system administrator for each user.
- d. In the **HostName** field, type the name or IP address of the server to which you want to connect.
- e. In the **PortNumber** field, type the number of the port of the server listener.
- f. To specify a named instance of SQL Server, replace the **HostName** and **PortNumber** lines with HostName=*Your SQLServer Machine Name*\*Your SQLServer Instance Name*
- g. Accept the default values shown in the sample odbc.ini file for all the other entries in the stanza.

```
;# UNIX to SQLServer stanza
[MYSQLSERVERDB]
Driver=/usr/opt/IBM/mqsi/11.0.0.2/server/ODBC/drivers/lib/UKsqls95.so
Description=DataDirect ODBC SQL Server Wire Protocol
Database=SQLSERVERDB
HostName=my-machine.hursley.ibm.com
PortNumber=1433
AnsiNPW=1
LoginTimeout=0
QueryTimeout=0
;# To specify a named instance of SQL Server replace the HostName and PortNumber
 lines with
;# HostName=<Your SQLServer Machine Name>\<Your SQLServer Instance Name>
;# To use Integrated Windows Authentication, reinstate the following line:
;# AuthenticationMethod=9
```
;# Domain=<Your Windows Domain Name>

h. If you want to use Integrated Windows Authentication (IWA) for access to the remote SQL Server database, reinstate and complete the lines at the end of the stanza.

#### **For an Informix database:**

- a. In the **Driver** field, add the full path of your Informix Client library.
- b. In the **Description** field, type a meaningful description of the database. This field is for information only and does not affect the connection.
- c. In the **ServerName** field, type the name of the Informix IDS server.
- d. In the **Database** field, type the name of the database to which you want to connect by default. If you do not specify a value, the default value is the database that is defined by your system administrator for each user.

For example, on AIX:

```
;# Informix Stanza
[MYINFORMIXDB]
Driver=/opt/IBM/informix/lib/cli/iclit09b.so
Description=IBM Informix ODBC Database
ServerName=my-machine
Database=MYDB
```
#### **For a solidDB database:**

For all platforms except Linux on POWER and Linux on Z:

#### **Client side**

#### **odbc.ini file**

- a. In **Driver**, add the full path of your solidDB Client library.
- b. In **Description**, type a meaningful description of the database. This field is for information only and does not affect the connection.
- c. In **Database**, type the name of the database to which you want to connect by default. If you do not specify a value, the default value is the database that is defined by your system administrator for each user.

For example, on AIX:

;# SolidDB Stanza [SOLID\_DB] Driver=/opt/solidDB/bin/soca5x6465.so Description=IBM Solid DB ODBC database Note: all additional information is ignored.

#### **solid.ini file**

- a. This configuration file is located in the directory that is referenced by the environment variable SOLIDDIR.
- b. The solid.ini mapping is from the data source name (as defined in ODBCINI) to the solidDB connection string.
- c. The connection string takes the form <logical name of the driver> = <physical solidDB connect string>.
- d. The Physical connection string specifies the:
	- Protocol
	- Machine name or IP address
	- Port number to use

For example, on AIX:

[Data Sources] SOLIDDB\_DB=tcp my\_aix\_system 1964

#### **Server side**

#### **solid.ini file**

- a. This configuration file is located in the installation directory for solidDB.
- b. Set the Data Source as for the Client side solid.ini file.
- c. Set **Listen** to where the listener for the server is located.
- d. Set **CharPadding=yes** and **NumericPadding=yes** to turn on padding.

For example, on AIX:

```
[Data Sources] 
SOLIDDB_DB=tcp my_aix_system 1964
[COM]
Listen=tcpip 1964
[SQL]
CharPadding=yes
```
NumericPadding=yes

- 13. Ensure that you have edited all necessary parts of all of the relevant .ini files:
	- The [ODBC Data Source] stanza at the top of the odbc.ini file.
	- A stanza for each data source in the odbc.ini file.
	- The [ODBC] stanza at the end of the odbc.ini file.
	- Additionally, for solidDB, both the client and server-side solid.ini files.

If you do not configure all parts correctly, the ODBC DSNs do not work and the integration node is unable to connect to the database.

14. Optional: On AIX, database connect times can sometimes take marginally longer than on Linux platforms due to the IBM Integration ODBC Database Extender searching for unicode conversion libraries that do not typically exist on AIX. To prevent this automatic search, you can set the following property in the [ODBC] stanza of the odbcinst.ini file:

IconvEncoding=UCS-2

# **Results**

You have now configured database connections on Linux and AIX. You can check that the ODBC environment is configured correctly by running the **mqsicvp** command. For more information, see command.

### <span id="page-211-1"></span>*Setting your environment to support access to databases*

When you have configured your ODBC data source names (DSNs), you must also configure the environment so that you can issue console commands, and the integration node that you start can access the required database libraries. For example, if you have a DB2 database, you must add the DB2 client libraries to your library search path.

# **About this task**

1. On Windows platforms, the environment is typically set up for you when you install the database product, and no further action is required. However, some database managers provide a database profile that you must run to enable the connection from the integration node; for further information, see "Running database setup scripts before starting an [integration](#page-94-1) node" on page 83.

1. On Linux and UNIX systems, run a profile for each database you want to access. For example, on DB2 you must run db2profile; other database vendors have similar profiles. For further information, see "Running database setup scripts before starting an [integration](#page-94-1) node" on page 83.

# <span id="page-211-0"></span>**Enabling JDBC connections to the databases**

Configure connections to a database through a JDBC Providers policy.

# **About this task**

Use a JDBC connection from Java programs that are associated with a JavaCompute node or a userdefined node that is written in Java.

You must also set up JDBC connections if your message flows include graphical data maps with one or more database transforms to be run from a Mapping node, or if they include DatabaseRetrieve or DatabaseRoute nodes.

If you configure a JDBC type 4 connection from an application running on a Linux, UNIX, or Windows system, you can configure your integration node and queue manager to include interactions with the databases in globally-coordinated transactions. On z/OS, JDBC connections can be coordinated only by the integration node.

The information provided in this section is independent of whether your operating systems, integration nodes, integration servers, queue managers, and databases operate in 32-bit or 64-bit mode, except where stated.

When you write Java classes for a JavaCompute node or a user-defined node, your code must comply with the following restrictions:

- Do not include any code that performs a COMMIT or a ROLLBACK function.
- Do not close the connection to the database. The integration node manages all connections, and closes a connection if it is idle for approximately one minute, or if the message flow completes.

To configure JDBC type 4 connections:

- 1. Set up your JDBC provider [definition](#page-212-0).
- 2. Optional: [Set up security](#page-194-1).

3. Optional: If your integration node is running on a Windows system, authorize access to [JDBCProvider](#page-215-0) [resources](#page-215-0).

# **What to do next**

If you have been following the instructions in "Working with [databases"](#page-1141-0) on page 1130 or Mapping database content, the next task is "Setting up a JDBC provider for type 4 [connections"](#page-212-0) on page 201.

When you have completed configuration of the databases, add or modify Java code in your JavaCompute or user-defined nodes to access the database that is identified in the JDBC Providers policy.

# <span id="page-212-0"></span>*Setting up a JDBC provider for type 4 connections*

Use a JDBC Providers policy to configure a JDBC provider service.

# **Before you begin**

- See the following information: "Creating an [integration](#page-125-0) node" on page 114.
- Create the database by following the database documentation.

# **About this task**

When you include a DatabaseRetrieve, DatabaseRoute, JavaCompute, Mapping, or Java user-defined node in a message flow, and interact with a database in that node, the integration server must establish a connection with the database to fulfill the operations that are performed by the node. You must define a JDBC Providers policy to provide the integration server with the information that it needs to complete the connection.

**Important:** When naming your JDBC Providers policy, consider the following requirements:

- If you want to use your JDBC Providers policy with a JavaCompute node, or with a Java userdefined node, the name of your policy must match the *datasourceName* parameter in the getJDBCType4Connection(), provided that the policy is in the default policy project. If the policy is not in the default policy project, you must specify the policy and policy project name in the format {*policyProjectName*}:*PolicyName*.
- If you want to use your JDBC Providers policy with a Mapping node, the name of your policy must match the database name that is used by the database transforms in your Graphical Data Map. For each database transform, the database name is determined by the database definition (.dbm file) in the Data Design project that was used to create the map. The JDBC Providers policy must be deployed in the default policy project; for more information, see ["Configuring](#page-340-0) a default policy project" on page 329.
- If you want to use your JDBC Providers policy with a DatabaseRetrieve node, or with a DatabaseRoute node, the name of your policy must match the value of the *Data source name* property of the node. The JDBC Providers policy must be deployed in the default policy project; for more information, see ["Configuring](#page-340-0) a default policy project" on page 329.

A JDBC Providers policy supports connections to one database only; you must create a policy for each database that your nodes or Java applications connect to.

To set up a JDBC provider for type 4 connections, complete the following steps.

# **Procedure**

1. Identify the type of database for which you require a JDBC Providers policy.

Supported JDBC drivers and databases are shown in IBM App Connect [Enterprise](https://www.ibm.com/support/pages/node/6456781) system [requirements;](https://www.ibm.com/support/pages/node/6456781) support for globally coordinated (XA) transactions is restricted on some platforms and for some databases.

2. Use the Policy editor in the IBM App Connect Enterprise Toolkit to create a JDBC Providers policy and choose the template for your chosen database type (see ["Creating](#page-338-0) policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on page 327).

3. The template provides some default values, but you must change some of them to create a viable definition.

For example, the Database name property is mandatory, but is initially empty (see JDBC Providers policy (JDBCProviders)).

The following values and order of preference are used by the integration server to substitute the user ID and password in the pattern:

- a. First, on all platforms: The user ID and password that you have set for the specific database, by using the **mqsisetdbparms** and specifying the database in the **-n** parameter.
- b. Second, on all platforms: The user ID and password that you have set for all other databases, by using the **mqsisetdbparms** and specifying jdbc::JDBC in the **-n** parameter.
- c. Third, the values are platform-specific:
	- i) On Windows: The integration node service ID and password that you specified on the **mqsicreatebroker** command.
	- ii) On Linux and UNIX: The user ID mqsiUser and password \*\*\*\*\*\*\*\* (these values are fixed).
- 4. When you have created your JDBC Providers policy, you must deploy it to any integration server where you will deploy the message flows that will use this policy. You can deploy the policy project directly to an integration server.

# **What to do next**

If required, set up security for the JDBC connection, set up the environment to include the JDBC Providers policy in globally coordinated transactions, or both.

# *Configuring a JDBC type 4 connection for globally coordinated transactions*

If you want the database that you access through a JDBC type 4 connection to participate in globally coordinated transactions, set up the appropriate environment.

# **Before you begin**

Set up your JDBC provider [definition](#page-212-0).

# **About this task**

On distributed systems, an IBM MQ queue manager associated with the integration node performs the transaction manager role, which means that IBM App Connect Enterprise requires access to IBM MQ when processing messages. For more information about using IBM MQ with IBM App Connect Enterprise, see ["Installing](#page-107-1) IBM MQ" on page 96.

Updates that you make to a database across a JDBC type 4 connection can be coordinated with other actions taken within the message flow, if you set up the resources to support coordination.

Complete the following steps:

1. Check that the definition of your JDBC Providers policy is appropriate for coordinated transactions.

For example, to set up the required JDBC classes:

- For DB2, set **JDBC type 4 data source class name** to com.ibm.db2.jcc.DB2XADataSource and **JDBC driver class name** to com.ibm.db2.jcc.DB2Driver.
- For Oracle, set **JDBC type 4 data source class name** to oracle.jdbc.xa.client.OracleXADataSource and **JDBC driver class name** to oracle.jdbc.OracleDriver.

Consult your database administrator or the documentation provided by your database supplier, to confirm that all the JDBC Providers policy properties are set appropriately. For example, a database supplier might require secure access if it is participating in coordinated transactions.

- 2. Define the switch file and the database properties:
	- a) The JDBC switch file is supplied by IBM App Connect Enterprise, and uses static XA registration (see "Configuring databases for global coordination of [transactions"](#page-715-0) on page 704).
	- b)

On Linux and UNIX systems, open the qm.ini file for the integration node queue manager with a text editor. Add the following stanza for each database:

```
XAResourceManager:
 Name=Database_Name
 SwitchFile=JDBCSwitch
 XAOpenString=JDBC_DataSource
 ThreadOfControl=THREAD
```
*Database\_Name* is the database name (DSN) of the database defined to the JDBC Providers policy.

JDBCSwitch is a fixed generic name that represents the switch file for XA coordination. Use this value, or another single fixed value, in each stanza; the specific switch file that the queue manager uses is defined by the symbolic links you create in the next step.

*JDBC\_DataSource* is the identifier of the JDBC Providers policy.

Define a stanza for each database (DSN) that you connect to from this integration server. You must create separate definitions even if the DSNs resolve to the same physical database. Therefore, you must have a stanza for each JDBC Providers policy that you have defined, because each service can define the properties for a single database.

#### c)

On Windows, open IBM MQ Explorer and select the queue manager, for example BROKERQM.

Open the **XA resource manager** page, and modify the attributes to create the definition of the database. The attributes are the same as those shown for Linux and UNIX; **Name**, **SwitchFile**, **XAOpenString**, and **ThreadofControl**. Leave the additional attribute, **XACloseString**, blank.

Enter *JDBCSwitch* in **SwitchFile**.

- 3. Set up queue manager access to the switch file:
	- a)

On Linux and UNIX systems, create a symbolic link to the switch files that are supplied in your *install\_dir*/server/lib directory.

*install\_dir* is the directory to which you installed IBM App Connect Enterprise. The default location for this directory is *install\_dir*/ace-12.0.*n*.0/server on Linux, or /opt/IBM/ mqsi/12.0.*n*.0/server on UNIX systems. The default directory includes the version, release, modification, and fix of the product, in the format v.r.m.f (version.release.modification.fix).

Set up links in the /var/mqm/exits64 directory. The file name for all platforms is libJDBCSwitch.so.

Specify the same name of the switch file, JDBCSwitch or your own value, in the /exits64 directory. For example, on AIX:

ln -s *install\_dir*/server/lib/libJDBCSwitch.so /var/mqm/exits64/JDBCSwitch

#### b)

On Windows, copy the JDBCSwitch32.dll file from the *install\_dir*\server\bin directory to the \exits subdirectory in the IBM MQ installation directory, and rename the file to JDBCSwitch.dll. Then, copy the JDBCSwitch.dll file from the *install\_dir*\server\bin directory to the \exits64 subdirectory in the IBM MQ installation directory.

- 4. Configure the message flow that includes one or more nodes that access databases that are to participate in a globally coordinated transaction.
	- a) Open an IBM App Connect Enterprise Toolkit session.
	- b) Switch to the Integration Development perspective.
	- c) Add the message flow that includes the node or nodes that connect to the database that is to participate in a globally coordinated transaction to a new or existing BAR file.
	- d) Build the BAR file.
	- e) Click the **Configure** tab, select the message flow that you have added, and select the **Coordinated Transaction** check box.

# **What to do next**

If your integration node is running on Windows, authorize the queue manager to access resources that are associated with the JDBC Providers policy (see "Authorizing access to JDBC type 4 [JDBCProvider](#page-215-0) resources on [Windows"](#page-215-0) on page 204).

If you have been following the instructions in "Working with [databases"](#page-1141-0) on page 1130, the next task is "Configuring ODBC connections for globally coordinated [transactions"](#page-719-0) on page 708 (optional).

# <span id="page-215-0"></span>*Authorizing access to JDBC type 4 JDBCProvider resources on Windows*

Authorize the integration node and queue manager to access shared resources that are associated with the JDBCProvider. This task is required only if you want the database updates to be included in globally coordinated transactions on Windows systems.

# **Before you begin**

Set up your JDBC provider [definition](#page-212-0).

# **About this task**

On distributed systems, an IBM MQ queue manager provides the coordinated transaction support, which means that IBM App Connect Enterprise must have access to IBM MQ when it is processing the messages in the flow. For more information about using IBM MQ with IBM App Connect Enterprise, see ["Installing](#page-107-1) IBM MQ" on [page](#page-107-1) 96.

When the queue manager coordinates transactions, both queue manager and integration node access shared memory to control a connection to the databases with which the message flow interacts. Therefore, they require the same access control of the shared memory. One method to achieve this control is to use the same ID for the integration node service ID and the queue manager administrative ID.

If you specified an existing queue manager when you created the integration node, check that its administrative ID is the same ID as the one used for the service ID of the integration node. If the ID is not the same, change the queue manager ID to be the same as the integration node service ID.

Complete the following steps on the Windows system on which the integration node is running:

# **Procedure**

- 1. Click **Start** > **Run** and enter dcomcnfg. The Component Services window opens.
- 2. In the left pane, expand **Component Services** > **Computers** > **My Computer** and click **DCOM Config**.
- 3. In the right pane, right-click the IBM MQ service labeled **IBM MQSeries Services**, and click **Properties**.
- 4. Click the **Identity** tab.
- 5. Select **This user** and enter the user ID and password for the integration node service ID to associate that ID with the queue manager.
- 6. Click **OK** to confirm the change.

### *Enabling data encryption for a JDBC connection*

Encryption of JDBC connection is managed by parameters passed to the third party JDBC client jars that are supplied by the JDBC provider. You can use the IBM App Connect Enterprise JDBC Providers policy or a vendor-specific configuration file to pass the parameters.

# **About this task**

Encryption parameters are specific to a JDBC provider. Refer to the documentation issued by your JDBC provider for the details of the Java encryption parameters that you require in your runtime environment.

To enable data encryption for a JDBC connection, follow the instructions in one of the following sections:

- "Using the IBM App Connect Enterprise JDBC Providers policy to enable data [encryption](#page-216-0) for JDBC [connections](#page-216-0) " on page 205
- "Using a [vendor-specific](#page-217-0) configuration file to enable data encryption for JDBC connections " on page [206](#page-217-0)

**Note:** You can also use either method to apply extra environment parameters for a JDBC connection; for example, when you configure JDBC with SSL, or with a high availability and scalability feature such as Oracle RAC. SSL setup requires additional steps and these are described in ["Setting](#page-2646-1) up a public key [infrastructure"](#page-2646-1) on page 2635.

<span id="page-216-0"></span>*Using the IBM App Connect Enterprise JDBC Providers policy to enable data encryption for JDBC connections*

# **About this task**

For information about how policies are used to enable JDBC connections, see ["Enabling JDBC](#page-211-0) [connections](#page-211-0) to the databases" on page 200.

The encryption parameters are set in the **environmentParms** property of the JDBC Providers policy; the property applies extra parameters to the JDBC connection URL.

In the example described in this section, the Oracle JDBC thin client is used to explain how to configure IBM App Connect Enterprise to enable the encryption features in the JDBC client JARs. The following parameters are set to enable encryption of data between IBM App Connect Enterprise and an Oracle database:

- ORACLE.NET.ENCRYPTION\_CLIENT=REQUIRED
- ORACLE.NET.ENCRYPTION\_TYPES\_CLIENT(AES256)
- ORACLE.NET.CRYPTO\_CHECKSUM\_CLIENT=REQUIRED
- ORACLE.NET.CRYPTO\_CHECKSUM\_TYPES\_CLIENT=(SHA256,SHA1)

This configuration method is particularly suitable when there is a limited set of parameters, or when different parameters need to be customized for multiple JDBC Providers policies.

# **Procedure**

Complete the following step:

• Set the encryption parameters as name-value pairs separated by a semicolon by issuing the **mqsichangeproperties** command. For example:

```
mqsichangeproperties integrationNodeName -c JDBCProviders -o Oracle -n environmentParms 
-v
 oracle.net.encryption_client=REQUIRED;oracle.net.encryption_types_client=AES256;oracle.net.crypto_checksum_client=REQUIRED;oracle.crypto_checksum_types_client=SHA256,SHA1
```
<span id="page-217-0"></span>*Using a vendor-specific configuration file to enable data encryption for JDBC connections*

# **About this task**

Alternatively, you can use a vendor-specific configuration file that contains the encryption parameters. The location of this file is specified by a JVM system property that is runtime environment of the integration server. Update the JDBC Providers policy to refer to the relevant part of the configuration file.

The encryption parameters can be set as stanzas in an Oracle configuration file called TNSNAMES.ORA. The location of the configuration file is made available to an integration server by using a Java system property.

# **Procedure**

Complete the following steps:

- Make the location of the configuration file available and issue the **mqsichangeproperties** command to update **serverName**:
	- a. Make available the location of the configuration file to the integration server by specifying a Java system property on the **mqsichangeproperties** command. For example:

```
mqsichangeproperties integrationNodeName -e integrationServerName -o ComIbmJVMManager 
-n jvmSystemProperty -v "-Doracle.net.tns_admin=Location of TNSNAMES.ORA file"
```
b. Issue the **mqsichangeproperties** command to update the **serverName** property of the JDBC Providers policy to specify the name of the Oracle Net service in the TNSNAMES.ORA file. For example:

```
mqsichangeproperties integrationNodeName -c JDBCProviders -o Oracle -n serverName
-v Name of Oracle Net service
```
# **Support for Unicode and DBCS data in databases**

You can manipulate Unicode Standard version 3.0 data in suitably configured databases, using ESQL, in nodes that access databases through ODBC. Support for the manipulation of Unicode data is not available for nodes that access databases through JDBC.

IBM App Connect Enterprise does not support DBCS-only columns in tables that are defined in databases; therefore, the following data types are not supported through ODBC or JDBC connections:

- NCHAR, NVARCHAR, NVARCHAR2, NCLOB (on Oracle)
- NCHAR, NVARCHAR, NTEXT, UNICHAR, UNIVARCHAR (on Sybase)
- NCHAR, NVARCHAR (on Informix)

GRAPHIC, VARGRAPHIC, LONGVARGRAPHIC, and DBCLOB data type support on DB2 is provided for App Connect Enterprise with the following limitations:

• Using the DB2 string functions with Unicode data can return unexpected results. For more information, see "Unicode string [functions](#page-218-0) in DB2" on page 207.

Support for Unicode is available only for the generally-supported versions of the following database managers:

- IBM DB2 for Windows, Linux, UNIX, and z/OS operating systems.
- Oracle
- Microsoft SQL server
- Sybase Adaptive Server Enterprise (ASE)

For information about the versions of databases supported, see IBM App Connect [Enterprise](https://www.ibm.com/support/pages/node/6456781) system [requirements](https://www.ibm.com/support/pages/node/6456781).

Support for the manipulation of Unicode data is not available for nodes that access databases that use JDBC; for example, DatabaseRetrieve and DatabaseRoute.

If you are using DB2:

- On Windows, Linux, and UNIX operating systems, your database must be created with code set utf-8.
- On all platforms, DB2 returns the lengths of strings in bytes, rather than characters; this response has implications for the behavior of string length-related ESQL functions.

Some functions might fail, or function differently, when processed by the database. See ["Unicode](#page-218-0) string [functions](#page-218-0) in DB2" on page 207 for further information.

If you are using Oracle:

- Your database must be created with NLS\_CHARACTERSET of AL32UTF8.
- Your ODBC data source definition must include the setting ColumnSizeAsCharacter=1.

On UNIX and Linux platforms, this setting must be included in the appropriate stanza in the ODBC ini files.

On Windows platforms, this string value must be added to the ODBC data source key in the registry.

See "Enabling ODBC [connections](#page-195-0) to the databases" on page 184 for further information.

• For 32-bit connections, you must set the variable NLS\_LANG in the App Connect Enterprise environment to the value <yourlanguage>\_<yourterritory>.AL32UTF8.

if you are using Microsoft SQL server:

- You must use NCHAR, NVARCHAR, and NTEXT data types for your column definitions.
- For App Connect Enterprise on UNIX and Linux platforms, your ODBC data source definition must include the setting ColumnSizeAsCharacter=1; this setting must be included in the appropriate stanza in the ODBC .ini files.

If you are using Sybase ASE:

- The default character set of your ASE server must be UTF-8.
- Your ODBC data source definition must include the settings ColumnSizeAsCharacter=1 and CharSet=UTF8.

On UNIX and Linux platforms, this setting must be included in the appropriate stanza in the ODBC .ini files.

On Windows platforms, this string value must be added to the ODBC data source key in the registry.

See "Enabling ODBC [connections](#page-195-0) to the databases" on page 184 for further information.

#### <span id="page-218-0"></span>*Unicode string functions in DB2*

When you use string functions in ESQL expressions, certain parameters refer to character positions or counts.

For example, with the SUBSTRING function, coding:

SUBSTRING('Hello World!' FROM 7 FOR 4)

results in the string Worl because 7 refers to the seventh character position, and 4 refers to four characters.

If the string Hello World! is represented in an ASCII code page, the seventh *byte* of that representation is the seventh character. However, in other code pages or encoding schemes (for example, some Unicode representations) the seventh character could start at byte 13, and 4 characters can occupy 8 bytes.

IBM App Connect Enterprise correctly handles this situation; that is, the numeric parameters and results of these string functions always refer to *characters* and not the bytes used to represent them.

In some situations, IBM App Connect Enterprise delegates expressions to a database engine for processing. For example, if there is a WHERE clause, in a SELECT function, applied to a database data source, the database is passed the WHERE clause if it can interpret all the functions in the expression.

If there are functions that are not supported by the database, IBM App Connect Enterprise passes only those parts of the expression that can be interpreted, retrieves an unfiltered record set, and performs the remaining filtering itself.

DB2 string functions use *byte* indexing and not *character* indexing. Therefore, for Unicode data, the meaning of certain functions differs from the IBM App Connect Enterprise functions, even though they can be 'interpreted'.

Characters in Unicode UTF8 representation, for example, can occupy from 1-4 bytes, so that the seventh character can start anywhere from byte 7 to byte 25.

The following string functions are affected:

- INSERT function
- LEFT function
- LENGTH function
- OVERLAY function
- POSITION function
- RIGHT function
- SPACE function
- SUBSTRING function

These functions either take numeric parameters, or return numeric results that refer to indexes, or counts, of characters in a string.

When expressions involving these functions are passed to the DB2 database, and Unicode string data is manipulated in the database, the results can be unexpected, or an error might occur.

This error might also occur if, for example, an expression of this type is passed directly to the database by using the PASSTHRU function. In this situation, you could modify each expression yourself, as necessary, for the target database.

It is not possible to systematically modify expressions to avoid this problem and IBM App Connect Enterprise does not attempt to do so.

If the Unicode strings do not use any characters that, in UTF8 representation, occupy more than 1 byte each, the functions perform correctly.

# <span id="page-219-0"></span>**Configuring properties to connect to external resources**

You can use policies to prepare the environment for external resources, or change connection details for external resources.

# **About this task**

The following topics describe how to prepare your environment to connect to external resources.

# **Configuring for Enterprise Information Systems**

You can use policies to enable the WebSphere Adapters nodes in the integration node runtime environment to connect with Enterprise Information Systems such as SAP, Siebel, and PeopleSoft.

# **About this task**

The following topics describe how to prepare the environment to connect to Enterprise Information Systems, and how to change the connection details for adapters without the need to redeploy them.

# <span id="page-220-0"></span>*Preparing the environment for WebSphere Adapters nodes*

Before you can use the WebSphere Adapters nodes, you must set up the IBM App Connect Enterprise runtime environment so that you can access the Enterprise Information System (EIS).

# **Before you begin**

Read ["WebSphere](#page-1061-0) Adapters nodes" on page 1050.

# **About this task**

To enable the WebSphere Adapters nodes in the IBM App Connect Enterprise runtime environment, configure the integration server with the location of the EIS provider JAR files and native libraries. (On Windows, the location of the JAR files cannot be a mapped network drive on a remote Windows computer; the directory must be local or on a Storage Area Network (SAN) disk.)

The integration server configuration file (server.conf.yaml) contains a section for connector providers, which defines the location of the required JAR files and native libraries, as you can see in the following example:

```
ConnectorProviders:
 SAPConnectorProvider:
 jarsURL: default_Path # Set to the absolute path containing the SAP JCo JARs
 nativeLibs: default_Path # Set to the absolute path containing the SAP JCo libraries
```
By default, the location is set to default\_Path, which indicates that the JAR files and libraries can be found in the integration server's shared-classes directory.

# **Procedure**

To configure the integration server with the location of required JAR files and libraries, complete the following steps.

- 1. The WebSphere Adapters nodes require libraries from the EIS vendors. For more information on how to obtain and use these libraries, see ["Developing](#page-1117-0) message flows that use WebSphere Adapters" on page [1106](#page-1117-0).
- 2. Use a YAML editor to open the server.conf.yaml file, then find the ConnectorProviders section. For more information, see "Configuring an integration server by modifying the [server.conf.yaml](#page-183-0) file" on [page](#page-183-0) 172.
- 3. Set the jarsURL property to the absolute path where the JAR files are stored.
- 4. Set the nativeLibs property to the absolute path where the native libraries are stored.
- 5. Save the server.conf.yaml file.

# **What to do next**

When you have set up the environment for the WebSphere Adapters nodes, you can perform the preparatory tasks that are listed in ["Developing](#page-1117-0) message flows that use WebSphere Adapters" on page [1106](#page-1117-0).

# <span id="page-220-1"></span>*Changing connection details for SAP adapters*

SAP nodes can get SAP connection details from either the adapter component or a policy. By using a policy, you can change the connection details for adapters without the need to redeploy the adapters. To pick up new values when a policy is created or modified, you must restart the integration server where the adapter is deployed.

# **Before you begin**

• Read ["WebSphere](#page-1061-0) Adapters nodes" on page 1050 and ["Overriding](#page-335-0) properties at run time with policies" on [page](#page-335-0) 324 for background information.

# **About this task**

Use the SAP Connection policy to change connection details for an SAP adapter. The SAP node reads all connection properties from the adapter component that it is configured to use. If a SAP Connection policy exists with the same name as the node's **Primary adapter component** property, the node uses the values that are defined in that policy to override the corresponding properties from the adapter. If any properties on the policy are set to an empty string, the values that are configured in the .inadapter or .outadapter file are used. The properties of the SAP policy are described in SAP Connection policy (SAPConnection).

# **Procedure**

To use a policy to change connection details at run time, complete the following steps:

- 1. Use the Policy editor in the IBM App Connect Enterprise Toolkit to create a policy and select **SAP Connection** as the policy type (see "Creating policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on [page](#page-338-0) 327).
- 2. Ensure that the name of the policy is the same as the name that is specified by the Primary adapter component property on the SAPInput or SAPRequest node (without the .inadapter or .outadapter suffix).
- 3. Set the appropriate properties in the policy for the settings that you want to use at run time.

The default value for most properties in the policy is an empty string, which indicates that behavior is controlled by the .inadapter or .outadapter file for those properties. For more information, see SAP Connection policy (SAPConnection).

4. Deploy this policy in the default policy project for the integration server before you start the associated message flow.

For information about configuring a default policy project, see ["Configuring](#page-340-0) a default policy project" on [page](#page-340-0) 329.

# *Changing connection details for Siebel adapters*

Siebel nodes can get Siebel connection details from either the adapter component or a policy. By using a policy, you can change the connection details for adapters without the need to redeploy the adapters. To pick up new values when a policy is created or modified, you must restart the integration server where the adapter is deployed.

# **Before you begin**

• Read ["WebSphere](#page-1061-0) Adapters nodes" on page 1050 and ["Overriding](#page-335-0) properties at run time with policies" on [page](#page-335-0) 324 for background information.

# **About this task**

Use the Siebel Connection policy to change connection details for a Siebel adapter. The Siebel node reads all connection properties from the adapter component that it is configured to use. If a Siebel Connection policy exists with the same name as the node's **Primary adapter component** property, the node uses the values that are defined in that policy to override the corresponding properties from the adapter. If any properties on the policy are set to an empty string, the values that are configured in the .inadapter or .outadapter file are used. The properties of the Siebel policy are described in Siebel Connection policy (SiebelConnection).

You can also connect to different versions of Siebel by creating an EIS Siebel Providers policy and setting the location of the appropriate library files (see ["Connecting](#page-1136-0) to different versions of Siebel" on page [1125](#page-1136-0)).

# **Procedure**

To use a policy to change connection details at run time, complete the following steps:

- 1. Use the Policy editor in the IBM App Connect Enterprise Toolkit to create a policy and select **Siebel Connection** as the policy type (see "Creating policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on [page](#page-338-0) 327).
- 2. Ensure that the name of the policy is the same as the name that is specified by the Primary adapter component property on the SiebelInput or SiebelRequest node (without the .inadapter or .outadapter suffix).
- 3. Set the appropriate properties in the policy for the settings that you want to use at run time.

The default value for most properties in the policy is an empty string, which indicates that behavior is controlled by the .inadapter or .outadapter file for those properties. For more information, see Siebel Connection policy (SiebelConnection).

4. Deploy this policy in the default policy project for the integration server before you start the associated message flow.

For information about configuring a default policy project, see ["Configuring](#page-340-0) a default policy project" on [page](#page-340-0) 329.

# *Changing connection details for PeopleSoft adapters*

PeopleSoft nodes can get PeopleSoft connection details from either the adapter component or a policy. By using a policy, you can change the connection details for adapters without the need to redeploy the adapters. To pick up new values when a policy is created or modified, you must restart the integration server where the adapter is deployed.

# **Before you begin**

• Read ["WebSphere](#page-1061-0) Adapters nodes" on page 1050 and ["Overriding](#page-335-0) properties at run time with policies" on [page](#page-335-0) 324 for background information.

# **About this task**

Use the PeopleSoft Connection policy to change connection details for a PeopleSoft adapter. The PeopleSoft node reads all connection properties from the adapter component that it is configured to use. If a PeopleSoft Connection policy exists with the same name as the node's **Primary adapter component** property, the node uses the values that are defined in that policy to override the corresponding properties from the adapter. If any properties on the policy are set to an empty string, the values that are configured in the .inadapter or .outadapter file are used. The properties of the PeopleSoft policy are described in PeopleSoft Connection policy (PeopleSoftConnection).

# **Procedure**

To use a policy to change connection details at run time, complete the following steps:

- 1. Use the Policy editor in the IBM App Connect Enterprise Toolkit to create a policy and select **PeopleSoft Connection** as the policy type (see "Creating policies with the IBM App Connect [Enterprise](#page-338-0) [Toolkit"](#page-338-0) on page 327).
- 2. Ensure that the name of the policy is the same as the name that is specified by the Primary adapter component property on the PeopleSoftInput or PeopleSoftRequest node (without the .inadapter or .outadapter suffix).

3. Set the appropriate properties in the policy for the settings that you want to use at run time.

The default value for most properties in the policy is an empty string, which indicates that behavior is controlled by the .inadapter or .outadapter file for those properties. For more information, see PeopleSoft Connection policy (PeopleSoftConnection).

4. Deploy this policy in the default policy project for the integration server before you start the associated message flow.

For information about configuring a default policy project, see ["Configuring](#page-340-0) a default policy project" on [page](#page-340-0) 329.

# *Changing connection details for JD Edwards adapters*

JDEdwards nodes can get JD Edwards EnterpriseOne connection details from either the adapter component or a policy. By using a policy, you can change the connection details for adapters without the need to redeploy the adapters. To pick up new values when a policy is created or modified, you must restart the integration server where the adapter is deployed.

# **Before you begin**

• Read ["WebSphere](#page-1061-0) Adapters nodes" on page 1050 and ["Overriding](#page-335-0) properties at run time with policies" on [page](#page-335-0) 324 for background information.

# **About this task**

Use the JDEdwards Connection policy to change connection details for a JD Edwards adapter. The JD Edwards node reads all connection properties from the adapter component that it is configured to use. If a JDEdwards Connection policy exists with the same name as the node's **Primary adapter component** property, the node uses the values that are defined in that policy to override the corresponding properties from the adapter. If any properties on the policy are set to an empty string, the values that are configured in the .inadapter or .outadapter file are used. The properties of the JD Edwards policy are described in JDEdwards Connection policy (JDEdwardsConnection).

# **Procedure**

To use a policy to change connection details at run time, complete the following steps:

- 1. Use the Policy editor in the IBM App Connect Enterprise Toolkit to create a policy and select **JD Edwards Connection** as the policy type (see "Creating policies with the IBM App Connect [Enterprise](#page-338-0) [Toolkit"](#page-338-0) on page 327).
- 2. Ensure that the name of the policy is the same as the name that is specified by the Primary adapter component property on the JDEdwardsInput or JDEdwardsRequest node (without the .inadapter or .outadapter suffix).
- 3. Set the appropriate properties in the policy for the settings that you want to use at run time.

The default value for most properties in the policy is an empty string, which indicates that behavior is controlled by the .inadapter or .outadapter file for those properties. For more information, see JDEdwards Connection policy (JDEdwardsConnection).

4. Deploy this policy in the default policy project for the integration server before you start the associated message flow.

For information about configuring a default policy project, see ["Configuring](#page-340-0) a default policy project" on [page](#page-340-0) 329.

# <span id="page-224-0"></span>*Configuring EIS connections to expire after a specified time*

You can configure connections to SAP, Siebel, and PeopleSoft to expire after a specified time by using a policy.

# **About this task**

You can use the Connection idle timeout property on a policy to control the number of connections to SAP, Siebel and PeopleSoft by closing connections that have not been used for a specified time.

# **Procedure**

- 1. Use the Policy editor in the IBM App Connect Enterprise Toolkit to create a policy and select an appropriate policy type, such as **SAP Connection** (see ["Creating](#page-338-0) policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on page 327).
- 2. Ensure that the name of the policy is the same as the name that is specified by the Primary adapter component property on the message flow node that you want to override.

Specify the name of the policy project and the policy on the message flow node in the format {*policyProjectName*}:*PolicyName*.

3. Set the Connection idle timeout property on the policy to the number of seconds for which the connection can be idle before it is closed.

The default value for this property is 0 (zero) seconds, indicating that no timeout occurs. Note that new connections to SAP are opened with different user IDs; therefore do not set this property to zero if you are using identity propagation.

4. Deploy this policy before you start the associated message flow.

# **Advanced configuration properties when using IBM Sterling Connect:Direct nodes**

CDInput and CDOutput nodes can get connection details and staging directories in conjunction with a policy.

# **Before you begin**

• Read "IBM Sterling [Connect:Direct](#page-964-0) overview and concepts" on page 953 for background information.

# **About this task**

Use the Connect:Direct Server policy to change connection details for an IBM Sterling Connect:Direct node (see Connect:Direct Server policy (CDServer)).

Use the following scenarios as examples of how you use the staging directories.

### **Procedure**

• **What should I do if I have IBM App Connect Enterprise and IBM Sterling Connect:Direct on the same machine, and want the files to be staged for output within the IBM App Connect Enterprise work path?**

You need not set any of the properties; the default settings allow this to happen.

- **Output**
	- a) **What should I do if I have IBM App Connect Enterprise and IBM Sterling Connect:Direct on the same machine but want to use a specified location to create files for output?**

Set the Integration node path to staging directory property on the policy to the location that you want. You do not need to set the Connect:Direct path to staging

directory property, because IBM App Connect Enterprise assumes this to be the same as the Integration node path to staging directory.

#### b) **Can I have IBM App Connect Enterprise and IBM Sterling Connect:Direct on separate machines?**

You can, but you must ensure that both machines have:

- Access to the same shared file system.
- The same timezone setting.

As IBM Sterling Connect:Direct does not support NFS file systems on z/OS, this configuration does not work on z/OS

c) **Can I have this shared file system mounted at different places on my IBM App Connect Enterprise and IBM Sterling Connect:Direct machines for platforms other than Windows?**

Set the Integration node path to staging directory property to be the location where it is mounted on the IBM App Connect Enterprise machine, and the Connect:Direct path to staging directory property to where it is mounted on the IBM Sterling Connect:Direct machine.

#### d) **Can I have this shared file system mounted at different places on my IBM App Connect Enterprise and IBM Sterling Connect:Direct machines for Windows platforms?**

You must use the \\hostname\directory path syntax to the shared drive, rather than a mapped drive letter. In addition, the user ID that is accessing the \\hostname\directory path (the IBM App Connect Enterprise or IBM Sterling Connect:Direct user ID, depending on which one is running on Windows), must have full (write) access to the file system, using the same password.

Set the Integration node path to staging directory to be the location where it is mounted on the IBM App Connect Enterprise machine, and the Connect:Direct path to staging directory to where it is mounted on the IBM Sterling Connect:Direct machine.

#### • **Input**

#### a) **Can I process files in the CDInput node if the IBM App Connect Enterprise and receiving Connect:Direct server are on different machines?**

You can, but you must ensure that both machines have access to the same shared file system and the same time zone setting.

As IBM Sterling Connect:Direct does not support NFS file systems on z/OS, this configuration does not work on z/OS

#### b) **Can I have this shared file system mounted at different places on my IBM App Connect Enterprise and IBM Sterling Connect:Direct machines for platforms other than Windows?**

Set the Integration node path to input directory property to be the location where it is mounted on the IBM App Connect Enterprise machine, and the Connect:Direct path to input directory property to where it is mounted on the IBM Sterling Connect:Direct machine.

#### c) **Can I have this shared file system mounted at different places on my IBM App Connect Enterprise and IBM Sterling Connect:Direct machines for Windows platforms?**

You must use the UNC path syntax to the shared drive, rather than a mapped drive letter. In addition, the user ID that is accessing the UNC path (the IBM App Connect Enterprise or IBM Sterling Connect:Direct user ID, depending on which one is running on Windows), must have full (write) access to the file system, using the same password.

Set the Integration node path to input directory property to be the location where it is mounted on the IBM App Connect Enterprise machine, and the Connect:Direct path to input directory property to where it is mounted on the IBM Sterling Connect:Direct machine.

# **Configuring for IMS**

You can enable the IMS nodes in the integration node runtime environment to connect with the IMS system.

# **About this task**

The following topics describe how to prepare the environment to connect to the IMS system, and how to change the connection details without the need to redeploy your message flow.

### <span id="page-226-1"></span>*Preparing the environment for IMS nodes*

Before you can use the IMS nodes, you must set up the runtime environment so that you can access the IMS system.

# **Before you begin**

Read "IBM Information [Management](#page-1157-0) System (IMS)" on page 1146.

# **About this task**

Complete the following steps to ensure that IBM App Connect Enterprise can connect to the IMS system.

# **Procedure**

- 1. Ensure that IMS Connect is installed and started on the IMS system.
- 2. Use the **mqsisetdbparms** command to set security details in the integration server store.

For example, to associate a user ID and password pair with an IMS Connect connection, run the **mqsisetdbparms** command as shown:

**mqsisetdbparms** -w c:\workdir\ACEServ1 -n ims::mySecurityIdentity -u myuserid -p mypassword

# **Preparing the environment for IBM MQ File Transfer Edition nodes**

Prepare the file system and queue managers, and determine the name of the integration node agent.

# **About this task**

Information about file transfers is held on storage queues that are controlled by IBM MQ, so you must install IBM MQ on the same computer as your integration node if you want to use the capabilities provided by the FTEInput and FTEOutput nodes. For information about installing and using IBM MQ with IBM App Connect Enterprise, see ["Installing](#page-107-1) IBM MQ" on page 96.

- ["Preparing](#page-226-0) the file system" on page 215
- ["Preparing](#page-227-0) the queue manager" on page 216
- "Setting the [coordination](#page-227-1) queue manager" on page 216
- "Naming [integration](#page-228-0) servers" on page 217
- ["Determining](#page-229-0) the agent name" on page 218

# <span id="page-226-0"></span>*Preparing the file system*

IBM App Connect Enterprise uses a location in its work path to store transfers to remote agents. It uses another location as the default directory for received files. The high-level directory path for both locations is:

• *workpath*/common/FTE

Ensure that enough space is available here for files that you will transfer to and from the integration node by IBM MQ File Transfer Edition.

# <span id="page-227-0"></span>*Preparing the queue manager*

Storage queues that hold file transfer information are owned by the queue manager that is specified on the integration node, and you specify this queue manager by using the **-q** property of the **mqsicreatebroker** command; see "Creating an [integration](#page-125-0) node" on page 114 and command.

You must also create the system queues required by the FTEInput and FTEOutput nodes; see ["Creating](#page-110-0) the default system queues on an IBM MQ queue [manager"](#page-110-0) on page 99. A set of IBM MQ script (MQSC) commands is also provided, to enable you to create artifacts that are required by the agent and coordination manager; for more information, see "Scripts to create artifacts [required](#page-229-1) for IBM MQ File [Transfer](#page-229-1) Edition" on page 218.

# <span id="page-227-1"></span>*Setting the coordination queue manager*

When a message flow that contains a IBM MQ File Transfer Edition node is deployed to an integration server, an agent is automatically created and started in that integration server. By default, the agent uses the queue manager that is specified on the integration node as the coordination queue manager.

- If the queue manager specified on the integration node is being used as the coordination queue manager, the integration node configures it as a coordination queue manager.
- If you are using a different queue manager as the coordination queue manager, refer to the [WebSphere](http://www.ibm.com/support/knowledgecenter/SSEP7X_7.0.4/) File Transfer Edition product [documentation](http://www.ibm.com/support/knowledgecenter/SSEP7X_7.0.4/) for information about how to configure it as a coordination queue manager.

Unless you have previously defined the coordination queue manager, the agent is temporary; it is deleted when the flow is undeployed or the integration node is stopped. This behavior is acceptable in a test environment. However, for production, the administrator must specify the coordination queue manager for the integration server. Specifying a coordination queue manager has the following effects:

Ensures that the correct queue manager is used when the agent is created.

Makes the agent permanent. If a coordination queue manager has been defined, the agent is deleted only after you undefine the coordination queue manager (for example, by setting it to an empty string), and restart the integration server.

A warning is written to the log if the coordination queue manager is not changed from the default.

The following state diagram illustrates how the presence of nodes and a defined coordination queue manager affect the state of the agent.

![](_page_228_Figure_0.jpeg)

Use one of the following methods to set the coordination queue manager.

# <span id="page-228-0"></span>*Naming integration servers*

# **About this task**

The integration server name is used to form the queue name for IBM MQ File Transfer Edition queues. Consequently, the names of your integration servers must conform to the rules for naming IBM MQ objects. You cannot deploy a flow that contains a IBM MQ File Transfer Edition node unless this requirement is met. Permitted characters are:

- Uppercase A-Z
- Lowercase a-z (but there are restrictions on the use of lowercase letters for z/OS console support)

On systems using EBCDIC Katakana you cannot use lowercase characters.

- Numerics 0-9
- Period (.)
- Forward slash (/)
- Underscore (\_)
- Percent sign (%)

See the IBM MQ product [documentation](https://www.ibm.com/support/knowledgecenter/SSFKSJ/com.ibm.mq.helphome.doc/product_welcome_wmq.htm) online for full details of naming requirements.

# <span id="page-229-0"></span>*Determining the agent name*

# **About this task**

To send a file to a given integration server, users need to know the name of the agent that the integration node creates. The agent name is derived from *IntegrationNode*.*IntegrationServer*, and is not configurable. The total name length is limited to 28 characters, with a maximum 12 characters for the integration node name, and 15 characters for the integration server. Integration node and integration server names longer than these limits are truncated to form the agent name. The name must be a valid format for generating MQ Series queue name. Ensure that:

- The integration node name is 12 characters or fewer (or at least unique in the first 12 characters).
- The integration server names are 15 characters or fewer (or at least unique in the first 15 characters).
- The integration node and integration servers do not contain any characters that are invalid for queue names.
- The *integrationnode*.*integrationserver* tuples are all unique, even if case is ignored.

The value used is written to the event log in message BIP3358. Use one of the following methods to determine the agent name.

# **Procedure**

Optional: Use the **mqsireportproperties** command.

For example, to display the FTE agent name for integration server FTESAMPLE in integration node INODE:

**mqsireportproperties** INODE -e FTESAMPLE -o FTEAgent -n agentName

If the agent has been created, the command returns the agent name. If the agent has not been created, the command returns an empty string.

### <span id="page-229-1"></span>*Scripts to create artifacts required for IBM MQ File Transfer Edition*

IBM MQ script (MQSC) commands for use if IBM App Connect Enterprise cannot create all the required artifacts, or you want to create them yourself.

# **Queues for the FTE agent**

Before running the following command, replace *Agent name* with the name of your FTE agent; see ["Determining](#page-229-0) the agent name" on page 218.

```
DEFINE QLOCAL(SYSTEM.FTE.COMMAND.Agent name) +
DEFPRTY(0) +
 DEFSOPT(SHARED) +
 GET(ENABLED) +
MAXDEPTH(5000) +
MAXMSGL(4194304) +
MSGDLVSQ(PRIORITY) +
 PUT(ENABLED) +
RETINTVL(999999999) +
 SHARE +
NOTRIGGER +
USAGE(NORMAL) +
REPLACE
DEFINE QLOCAL(SYSTEM.FTE.DATA.Agent name) +
DEFPRTY(0) +
 DEFSOPT(SHARED) +
 GET(ENABLED) +
MAXDEPTH(5000) +
MAXMSGL(4194304) +
```
MSGDLVSQ(PRIORITY) + PUT(ENABLED) + RETINTVL(999999999) + SHARE + NOTRIGGER + USAGE(NORMAL) + REPLACE DEFINE QLOCAL(SYSTEM.FTE.REPLY.*Agent name*) + DEFPRTY(0) + DEFSOPT(SHARED) + GET(ENABLED) + MAXDEPTH(5000) + MAXMSGL(4194304) + MSGDLVSQ(PRIORITY) + PUT(ENABLED) + RETINTVL(999999999) + SHARE + NOTRIGGER + USAGE(NORMAL) + REPLACE DEFINE QLOCAL(SYSTEM.FTE.STATE.*Agent name*) + DEFPRTY(0) + DEFSOPT(SHARED) + GET(ENABLED) + MAXDEPTH(5000) + MAXMSGL(4194304) + MSGDLVSQ(PRIORITY) + PUT(ENABLED) + RETINTVL(999999999) + SHARE + NOTRIGGER + USAGE(NORMAL) + REPLACE DEFINE QLOCAL(SYSTEM.FTE.EVENT.*Agent name*) + DEFPRTY(0) + DEFSOPT(SHARED) + GET(ENABLED) + MAXDEPTH(5000) + MAXMSGL(4194304) + MSGDLVSQ(PRIORITY) + PUT(ENABLED) + RETINTVL(999999999) + SHARE + NOTRIGGER + USAGE(NORMAL) + REPLACE DEFINE QLOCAL(SYSTEM.FTE.AUTHAGT1.*Agent name*) + DEFPRTY(0) + DEFSOPT(SHARED) + GET(ENABLED) + MAXDEPTH(0) + MAXMSGL(0) + MSGDLVSQ(PRIORITY) + PUT(ENABLED) + RETINTVL(999999999) + SHARE + NOTRIGGER + USAGE(NORMAL) +

REPLACE DEFINE QLOCAL(SYSTEM.FTE.AUTHTRN1.*Agent name*) + DEFPRTY(0) + DEFSOPT(SHARED) + GET(ENABLED) + MAXDEPTH(0) + MAXMSGL(0) + MSGDLVSQ(PRIORITY) + PUT(ENABLED) + RETINTVL(999999999) + SHARE + NOTRIGGER + USAGE(NORMAL) + REPLACE DEFINE QLOCAL(SYSTEM.FTE.AUTHOPS1.*Agent name*) + DEFPRTY(0) + DEFSOPT(SHARED) + GET(ENABLED) + MAXDEPTH(0) + MAXMSGL(0) + MSGDLVSQ(PRIORITY) + PUT(ENABLED) + RETINTVL(999999999) + SHARE + NOTRIGGER + USAGE(NORMAL) + REPLACE DEFINE QLOCAL(SYSTEM.FTE.AUTHSCH1.*Agent name*) + DEFPRTY(0) + DEFSOPT(SHARED) + GET(ENABLED) + MAXDEPTH(0) + MAXMSGL(0) + MSGDLVSQ(PRIORITY) + PUT(ENABLED) + RETINTVL(999999999) + SHARE + NOTRIGGER + USAGE(NORMAL) + REPLACE DEFINE QLOCAL(SYSTEM.FTE.AUTHMON1.*Agent name*) + DEFPRTY(0) + DEFSOPT(SHARED) + GET(ENABLED) + MAXDEPTH(0) + MAXMSGL(0) + MSGDLVSQ(PRIORITY) + PUT(ENABLED) + RETINTVL(999999999) + SHARE + NOTRIGGER + USAGE(NORMAL) + REPLACE DEFINE QLOCAL(SYSTEM.FTE.AUTHADM1.*Agent name*) + DEFPRTY(0) + DEFSOPT(SHARED) + GET(ENABLED) + MAXDEPTH(0) +

MAXMSGL(0) + MSGDLVSQ(PRIORITY) + PUT(ENABLED) + RETINTVL(999999999) + SHARE + NOTRIGGER + USAGE(NORMAL) + REPLACE

# **Queues for the coordination queue manager**

DEFINE TOPIC('SYSTEM.FTE') TOPICSTR('SYSTEM.FTE') REPLACE ALTER TOPIC('SYSTEM.FTE') NPMSGDLV(ALLAVAIL) PMSGDLV(ALLAVAIL) DEFINE QLOCAL(SYSTEM.FTE) LIKE(SYSTEM.BROKER.DEFAULT.STREAM) REPLACE ALTER QLOCAL(SYSTEM.FTE) DESCR('Stream for WMQFTE Pub/Sub interface') \* Altering namelist: SYSTEM.QPUBSUB.QUEUE.NAMELIST \* Value prior to alteration: DISPLAY NAMELIST(SYSTEM.QPUBSUB.QUEUE.NAMELIST) ALTER NAMELIST(SYSTEM.QPUBSUB.QUEUE.NAMELIST) + NAMES(SYSTEM.BROKER.DEFAULT.STREAM+ ,SYSTEM.BROKER.ADMIN.STREAM,SYSTEM.FTE) \* Altering PSMODE. Value prior to alteration: DISPLAY QMGR PSMODE ALTER QMGR PSMODE(ENABLED) DEFINE QLOCAL(SYSTEM.FTE.DATABASELOGGER.REJECT) + DESCR('Messages rejected by the FTE database logger.') + DEFPRTY(0) + DEFSOPT(SHARED) + GET(ENABLED) + MAXDEPTH(999999999) + MAXMSGL(4194304) + MSGDLVSQ(PRIORITY) + PUT(ENABLED) + RETINTVL(999999999) + SHARE + NOTRIGGER + USAGE(NORMAL) + REPLACE DEFINE QLOCAL(SYSTEM.FTE.DATABASELOGGER.COMMAND) + DESCR('Command messages to control the FTE database logger.') + DEFPRTY(0) + DEFSOPT(SHARED) + GET(ENABLED) + MAXDEPTH(999999999) + MAXMSGL(4194304) + MSGDLVSQ(PRIORITY) + PUT(ENABLED) + RETINTVL(5000) + SHARE + NOTRIGGER + USAGE(NORMAL) + REPLACE

# <span id="page-233-1"></span>**Preparing the environment for callable flows**

To split message flow processing between different locations, you must set up secure data routing.

# **Before you begin**

Read the concept information in ["Callable](#page-502-0) message flows" on page 491.

# **About this task**

You can split message flows so that you do processing in different locations, such as IBM App Connect Enterprise and IBM App Connect on IBM Cloud, which can improve performance and promote reuse.

If you are splitting processing between IBM App Connect Enterprise and IBM App Connect on IBM Cloud, your flows communicate by using a Switch server and connectivity agents. The Switch server is a special kind of integration server that routes data. The connectivity agents contain the certificates that your flows require to communicate securely with the Switch server. The connectivity agents must be running in both the integration servers that are running on the integration node where you have deployed your flow.

The steps that you need to take to prepare your environment differ depending on whether you are splitting processing between different integration servers, or between IBM App Connect Enterprise and IBM Integration Bus on Cloud or IBM App Connect on IBM Cloud. For more information, see the following tasks.

# **Procedure**

To prepare the environment for callable flows, complete one of the following tasks.

- "Preparing the [environment](#page-233-0) to split processing between different integration servers" on page 222
- "Preparing the [environment](#page-236-0) to split processing between IBM App Connect Enterprise and IBM App [Connect](#page-236-0) on IBM Cloud" on page 225

# <span id="page-233-0"></span>*Preparing the environment to split processing between different integration servers*

When you split message flow processing between different integration servers, you must configure a data router and a connectivity agent. The integration servers can be running on different integration nodes.

# **Before you begin**

Read the concept information in ["Callable](#page-502-0) message flows" on page 491.

# **About this task**

When you split processing between different integration servers, your flows communicate securely by using a Switch server and connectivity agents. The Switch server is a special kind of integration server that routes data. The connectivity agents contain the certificates that your flows require to communicate securely with the Switch server. A connectivity agent must be running in each integration server where you have deployed message flows.

![](_page_234_Figure_0.jpeg)

If your callable flows and the flows that call them are *all* deployed on premises, you must create and configure the Switch server on premises. You must run a command that creates some configuration files. You use one of the configuration files to create the Switch server, and the other file to configure connectivity agents for each integration server where you have deployed callable flows or flows that call them. The steps for this procedure are given in this topic.

This on-premises scenario is supported on Windows and Linux only.

If you are splitting processing between IBM App Connect Enterprise and IBM App Connect on IBM Cloud, the Switch server is created and managed for you in the cloud. You must download an agent configuration file from the cloud, and use it to configure the on-premises connectivity agent for each integration server. For more information about configuring connectivity agents for use with IBM App Connect on IBM Cloud, see "Preparing the [environment](#page-236-0) to split processing between IBM App Connect Enterprise and IBM App [Connect](#page-236-0) on IBM Cloud" on page 225.

# **Procedure**

To prepare the environment to split processing between integration servers on premises, complete the following steps.

- 1. Start an IBM App Connect Enterprise command environment.
- 2. Create the required configuration files, by running the **iibcreateswitchcfg** command. You need to run the command in a directory for which you have permission to write. Alternatively, you can specify an output directory. For example, the following command creates the configuration files and saves them in the temp directory.

On Windows:

**iibcreateswitchcfg** /output c:\temp

On Linux:

**iibcreateswitchcfg** -output /temp

If this command is successful, you see the following responses:

```
Generated self signed certificate file 'c:\temp\adminClient.p12'
Generated switch configuration file 'c:\temp\switch.json'
```
Generated agentx configuration file 'c:\temp\agentx.json'

This command creates two JSON configuration files, and a certificate, which is reserved for future use. One file (switch.json) is used to create the Switch server. The other file (agentx.json) is used to configure the agent for each integration server where your flows are deployed.

3. Create the Switch server, by running the **iibswitch** command to use the configuration file (switch.json) that you created in step 2.

For example, on Windows:

**iibswitch** create switch /config c:\temp\switch.json

On Linux:

**iibswitch** create switch -c /temp/switch.json

If the command is successful, you see a "Successful command completion" response. The Switch server is created in a special integration node called ACESWITCH\_NODE\_V11.

4. Optional: To test that the Switch server is created and running, run the following command: **mqsilist** ACESWITCH\_NODE\_V11.

If the Switch server is running, you see the following response:

BIP1286I: Integration server 'IIBSWITCH\_SERVER' on integration node 'ACESWITCH\_NODE\_V11' is running.

5. Configure a connectivity agent for each integration server where you have deployed callable flows or flows that call them.

You can configure the agent by copying the configuration file, agentx.json (that you created in step 2), to the server's iibswitch/agentx directory.

- For an independent integration server: *work directory*/config/iibswitch/agentx
- For an integration server under an integration node: *\$MQSI\_WORKPATH*/ config/*Node\_name*/*Server\_name*/iibswitch/agentx

For each affected integration server, the agent should automatically establish a connection to the Switch server. For example, in the App Connect Enterprise console for an independent integration server you should see the following messages:

```
The connection agent for remote callable flows has established a connection to the Switch
 server with URL 'wss://localhost:9011'.
The integration server component 'agentx' has been started.
```
Similarly, in the Windows Application log, you should see the following messages for an integration server (N101ISAA) under an integration node (NODEIPL01):

```
( NODEIPL01.N101ISAA ) The connection agent for remote callable flows has established a
 connection to the Switch server with URL ''wss://localhost:9011''.
```
A connection agent for remote callable flows has been configured on this integration server. The connection agent has successfully connected to the Switch server.

No response required.

```
––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––-
( NODEIPL01.N101ISAA ) The integration server component ''agentx'' has been started.
```
The specified component has been started and is available for use.

No response required.

#### **Results**

A message flow that is deployed to one configured integration server can now communicate securely with a message flow on another configured integration server. For more information about developing these message flows, see "Developing [synchronously](#page-611-0) callable message flows" on page 600.

# <span id="page-236-0"></span>*Preparing the environment to split processing between IBM App Connect Enterprise and IBM App Connect on IBM Cloud*

When you split message flow processing between IBM App Connect Enterprise and IBM App Connect on IBM Cloud, you must configure a connectivity agent.

# **Before you begin**

These instructions assume that you have IBM App Connect Enterprise installed on premises, and that you have created an App Connect service in IBM Cloud.

# **About this task**

When you split processing between IBM App Connect Enterprise and IBM App Connect on IBM Cloud, your flows communicate by using a Switch server and connectivity agent. The Switch server, which routes data, is managed for you by IBM App Connect on IBM Cloud. The connectivity agent contains the certificates that your flows require to communicate securely with the Switch server. A connectivity agent must be running in the IBM App Connect Enterprise integration server where you have deployed your onpremises message flows.

![](_page_236_Figure_6.jpeg)

The Switch server is already created in IBM App Connect on IBM Cloud. You must download an agent configuration file from the cloud, and use it to configure the on-premises connectivity agent. Your callable flows use this agent to communicate with each other securely, through the Switch server.

To prepare the environment to split processing between IBM App Connect Enterprise and IBM App Connect on IBM Cloud, complete the following steps.

1.

In IBM App Connect on IBM Cloud, click **Callable flows** .

![](_page_237_Picture_4.jpeg)

If you have not configured callable flows before, the list will be empty.

2. Click **Connect callable flows**.

A dialog box opens to set up your agent.

3. Click **Download the configuration** and save the agent configuration file (agentx.json) to convenient location, and then use it to configure the on-premises integration servers.

Copying the agentx.json file, to the on-premises server's iibswitch/agentx directory.

- For an independent integration server: *work directory*/config/iibswitch/agentx
- For an integration server under an integration node: *\$MQSI\_WORKPATH*/ config/*Node\_name*/*Server\_name*/iibswitch/agentx

For each affected integration server, the agent should automatically establish a connection to the Switch server. For example, in the App Connect Enterprise console for an independent integration server you should see the following messages:

The connection agent for remote callable flows has established a connection to the Switch server with URL 'wss://ibm-sw-lfcxnlolwumbamsnq.eu-gb.ace.ibm.com:443/'. The integration server component 'agentx' has been started.

Similarly, in the Windows Application log, you should see the following messages for an integration server (N101ISAA) under an integration node (NODEIPL01):

( NODEIPL01.N101ISAA ) The connection agent for remote callable flows has established a connection to the Switch server with URL ''wss://ibm-sw-lfcxnlolwumbamsnq.eugb.ace.ibm.com:443/''.

A connection agent for remote callable flows has been configured on this integration server. The connection agent has successfully connected to the Switch server.

No response required.

––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––––- ( NODEIPL01.N101ISAA ) The integration server component ''agentx'' has been started.

The specified component has been started and is available for use.

No response required.

**Note:** If a message flow on one on-premises integration server calls a message flow on other onpremises integration servers, and one of those integration servers also uses the callable flows technique to interact with flows in IBM App Connect on IBM Cloud, you need to copy the downloaded agentx.json file to all those on-premises integration servers (so that they all continue to use the same Switch server, now on cloud). For example, consider the initial on-premises scenario where a flow on server A calls a flow on server B, with both servers configured with the local agentx.json (to use the on-premises Switch server). Later, a flow in IBM App Connect on IBM Cloud is added to call the flow on server B, so server B needs to be configured with the agentx.json downloaded from the cloud (to use the on-cloud Switch server). Also, to continue to use the same Switch server as server B, server A needs to be configured with the agentx.json downloaded from the cloud (to use the oncloud Switch server)

4. In IBM App Connect on IBM Cloud, you can check that the on-premises agent can connect to the Switch server in the cloud.

You can perform the following checks:

- Refresh the Callable flows page. This should list all the callable and calling flows on premises and on cloud; for example:
- In the **Connect callable flows** dialog, click **Test your agent**. This should return the number of onpremises agents found.

If the test is successful, close the dialog box.

# **Results**

The callable flows technique can be used between IBM App Connect Enterprise and IBM App Connect on IBM Cloud, and between integration servers in IBM App Connect Enterprise configured to use the oncloud Switch server.

For more information about developing these message flows, see "Developing [synchronously](#page-611-0) callable [message](#page-611-0) flows" on page 600.

# **Configuring for JMS**

You can use policies to configure IBM App Connect Enterprise for JMS.

### **About this task**

The following topics describe how to configure IBM App Connect Enterprise for JMS.

# <span id="page-238-0"></span>*Enabling a JMS provider's proprietary API*

Some JMS providers provide an alternative interface to the standard JMS specification for particular JMS API calls. In these cases, IBM supplies a Java class to interface with that proprietary API.

# **About this task**

For example, BEA WebLogic uses a component called a *Client Interposed Transaction Manager* to allow a JMS client to obtain a reference to the XAResource that is associated with a user transaction.

If the WebSphere IBM Integration JMS nodes use BEA WebLogic as the JMS provider, and the nodes must participate in a globally coordinated message flow, you must modify the policy properties that are associated with that vendor (see JMS Providers policy (JMSProviders)). The following table shows the properties that have been added to the policy for BEA WebLogic.

| JMS<br>provider | Property                       | Purpose                                                                                                                               | Default<br>value                                    |
|-----------------|--------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------|
| BEA_WebLogic    | Proprietary API<br>handler     | The<br>name<br>of<br>the<br>IBM supplied<br>Java<br>class<br>to<br>interface<br>with<br>a<br>JMS<br>provider's<br>proprietary<br>API. | com.ibm.broker.apihandler.<br>BEAWebLogicAPIHandler |
|                 | Proprietary API<br>attribute 1 | The<br>Initial<br>Context<br>Factory<br>class<br>name<br>for<br>the<br>vendor                                                         | weblogic.jndi.<br>WLInitialContextFactory           |
|                 | Proprietary API<br>attribute 2 | The<br>URL<br>of<br>the<br>WebLogic<br>bindings                                                                                       | URL JNDI bindings                                   |
|                 | Proprietary API<br>attribute 3 | The<br>DNS<br>name<br>of<br>the<br>JMS<br>server                                                                                      | Server<br>name                                      |

In the list of JMS provider policy templates, the name of the IBM supplied Java class is set to the default value for the Proprietary API handler property. Typically, you do not need to change this value, unless you are instructed to do so by an IBM Service team representative.

- Use the Policy editor to modify values of the properties for this JMS provider.
- If you have defined a JMS provider policy, set the value for the Proprietary API handler property manually.

# *Connecting to different versions of the same JMS provider*

To use different versions of the same JMS provider, create a policy for the JMS provider, and set the location of the JAR files to a unique path.

### **Procedure**

To connect to two versions of the same JMS provider (for example, JBoss), complete the following steps.

1. Create a separate JMS Providers policy for each version of the JMS provider.

For more information, see "Creating policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on page [327](#page-338-0).

2. Set the **Type 4 driver class JARs URL** property of the JMS Providers policy to a unique path.

For a description of the properties of the JMS Providers policy, see JMS Providers policy (JMSProviders).

### *Configuring the JMSInput node for batch message processing*

Configure JMS message flows to send a batch acknowledgment for receipt of non-transactional JMS messages.

# **About this task**

When the JMSInput node works in non-transactional mode, receipt and acknowledgment of messages take place in one step, followed by the message processing. In some scenarios, this acknowledgment response to the JMS server for each message might create an unacceptable level of network traffic. For example, using this messaging model to receive JMS messages across a wide area network that is already handling large volumes of traffic might result in non-optimal throughput rates for JMS messages.

The JMSInput node can acknowledge message receipt in batches rather than individually for nontransactional messages. Batch acknowledgment is enabled by using the JMS Providers policy properties **clientAckBatchSize** and **clientAckBatchTime**. You can set these properties separately, or use them together, to tune the number of messages that are received and processed by the node before an acknowledgment response is returned to the source JMS server.

#### **clientAckBatchSize**

This an integer value that represents the threshold number of messages received before the batch acknowledgment is sent.

#### **clientAckBatchTime**

This is an integer value that represents the length, in milliseconds, of a repeating interval. At the end of each interval a batch acknowledgment is sent for all unacknowledged non-transactional JMS messages that were received during the preceding interval.

A batch acknowledgment is also sent when:

- There are no more input messages on the JMS server
- An error occurs during message processing. In this case, all previous messages in the batch that were successfully processed are first acknowledged, before handling the error.
- The message flow stops.

To disable batch acknowledgment, set both **clientAckBatchSize** and **clientAckBatchTime** to 0.

# **Configuring for email**

You can use policies to enable the EmailOutput node and EmailInput node in the IBM App Connect Enterprise runtime environment to connect with email servers.

# **About this task**

The following topics describe how to prepare the environment to connect to email servers, and how to change the connection details without the need to redeploy your message flow.

- "Changing connection information for the [EmailOutput](#page-957-0) node" on page 946
- "Changing connection [information](#page-962-0) for the EmailInput node" on page 951

# <span id="page-240-2"></span>**Configuring properties for TCP/IP**

If you are deploying message flows that contain TCP/IP nodes, and those nodes use a policy, create and deploy your TCPIPClient or Server policies before the message flows are deployed.

# **Before you begin**

For background information about the TCP/IP transport, see "TCP/IP data [transfer"](#page-922-0) on page 911 and "Connection [management"](#page-928-0) on page 917.

# **Procedure**

• Create a TCPIPClient or TCPIPServer policy by using the Policy editor in the IBM App Connect Enterprise Toolkit, as described in "Creating policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on [page](#page-338-0) 327.

For more information about these policies, see TCPIP Client policy (TCPIPClient) and TCPIP Server policy (TCPIPServer).

# <span id="page-240-0"></span>**Configuring internal resources required by message flows**

You can use policies to configure the internal resources that are required by some message flows.

# **About this task**

The following topics describe how to configure the storage of events for certain message flow nodes.

# <span id="page-240-1"></span>**Configuring the storage of events for aggregation nodes**

You can use an Aggregation policy to control the storage of events for AggregateControl and AggregateReply nodes.

# **About this task**

Information about the state of in-flight messages is held on storage queues that are controlled by IBM MQ. The storage queues that hold the state information are owned by the queue manager that is associated with the integration server.

If you are using aggregation on an integration server that is managed by an integration node, you must install IBM MQ on the same computer as your integration node in order to use the capabilities that are provided by the aggregation nodes. If you are using aggregation on an independent integration server, you can use a remote default queue manager to control the system queues, without the need to install IBM MQ on the same machine as the integration server. Interactions between an independent integration server and IBM MQ can use a client connection to a remote queue manager, by using a default policy setting. For more information about using a remote default queue manager, see "Using a [remote](#page-761-0) default queue [manager"](#page-761-0) on page 750 and ["Configuring](#page-762-0) an integration server to use a remote default queue [manager"](#page-762-0) on page 751.

If the integration server has the necessary permissions to create the default system queues, they are created automatically when a flow containing aggregation nodes is deployed. If the default queues are not created automatically, you can create them manually by running the **iib\_createqueues** command, as described in "Creating the default system queues on an IBM MQ queue [manager"](#page-110-0) on page 99.

By default, the storage queues used by all aggregation nodes are:

- SYSTEM.BROKER.AGGR.CONTROL
- SYSTEM.BROKER.AGGR.REPLY
- SYSTEM.BROKER.AGGR.REQUEST
- SYSTEM.BROKER.AGGR.UNKNOWN
- SYSTEM.BROKER.AGGR.TIMEOUT

However, you can control the queues that are used by different aggregation nodes by creating alternative queues containing a *QueuePrefix*, and using an Aggregation policy to specify the names of those queues for storing events.

Follow these steps to specify the queues that are used to store event states, and to set the expiry time of an aggregation:

# **Procedure**

1. Create the storage queues to be used by the aggregation nodes.

The following queues are required:

- SYSTEM.BROKER.AGGR.*QueuePrefix*.CONTROL
- SYSTEM.BROKER.AGGR.*QueuePrefix*.REPLY
- SYSTEM.BROKER.AGGR.*QueuePrefix*.REQUEST
- SYSTEM.BROKER.AGGR.*QueuePrefix*.UNKNOWN
- SYSTEM.BROKER.AGGR.*QueuePrefix*.TIMEOUT

The *QueuePrefix* variable can contain any characters that are valid in an IBM MQ queue name, but must be no longer than eight characters and must not begin or end with a period (.). For example, SET1 and SET.1 are valid queue prefixes, but .SET1 and SET1. are invalid.

If you do not create the storage queues, IBM App Connect Enterprise creates the set of queues when the node is deployed; these queues are based on the default queues. If the queues cannot be created, the message flow is not deployed.

- 2. Create an Aggregation policy (see "Creating policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on [page](#page-338-0) 327).
	- a) You can create a policy to be used with either a specific aggregation or with all aggregations in an integration server. If the policy is to be used with a specific aggregation, create the policy with the same name as the name that you specify in the Aggregate name property on the AggregateControl and AggregateReply nodes.

To specify a default Aggregation policy for all message flows that are deployed to an integration server, set the **Aggregation** property in the server.conf.yaml file to the name of an Aggregation policy. For information about setting properties in the server.conf.yaml file, see "Configuring an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172. If the default policy is in the default policy project, you do not need to specify the name of the policy

project. If the default policy is in a non-default policy project, qualify the name of the policy with the name of the policy project in the format {*policyProjectName*}:*PolicyName*

- b) Set the **Queue prefix** property of the Aggregation policy to the required value (see Aggregation policy).
- c) Optional: Set the **Timeout** property of the Aggregation policy to control the expiry time of an aggregation.

If you delete the Aggregation policy, the storage queues are not deleted automatically when the policy is deleted, so you must delete them separately.

3. In the AggregateControl and AggregateReply nodes, ensure that the name of the Aggregation policy is the same as the name that is specified in the Aggregate name property on the **Basic** tab; for example, myAggregation.

If there is no Aggregation policy with the same name as the Aggregate name node property value, and if there is a default Aggregation policy specified in the server.conf.yaml file, that Aggregation policy is used instead.

# **What to do next**

The properties for the policy are not used by the integration server until you restart or redeploy the message flow, or restart the integration server.

# <span id="page-242-0"></span>**Configuring the storage of events for Collector nodes**

You can use a Collector policy to control the storage of events for Collector nodes.

# **About this task**

Information about the state of in-flight messages is held on storage queues that are controlled by IBM MQ. The storage queues that hold the state information are owned by the queue manager that is associated with the integration server.

If you are using message collections on an integration server that is managed by an integration node, you must install IBM MQ on the same computer as your integration node in order to use the capabilities that are provided by the Collector node. If you are using message collections on an independent integration server, you can use a remote default queue manager to control the system queues, without the need to install IBM MQ on the same machine as the integration server. Interactions between an independent integration server and IBM MQ can use a client connection to a remote queue manager, by using a default policy setting. For more information about using a remote default queue manager, see "Using a [remote](#page-761-0) default queue [manager"](#page-761-0) on page 750 and ["Configuring](#page-762-0) an integration server to use a remote default queue [manager"](#page-762-0) on page 751.

If the integration server has the necessary permissions to create the default system queues, they are created automatically when a flow that contains Collector nodes is deployed. If the default queues are not created automatically, you can create them manually by running the **iib\_createqueues** command, as described in "Creating the default system queues on an IBM MQ queue [manager"](#page-110-0) on page 99.

By default, the storage queues used by all Collector nodes are:

- SYSTEM.BROKER.EDA.EVENTS
- SYSTEM.BROKER.EDA.COLLECTIONS

These queues are also used by the Resequence node.

However, you can control the queues that are used by different Collector nodes by creating alternative queues that contain a *QueuePrefix* variable, and by using a Collector policy to specify the names of those queues for storing events.

Follow these steps to specify the queues that are used to store event states, and to set the expiry for the collection:

1. Create the storage queues to be used by the Collector node.

The following queues are required:

- SYSTEM.BROKER.EDA.*QueuePrefix*.EVENTS
- SYSTEM.BROKER.EDA.*QueuePrefix*.COLLECTIONS

The *QueuePrefix* variable can contain any characters that are valid in an IBM MQ queue name, but must be no longer than eight characters and must not begin or end with a period (.). For example, SET1 and SET.1 are valid queue prefixes, but .SET1 and SET1. are invalid.

If you do not create the storage queues, IBM App Connect Enterprise creates the queues when the node is deployed; these queues are based on the default queues. If the queues cannot be created, the message flow is not deployed.

- 2. Create a Collector policy (see "Creating policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on page [327](#page-338-0)).
	- a) You can create a policy to be used with either a specific collection or with all collections in an integration server. If you are creating a policy to be used with a specific collection, ensure that the name of the policy is the same as the name that you specify in the Policy property on the Collector node.

To specify a default Collector policy for all message flows that are deployed to an integration server, set the **Collector** property in the server.conf.yaml file to the name of a Collector policy. For information about setting properties in the server.conf.yaml file, see ["Configuring](#page-183-0) an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172. If the default policy is in the default policy project, you do not need to specify the name of the policy project. If the default policy is in a non-default policy project, qualify the name of the policy with the name of the policy project in the format {*policyProjectName*}:*PolicyName*

- b) Set the **Queue prefix** property of the Collector policy to the required value.
- c) Optional: Set the **Collection expiry** property of the Collector policy to an appropriate value (for example, 60).

If you delete a Collector policy, the storage queues are not deleted automatically when the policy is deleted, so you must delete them separately.

3. In the Collector node, if the policy is to be used for a specific collection, specify the name of the policy in the Policy property on the **Advanced** tab; for example, myCollectorService.

If you do not set the Policy property, and if there is a default Collector policy specified in the server.conf.yaml file, that policy is used instead.

# **What to do next**

The properties for the policy are not used by the integration server until you restart or redeploy the message flow, or restart the integration server.

# <span id="page-243-0"></span>**Configuring the storage of events for Resequence nodes**

You can use a Resequence policy to control the storage of events for Resequence nodes.

# **About this task**

Information about the state of in-flight messages is held on storage queues that are controlled by IBM MQ. The storage queues that hold the state information are owned by the queue manager that is associated with the integration server.

If you are using Resequence nodes on an integration server that is managed by an integration node, you must install IBM MQ on the same computer as your integration node in order to use the capabilities that are provided by the Resequence node. If you are using Resequence nodes on an independent integration server, you can use a remote default queue manager to control the system queues, without the need to install IBM MQ on the same machine as the integration server. Interactions between an independent

integration server and IBM MQ can use a client connection to a remote queue manager, by using a default policy setting. For more information about using a remote default queue manager, see "Using a [remote](#page-761-0) default queue [manager"](#page-761-0) on page 750 and ["Configuring](#page-762-0) an integration server to use a remote default queue [manager"](#page-762-0) on page 751.

If the integration server has the necessary permissions to create the default system queues, they are created automatically when a flow containing Resequence nodes is deployed. If the default queues are not created automatically, you can create them manually by running the **iib\_createqueues** command, as described in "Creating the default system queues on an IBM MQ queue [manager"](#page-110-0) on page 99.

By default, the storage queues used by all Resequence nodes are:

- SYSTEM.BROKER.EDA.EVENTS
- SYSTEM.BROKER.EDA.COLLECTIONS

These queues are also used by the Collector node.

However, you can control the queues that are used by different Resequence nodes by creating alternative queues that contain a *QueuePrefix* variable, and by using a Resequence policy to specify the names of those queues for storing events.

Follow these steps to specify the queues that are used to store event states, and to set the timeout and the start and end of the sequence:

# **Procedure**

1. Create the storage queues to be used by the Resequence node.

The following queues are required:

- SYSTEM.BROKER.EDA.*QueuePrefix*.EVENTS
- SYSTEM.BROKER.EDA.*QueuePrefix*.COLLECTIONS

The *QueuePrefix* variable can contain any characters that are valid in a IBM MQ queue name, but must be no longer than eight characters and must not begin or end with a period (.). For example, SET1 and SET.1 are valid queue prefixes, but .SET1 and SET1. are invalid.

If you do not create the storage queues, IBM App Connect Enterprise creates the set of queues when the node is deployed; these queues are based on the default queues. If the queues cannot be created, the message flow is not deployed.

- 2. Create a Resequence policy (see "Creating policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on [page](#page-338-0) 327).
	- a) You can create a policy to be used with either a specific sequence or with all sequences in an integration server. If you are creating a policy to be used with a specific sequence, ensure that the name of the policy is the same as the name that you specify in the Policy property on the Resequence node.

To specify a default Resequence policy for all message flows that are deployed to an integration server, set the **Resequence** property in the server.conf.yaml file to the name of a Resequence policy. For information about setting properties in the server.conf.yaml file, see ["Configuring](#page-183-0) an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172. If the default policy is in the default policy project, you do not need to specify the name of the policy project. If the default policy is in a non-default policy project, qualify the name of the policy with the name of the policy project in the format {*policyProjectName*}:*PolicyName*

- b) Set the **Queue prefix** property of the Resequence policy to the required value (see Resequence policy).
- c) Optional: Set the **Missing message timeout**, **Start of sequence**, and **End of sequence** properties of the Resequence policy.

If you delete the Resequence policy, the storage queues are not deleted automatically when the policy is deleted, so you must delete them separately.

3. In the Resequence node, if the policy is to be used for a specific sequence, specify the name of the policy on the **Advanced** tab; for example, myResequenceService.

If you do not set the Policy property, and if there is a default Resequence policy specified in the server.conf.yaml file, that policy is used instead.

#### **What to do next**

The properties for the policy are not used by the integration server until you restart or redeploy the message flow, or restart the integration server.

# <span id="page-245-0"></span>**Configuring the storage of events for timeout nodes**

You can use a Timer policy to control the storage of events for TimeoutNotification and TimeoutControl nodes.

# **About this task**

Information about the state of in-flight messages is held on storage queues that are controlled by IBM MQ. The storage queues that hold the state information are owned by the queue manager that is associated with the integration server.

If you are using TimeoutControl and TimeoutNotification nodes on an integration server that is managed by an integration node, you must install IBM MQ on the same computer as your integration node in order to use the capabilities that are provided by these nodes. If you are using TimeoutControl and TimeoutNotification nodes on an independent integration server, you can use a remote default queue manager to control the system queues, without the need to install IBM MQ on the same machine as the integration server. Interactions between an independent integration server and IBM MQ can use a client connection to a remote queue manager, by using a default policy setting. For more information about using a remote default queue manager, see "Using a remote default queue [manager"](#page-761-0) on page 750 and ["Configuring](#page-762-0) an integration server to use a remote default queue manager" on page 751.

If the integration server has the necessary permissions to create the default system queues, they are created automatically when a flow containing TimeoutControl or TimeoutNotification nodes is deployed. If the default queues are not created automatically, you can create them manually by running the **iib\_createqueues** command, as described in ["Creating](#page-110-0) the default system queues on an IBM MQ queue [manager"](#page-110-0) on page 99.

By default, the storage queue used by all timeout nodes is the SYSTEM.BROKER.TIMEOUT.QUEUE. However, you can control the queues that are used by different timeout nodes by creating alternative queues that contain a *QueuePrefix* variable, and by using a Timer policy to specify the names of those queues for storing events.

Follow these steps to specify the queue that is used to store event states:

# **Procedure**

1. Create the storage queue to be used by the timeout nodes.

The following queue is required:

• SYSTEM.BROKER.TIMEOUT.*QueuePrefix*.QUEUE

The *QueuePrefix* variable can contain any characters that are valid in an IBM MQ queue name, but must be no longer than eight characters and must not begin or end with a period (.). For example, SET1 and SET.1 are valid queue prefixes, but .SET1 and SET1. are invalid.

If you do not create the storage queue, IBM App Connect Enterprise creates the queue when the node is deployed; this queue is based on the default queue. If the queue cannot be created, the message flow is not deployed.

- 2. Create a Timer policy (see "Creating policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on page [327](#page-338-0)).
	- a) You can create a policy to be used with either specific timeout requests or with all timeout requests in an integration server. If the policy is to be used with specific timeout requests, create the policy with the same name as the Unique identifier property on the TimeoutNotification and TimeoutControl nodes.

To specify a default Timer policy for all message flows that are deployed to an integration server, set the **Timer** property in the server.conf.yaml file to the name of a Timer policy. For information about setting properties in the server.conf.yaml file, see ["Configuring](#page-183-0) an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172. If the default policy is in the default policy project, you do not need to specify the name of the policy project. If the default policy is in a non-default policy project, qualify the name of the policy with the name of the policy project in the format {*policyProjectName*}:*PolicyName*.

b) Set the **Queue prefix** property of the Timer policy to the required value (see Timer policy).

If you delete the Timer policy, the storage queue is not deleted automatically when the policy is deleted, so you must delete it separately.

3. In the TimeoutNotification and TimeoutControl nodes, ensure that the name of the Timer policy is the same as the name specified in the Unique Identifier property on the **Basic** tab; for example, myTimer. Specify the name of the policy project and the policy on the message flow node in the format {*policyProjectName*}:*PolicyName*. If there is no Timer policy with the same name as the Unique Identifier, and if there is a default Timer policy specified in the server.conf.yaml file, that Timer policy is used instead.

# **What to do next**

The properties for the policy are not used by the integration server until you restart or redeploy the message flow, or restart the integration server.

# <span id="page-246-0"></span>**Configuring the XPath cache**

The integration server XPath cache size might become a performance bottleneck for customers who use many XPath expressions. Altering the size of the XPath cache might improve message flow performance.

An integration server (or 'execution group' in WebSphere Message Broker Version 8.0 and earlier versions) keeps a cache of compiled XPath expressions to help reduce the processor usage of parsing and recreating XPath expressions that are used repeatedly during message flow execution. This cache is shared by all message flows within an integration server. The default size of this cache is 10000 elements, and this is expected to be sufficient for most customer configurations.

It might be necessary to alter the size of this cache for optimal message flow performance if hundreds or thousands of XPath expressions are created for each Message Flow invocation. In a highly multi-threaded environment where many XPath expressions are evaluated on each message flow invocation, it might be necessary to disable the cache to remove thread contention on the cache. From IBM Integration Bus Version 10.0 onwards, the XPath cache has its own resource manager **ComIbmXPathCache**; run the following command to return the status:

```
mqsireportproperties <INode> -e default -o ComIbmXPathCache -r
```
where *<INode>* is your integration node. The following output is an example of that returned from the command:

```
ComIbmXPathCache
 uuid='ComIbmXPathCache'
 userTraceLevel=''
 traceLevel=''
 userTraceFilter=''
 traceFilter=''
 vrmfIntroducedAt=''
 resourceGroup=''
 mode='enabled'
 maximumSize='10000'
```
The **maximumSize** property controls the maximum number of compiled XPath expressions that can be stored in the XPath cache. When the XPath cache reaches this limit of compiled XPath expressions, entries are evicted from the cache based on the following criteria:

- How often they were used.
- When they were last used.

You can change the value of the **maximumSize** property with the following command:

mqsichangeproperties *<INode>* -e default -o ComIbmXPathCache -n maximumSize -v 20000

The **minimumSize** property controls the minimum number of compiled XPath expressions that can be stored in the XPath cache. When the XPath cache reaches this number of compiled XPath expressions, the number of entries does not fall any lower when entries are evicted from the cache. You can change the value of the **minimumSize** property with the following command:

mqsichangeproperties *<INode>* -e default -o ComIbmXPathCache -n minimumSize -v 1000

The **currentSize** property reports the number of compiled XPath expressions that are stored in the XPath cache. This property is read-only, and must not be set with the **mqsichangeproperties** command.

The **mode** property controls whether the cache is enabled or disabled. When the cache is disabled, no XPath expressions are cached. This can improve performance in highly multi-threaded environments where each message flow invocation creates unique XPath expressions, which are only used once. To disable the cache, set the mode property to disabled. You can change the value of the **mode** property with the following command:

mqsichangeproperties *<INode>* -e default -o ComIbmXPathCache -n mode -v disabled

The **entryWarningThreshold** property controls how frequently activity log messages are emitted by the XPath cache as it grows in size. The XPath cache emits an activity log message that gives updates about the size of the cache whenever the size of the cache divided by the value of **entryWarningThreshold** equals 0. The default value of the **entryWarningThreshold** property is 1000 and is ten per cent of the default maximum size of the cache. The cache also emits an activity log message when the cache reaches the maximum size and a cache flush occurs. If the value of the **maximumSize** property is changed, the value of the **entryWarningThreshold** property might also need to be changed. You can change the value of the **entryWarningThreshold** property with the following command:

mqsichangeproperties *<INode>* -e default -o ComIbmXPathCache -n entryWarningThreshold -v 20

# <span id="page-247-0"></span>**Configuring monitoring event sources by using a monitoring profile**

You can create a monitoring profile to configure your message flows to emit monitoring events.

# **Before you begin**

Read the following topics:

- ["Monitoring](#page-2783-1) basics" on page 2772
- ["Configuring](#page-2799-0) monitoring for message flows" on page 2788

You must have a message flow that contains a node to which you want to add a monitoring event.

You can use XPath 1.0 expressions to configure a monitoring event.

To configure monitoring events by using a monitoring profile, complete the following tasks.

- 1. "Creating a [monitoring](#page-2804-0) profile" on page 2793
- 2. "Applying and activating a [monitoring](#page-2809-0) profile" on page 2798

# <span id="page-248-0"></span>**Changing locales**

You can change the locale for the system on which a runtime component is installed.

# **About this task**

The way in which you change the locale depends on the operating system:

- ["Changing](#page-248-1) your locale on Linux and UNIX systems" on page 237
- ["Changing](#page-250-0) your locale on Windows" on page 239

IBM App Connect Enterprise uses code page converters to support character sets from different environments. "Code page [converters"](#page-250-1) on page 239 describes what a code page converter is, and how to generate new converters.

# <span id="page-248-1"></span>**Changing your locale on Linux and UNIX systems**

You can change your system locale on UNIX and Linux systems.

# **About this task**

You can set environment variables to control the system locale. You can set these variables to be systemwide, or on a per-session basis:

#### **LC\_ALL**

Overrides all LC\_\* environment variables with the given value

#### **LC\_CTYPE**

Character classification and case conversion

#### **LC\_COLLATE**

Collation (sort) order

#### **LC\_TIME**

Date and time formats

#### **LC\_NUMERIC**

Non-monetary numeric formats

#### **LC\_MONETARY**

Monetary formats

#### **LC\_MESSAGES**

Formats of informative and diagnostic messages, and of interactive responses

# **LC\_PAPER**

Paper size

#### **LC\_NAME**

Name formats

#### **LC\_ADDRESS**

Address formats and location information

#### **LC\_TELEPHONE**

Telephone number formats

#### **LC\_MEASUREMENT**

Measurement units (Metric or Other)

#### **LC\_IDENTIFICATION**

Metadata about the locale information

#### **LANG**

The default value, which is used when either LC\_ALL is not set, or an applicable value for LC\_\* is not set

#### **NLSPATH**

Delimited list of paths to search for message catalogs

**TZ**

Time zone

LC\_MESSAGES and NLSPATH are the most important variables to the integration node. These variables define the language and location of response messages that the integration node uses. The integration node profile file, mqsiprofile, sets NLSPATH. Either you, or your system must set LC\_MESSAGES. The value set in LC\_MESSAGES must be a value that is installed on your machine and that the integration node recognizes. LC\_CTYPE is also important to the integration node because it defines the character conversion that the integration node performs when interacting with the local environment.

Before setting these variables, check that the language and code page are installed on your machine, and are supported by IBM App Connect Enterprise.

You can use the command **locale** to show your current locale. The command **locale -a** displays all the locales that are currently installed on the machine. Make sure that the locale you select for LANG and LC\_ALL is in the list that is returned by the command **locale -a**. The values that locale uses and returns are case sensitive, therefore copy them exactly when assigning them to an environment variable.

For information on languages and code pages supported by IBM App Connect Enterprise, see Supported code pages.

If you use common desktop environment (CDE), use this environment to set the locale instead of setting LANG and LC\_ALL directly. The NLSPATH variable respects either method.

For example, to set IBM App Connect Enterprise to run in a UTF-8 environment set the following values in the profile:

LANG=en\_US.utf-8 LC\_ALL=en\_US.utf-8

where en\_US sets the language, and utf-8 sets the code page.

When you start an integration node component, the locale of that component is inherited from the shell in which it is started. The integration node component uses the LC\_MESSAGES environment variable as the search path in the NLSPATH environment variable (LC\_MESSAGES is set when variable LC\_ALL is exported).

Messages are sent to the syslog in the code page set by this locale. If you have multiple integration node that write to this syslog, their messages are in the code page of the locale in which they were started, for example:

| locale | syslog<br>code<br>page | ccsid |
|--------|------------------------|-------|
| pt_BR  | iso8859-1              | 819   |
| pt_BR  | ibm-850                | 850   |
| pt_BR  | utf-8                  | 1208  |

Set the locale of the user ID that runs the syslog daemon to one that is compatible with the locales of all integration node that write to the syslog on that system, for example, utf-8. For compatibility, you can set the default locale. On Solaris, set the LANG and LC\_ALL variables in /etc/default/init. On AIX and Linux, these variables are in /etc/environment. This task is not required on HP-UX.

For full-time zone support in the integration node, set the TZ variable using Continent/City notation. For example set TZ to Europe/London to make London, England the time zone, or set it to America/New\_York to make New York, America the time zone.

If you want to add a new locale, refer to the operating system documentation for information about how to complete that task. If the code page of the new locale is not supported by IBM App Connect Enterprise you must add it by ["Generating](#page-251-0) a new code page converter" on page 240.

# <span id="page-250-0"></span>**Changing your locale on Windows**

Change your system locale on Windows to view objects and information in a different language or code page.

# **About this task**

Integration node are started as services on Windows, and are therefore influenced by the system locale. The command-line functions are influenced by the locale that is set for the current user. IBM App Connect Enterprise on Windows has all locale information installed by default. However, you might have to install additional locale packages, if prompted to do so by the Windows operating system.

To change locale, use one of the following methods:

- Install a locale-specific operating system.
- Alter the system or user locale by selecting *Regional Settings* in the Control Panel.

Messages are sent to the Event Log in the code page set by the current locale.

You can use the **chcp** command to change the active console code page. Enter the command at a command prompt; if you enter **chcp** without a parameter, it displays the current setting. If you enter it with a code page, it changes the locale to that code page.

For example, to check the current code page setting:

```
C:\>chcp
Active code page: 437
```
The current page is displayed (437 represents US-ASCII). If you want to change the value to GB18030, enter:

```
C:\>chcp 54936
Active code page: 54936
```
Before you use a code page, search for windows-*number* where *number* is the active code page you want to use in the list of Supported code pages. If the code page is not in the list, either use a code page that is in the list, or generate a new code page [converter](#page-251-0).

# <span id="page-250-1"></span>**Code page converters**

Integration nodes complete string operations in Universal Character Set coded in 2 octets (UCS-2). If incoming strings are not encoded in UCS-2, they are converted to UCS-2 on arrival.

The integration node uses international components for Unicode (ICU) code page converters to convert data. The Unicode [Consortium](http://www.unicode.org/) has further information on Unicode.

A code page converter is a mapping from the byte sequence in one code page to a serialized representation of UCS-2, known as UCS Transformation Format 16-bit form (UTF-16). A code page converter allows the integration node to create a UCS-2 representation of an incoming string.

When you handle UTF-16 data, CCSIDs 1200, 13488 and 17584 are treated differently to others. Traditionally, in ICU usage, the endian encoding of these CSSIDs was platform-specific, and IBM App Connect Enterprise uses an encoding parameter with these CSSIDs. You can specify the encoding parameter as MQENC\_INTEGER\_REVERSED to use these CCSIDs to explicitly produce little endian data. Consider this example of the use of a code page converter. A message comes in on a queue from z/OS, with the IBM MQ CCSID field set to 1047 (LATIN-1 Open Systems without euro). The integration node looks up ibm-1047 and uses the resulting converter to create a UCS-2 representation for internal use.

If you try to convert from a Unicode to a Non-Unicode character set, the following errors might occur:

- The target buffer is too small. This error causes a recoverable exception, which you can handle; alternatively, the message is rolled back.
- A code point in the source does not have an equivalent value in the target. At first, fallback mappings are attempted (for example, if you are converting to Japanese, a backslash (\) can be mapped to a yen (¥) if the conversion supplies it as a fallback mapping). If fallback mappings are not present, a recoverable exception is thrown. You can handle the exception, or the message is rolled back.

The MRM parser substitutes invalid code points with substitution characters.

IBM App Connect Enterprise currently supports the code pages that are listed in Supported code pages. If you need support for an additional code page, or if you require a different variant of a code page, you can extend the integration node to support this code page.

# <span id="page-251-0"></span>**Generating a new code page converter**

Generate a code page converter to handle conversions of data that belongs to a code page that is not in the default set of code pages that are provided by IBM App Connect Enterprise.

# **Before you begin**

- Read "Code page [converters"](#page-250-1) on page 239, which provides information about what a code page converter is, and about the code pages that IBM App Connect Enterprise supports.
- If you apply a fix pack to IBM App Connect Enterprise that increases the ICU version, recompile the code page converters that are used by IBM App Connect Enterprise message flows or the DFDL parser. (The ICU version is listed in the fix pack document on the IBM Support site.)

# **About this task**

This information is split into the following sections:

- "Making a new code page [converter"](#page-251-1) on page 240
- "Making the new code page converter available to IBM App Connect [Enterprise](#page-252-0) message flows" on page [241](#page-252-0)
- "Making the new code page [converter](#page-252-1) available to the DFDL parser" on page 241

# <span id="page-251-1"></span>*Making a new code page converter*

# **Procedure**

1. Create or find a mapping data file with the file extension .ucm for the converter that you require.

You can download .ucm files from the ICU [Character](http://site.icu-project.org/charts/charset) set mapping files archive. These mapping data files are available and can be modified without restriction.

An example mapping data file is ibm-1284\_P100-1996.ucm. (ICU is an external open source project, not an IBM tool.)

2. Rename the .ucm to a file name with the format ibm-*number*.ucm where *number* is a number that you choose to identify the code page. Make sure that this number is not already used in one of the Supported code pages.

For example, you could rename ibm-1284\_P100-1996.ucm to ibm-1284.ucm.

- 3. Go to ICU [downloads,](http://site.icu-project.org/download) download the source code and build binaries for your system. If you have problems building the converter, see the ICU user [guide](https://unicode-org.github.io/icu/userguide/).
- 4. Extract the files from the binary distribution archive into a temporary directory.
- 5. Copy the library and binary files to a directory in the environment PATH and LIBPATH. (Alternatively, copy the library and binary files to directory that is not temporary, and modify the environment PATH and LIBPATH to include this directory.)
- 6. One of the extracted files is makeconv.exe; use this **makeconv** tool to convert the mapping data file (.ucm files) into a binary converter file (.cnv file), by entering the following command:

**makeconv** *mapping\_file.ucm*

where *mapping\_file.ucm* is the mapping data file that you are using.

The name of the binary converter file that **makeconv** produces is:

*mapping\_file.cnv*

where *mapping\_file.cnv* is the name of the mapping data file that was converted.

To make the .cnv file for ibm-1284.ucm, use the following command:

makeconv ibm-1284.ucm

# <span id="page-252-0"></span>*Making the new code page converter available to IBM App Connect Enterprise message flows*

### **Procedure**

1. Copy the file with the file extension .cnv for the code page that you need, into a directory that IBM App Connect Enterprise can access.

The name and location of the file is of the form

*ibm-1284*.cnv

and is located in the *\$ICU\_DATA/icudt##<platform-suffix>* directory, where *icudt##* is the version of ICU, which you can find in the fix pack document on the IBM Support site; for example, *icudt51* for IBM Integration Bus version 10.0.0.11. *<platform-suffix>* is one of the following values:

- l for little-endian ASCII platforms
- b for big-endian ASCII platforms
- e for EBCDIC platforms
- 2. Optional: If you do not want the new code page converter to be in the same location as other ICU data, you must associate the broker with the new directory where the converter is stored (the directory added must contain the full path, not including the icudt48x subdirectory):
	- To create a new broker that is associated with the converter, include the **-c** parameter on the **mqsicreatebroker** command.
	- To affect all the products and the broker command-line tools that are using ICU, add the *directory* to the **ICU\_DATA** environment variable. If you have used the **mqsicreatebroker** command to specify the code page converter to be used, the broker ignores the **ICU\_DATA** value.

**Note:** To ensure consistent behavior in all components, modify the **ICU\_DATA** environment variable.

#### <span id="page-252-1"></span>*Making the new code page converter available to the DFDL parser*

### **Before you begin**

The DFDL component includes its own copy of the ICU libraries. This copy might be a different version level to those libraries used by IBM App Connect Enterprise. In this case, if the new code page is to be used for DFDL parsing, the new code page converter must also be copied into a specific location that can be accessed by DFDL. The DFDL component uses the environment variable **ICU\_DATA** as a root location

to search for convert tables. This environment variable should already have been set for you by running **mqsiprofile**.

# **Procedure**

1. Copy the new code page convert .cnv file to a subdirectory beneath the location that is specified in the **ICU\_DATA** environment variable. This subdirectory might need to be created, and its name must match the version of the ICU libraries that are supplied with the DFDL component.

For IBM App Connect Enterprise, the new code page converter file is copied into the \$ICU\_DATA/ icudt48<platform-suffix> directory, where the number 48 denotes the version of ICU (4.8) that IBM App Connect Enterprise uses.

To check if the level of ICU that is used by DFDL is different to that used by IBM App Connect Enterprise, complete one of the following tasks for your platform:

#### a)

On Linux and UNIX system, look under the following path to find a library name that starts with libicudata\*:

*<product installation path>*/dfdlc/lib

The numerical suffix to the file name denotes the ICU version.

b)

On Windows systems, look under the following path to find libraries with names that start with icudt\*:

*<product installation path>*\bin

Any libraries that have a numerical suffix that is not 48 are the DFDL ICU libraries, and the suffix denotes the ICU version.

2. If the ICU version that is used by the DFDL component within IBM App Connect Enterprise is not 48, a new subdirectory that is named *icudt<DFDL-icu-version><platform-suffix>* must be created under the \$ICU\_DATAdirectory.

For example: If ICU libraries with a suffix of 51 are found, then the new code page converter file for DFDL must be copied to *\$ICU\_DATA/icudt51<platform-suffix>* directory, where the *<platformsuffix>* is one of the following values:

- l for little-endian ASCII platforms
- b for big-endian ASCII platforms
- e for EBCDIC platforms

