# Part 3: IBM App Connect Enterprise 12.0 User Guide

**Navigation:** [Index](../index.md) | [Previous: Part 2 (Chapters 3-4)](part_02_IBM_Ace_Connect.md) | [Next: Part 4 (Chapters 6-7)](part_04_IBM_Ace_Connect.md)

## Contents of Part 3 (Chapter 5)
- Chapter 5: Administering IBM App Connect Enterprise

---

# <span id="page-254-0"></span>**Chapter 5. Administering IBM App Connect Enterprise**

Choose the method you prefer to activate and manage your integration nodes, integration servers, and associated resources.

# **About this task**

Administration of IBM App Connect Enterprise includes some or all of the following tasks, depending on your particular implementation, where you are running App Connect Enterprise (on premises or in the cloud), and the features that you are using:

- "Managing [integration](#page-254-1) nodes" on page 243
- "Managing [integration](#page-260-1) servers" on page 249
- "Managing [resources"](#page-282-0) on page 271
- "Managing deployed [resources"](#page-327-0) on page 316
- ["Overriding](#page-335-0) properties at run time with policies" on page 324
- "Viewing [administration](#page-341-0) activity in the admin log" on page 330
- ["Administering](#page-484-0) Java applications" on page 473
- "Changing the location of the IBM App Connect [Enterprise](#page-485-1) working directory " on page 474

These methods can be performed by using one or more of the administrative techniques supported by IBM App Connect Enterprise:

- The IBM App Connect Enterprise Toolkit
- The IBM App Connect Enterprise commands
- The IBM Integration API
- The Administration REST API
- The IBM App Connect Enterprise web user interface

For each task, the administrative techniques that you can use are identified.

# <span id="page-254-1"></span>**Managing integration nodes**

Work with your existing integration nodes to manage their connections and their active status by using the IBM App Connect Enterprise Toolkit, the IBM Integration API, or the command line.

# **About this task**

• ["Connecting](#page-256-0) to an integration node by using the Toolkit" on page 245

Connect to a remote integration node from the IBM App Connect Enterprise Toolkit.

• ["Connecting](#page-255-0) to an integration node by creating a .broker file" on page 244

Export connection details of an integration node to a .broker file, so that another user or another integration node can use them.

• "Starting and stopping an [integration](#page-258-0) node" on page 247

Start and stop an integration node from the IBM App Connect Enterprise Toolkit or by using the command line.

• "Deleting an [integration](#page-176-0) node" on page 165

Delete an integration node from the IBM App Connect Enterprise Toolkit or by using the command line.

You can also use the IBM Integration API to complete some of these actions. See ["Managing](#page-455-0) resources by using the IBM [Integration](#page-455-0) API" on page 444.

To learn more about creating and configuring integration nodes, see the topics in ["Configuring](#page-121-0) App Connect Enterprise to run on premises (on a physical or virtual [machine\)"](#page-121-0) on page 110.

# <span id="page-255-0"></span>**Connecting to an integration node by creating a .broker file**

View the schema and an example of a .broker file, which contains connection settings for a specific integration node.

Use a .broker file to define connection details for a specific integration node, including host, port, and optionally password and SSL security credentials. You can then share this stored connection information between different users and commands so that this information does not have to be typed manually each time. For example, you might specify a .broker file so that multiple users can connect to a remote integration node that has SSL enabled on its web administration port.

You can create a .broker file in a text editor by using the XML schema that is provided in this topic. You can reference the .broker file in the IBM App Connect Enterprise Toolkit, by using IBM App Connect Enterprise commands, and in the IBM Integration API.

You can also use a .broker file to define connection details for an independent integration server (which is an integration server that is not managed by an integration node).

The following **mqsi\*** commands can reference a .broker file, by using the **-n** parameter:

- **mqsicacheadmin**
- **mqsichangeflowmonitoring**
- **mqsichangeflowstats**
- **mqsichangeresourcestats**
- **mqsicreateexecutiongroup**
- **mqsicredentials**
- **mqsideleteexecutiongroup**
- **mqsideploy**
- **mqsilist**
- **mqsipushapis**
- **mqsireloadsecurity**
- **mqsireportflowmonitoring**
- **mqsireportflowstats**
- **mqsireportresourcestats**
- **mqsistartmsgflow**
- **mqsistopmsgflow**

A sample .broker file is as follows:

```
<?xml version="1.0" encoding="utf-8"?>
<IntegrationNodeConnectionParameters Version="11.0.0" host="localhost" listenerPort="4414"
 integrationNodeName="INODE" userName="user" password="password" useSsl="true"
 sslIncludeProtocols="TLSv1.2 "sslTrustStorePassword="password" sslTrustStorePath="c:\keystore
\my_keystore.jks" xmlns="http://www.ibm.com/xmlns/prod/ace/11" />
```
You can specify either IntegrationNodeConnectionParameters or broker as the root element in the .broker file. In the following example, the root element name is IntegrationNodeConnectionParameters.

This example enables an SSL connection to an integration node named INODE that is running on host 'localhost'. INODE uses port 4414 for its HTTPS web administration connections.

The .broker file is based on the following XML schema:

```
<?xml version="1.0" encoding="UTF-8"?><xsd:schema xmlns:xsd="http://www.w3.org/2001/XMLSchema"
 targetNamespace="http://www.ibm.com/xmlns/prod/ace/11">
 <xsd:element name="IntegrationNodeConnectionParameters">
 <xsd:complexType>
 <xsd:attribute name="Version" use="required">
 <xsd:simpleType>
 <xsd:restriction base="xsd:string">
 <xsd:pattern value="\d\d[0-9\.]*"></xsd:pattern>
 </xsd:restriction>
 </xsd:simpleType>
 </xsd:attribute>
 <xsd:attribute name="host" type="xsd:string"
 use="optional">
 </xsd:attribute>
 <xsd:attribute name="listenerPort" type="xsd:int"
 use="optional">
 </xsd:attribute>
 <xsd:attribute name="integrationNodeName" type="xsd:string"
 use="optional">
 </xsd:attribute>
 <xsd:attribute name="userName" type="xsd:string"
 use="optional">
 </xsd:attribute>
 <xsd:attribute name="password" type="xsd:string"
 use="optional">
 </xsd:attribute>
 <xsd:attribute name="useSsl" type="xsd:boolean"
 use="optional">
 </xsd:attribute>
 <xsd:attribute name="sslIncludeProtocols" type="xsd:string"
 use="optional">
 </xsd:attribute>
 <xsd:attribute name="sslTrustStorePassword" type="xsd:string"
 use="optional">
 </xsd:attribute>
 <xsd:attribute name="sslTrustStorePath" type="xsd:string"
 use="optional">
 </xsd:attribute>
 </xsd:complexType>
 </xsd:element>
</xsd:schema>
```
# <span id="page-256-0"></span>**Connecting to an integration node by using the Toolkit**

Before you can administer an integration node by using the IBM App Connect Enterprise Toolkit, you must connect to the integration node.

# **Before you begin**

#### • Create an [integration](#page-125-0) node

Before you can connect to an integration node from the Toolkit, the integration node and its web user interface HTTP connection listener must be running. You can check that the listener was started by using the **mqsilist** command or by checking for the BIP3132 message in the integration node system log.

# **About this task**

You can create a connection to an integration node by using the Integration Explorer view in the IBM App Connect Enterprise Toolkit. You can create the connection by using either the connection wizard or settings from a .broker file.

By default, when you create a connection to an integration node, the Toolkit connects to it automatically when the Toolkit is started. However, if you want to create the connection details without automatically connecting the Toolkit to the integration node, you can turn off the automatic connection setting by clicking **Window** > **Preferences** > **Integration Development** > **Connection Settings**, and then deselecting **Automatic connection to remote Integration Nodes and Integration Servers**. Then click **Apply and Close**.

Create a connection to an integration node by using one of the following methods:

- Create a connection to an integration node by specifying the hostname and port settings in the connection wizard:
	- a) Open the Integration Explorer view in the IBM App Connect Enterprise Toolkit.
	- b) Right-click the Integration Nodes folder, and click **Connect to an Integration Node**.

A wizard guides you through the steps involved in connecting to your integration node. As a minimum, you must specify the hostname and port. If administration security has been enabled on the integration node, you must specify authentication details (username and password) or select the **Use HTTPS** option.

c) In the **Connect to an integration node** wizard, enter the following values:

- The **Host name** or IP address of the computer on which your integration node is running.
- The **Port** used by the administration REST API. This property must be a valid positive number.
- (Optional). The **User name** for a web administration account that you want to use to secure the connection. For more information, see command.
- (Optional). The **Password** that is associated with the web administration account for the **User name**. For more information, see command and ["Managing](#page-2521-0) web user accounts" on page 2510.
- To save the **Password** value, select the **Save password** checkbox.

The password is encrypted in Eclipse Secure Storage, which is a local file that is shared by all Eclipse-based products on the computer, including the IBM App Connect Enterprise Toolkit. If you select this option and Eclipse Secure Storage is not already set up, you must complete some additional steps to store the password securely:

a. Set a master password for Eclipse Secure Storage.

On Windows, the master password is generated automatically.

On Linux and UNIX, the **Secure Storage** window opens, and you must set a master password for Eclipse Secure Storage. Enter a value for **Password**, and use the same value for **Confirm password**.

b. On all distributed systems, you are prompted to set master password recovery.

If you select **Yes**, the **Password Recovery** pane opens. In the **Password Recovery** pane, enter your questions and answers for password recovery.

- To connect to the integration node by using HTTP with the Secure Sockets Layer (SSL), select the **Use HTTPS** checkbox.
- d) Click **Finish** to connect to the integration node.
- Create a connection to an integration node by using settings from a .broker file:
	- a) Open the Integration Explorer view in the IBM App Connect Enterprise Toolkit.
	- b) Right-click the Integration Nodes folder, and click **Connect to an Integration Node using an integration connection file**.
	- c) Select the .broker file and then click **Open** to connect to the integration node.
	- The connection to the remote integration node is created in your workspace.

#### **Results**

You can now view properties and manage your integration node, and its integration servers and resources, in the IBM App Connect Enterprise Toolkit.

You can export the remote connection details to a .broker file by right-clicking the integration node and selecting **Export the Integration Node to an Integration Connection file**.

# **What to do next**

You can use the toolkit to create integration servers for the integration node, as described in [Creating](#page-182-0) an [integration](#page-182-0) server by using the IBM App Connect Enterprise Toolkit.

You can delete or change the value of a saved password for the connection. To change or delete the saved password:

- 1. Right-click the integration node that has a saved password.
- 2. Select **Change Saved Connection Password**.
- 3. Enter a new password, or leave the field empty to delete the saved password.

# <span id="page-258-0"></span>**Starting and stopping an integration node**

Run the appropriate command to start or stop an integration node.

# **Before you begin**

- Ensure that your user ID has the correct authorizations to perform the task. Refer to Security requirements for administrative tasks.
- On Linux, UNIX, and Windows systems, you must set up your command line environment before you perform this task, by running the product profile or console; see "Setting up a command [environment"](#page-75-1) on [page](#page-75-1) 64.

# **About this task**

To start and stop an integration node, you can use the commands from the command line.

Follow the links for instructions for the appropriate operating system:

# **Procedure**

• "Starting and stopping an [integration](#page-258-1) node on Windows, Linux, and UNIX systems" on page 247

# <span id="page-258-1"></span>**Starting and stopping an integration node on Windows, Linux, and UNIX systems**

Use the **mqsistart** or **mqsistop** commands to start or stop an integration node.

# **Before you begin**

- Ensure that your user ID has the correct authorizations to perform the task. Refer to Security requirements for administrative tasks.
- On Linux, UNIX, and Windows systems, you must set up your command prompt environment before you perform this task, by running the product profile or console; see "Setting up a command [environment"](#page-75-1) on [page](#page-75-1) 64.
- When you start an integration node, all integration servers under that node are started automatically unless one of the following conditions applies:
	- 1. The integration node was stopped by using the **mqsistop** command, the Enterprise Toolkit, or the web user interface.
	- 2. You specified that an integration server must not be started. To specify that an integration server must not be started automatically, add an empty file that is named .stopped into the server's directory; for example:

C:\myACEwork\components\NODEIPL101\servers\ISDEVIPLAA\.stopped

• If you use the **mqsistop** command or the Enterprise Toolkit or web user interface to stop an integration server, a .stopped file is added to the server's directory. When the integration node is next restarted,

the integration server is not started automatically (unless the .stopped file is deleted before the integration node is started).

# **Procedure**

- Optional: On Windows, if the integration node is configured to use an IBM App Connect Enterprise vault, copy the .mqsivaultrc file into the directory that is referenced by the environment variable *MQSI\_WORKPATH*. The default value for *MQSI\_WORKPATH* is C:\ProgramData\IBM\MQSI. For more information about IBM App Connect Enterprise vaults and the .mqsivaultrc file, see command - systems and command.
- To start an integration node, enter the following command on the command line:

#### **mqsistart** INODE

Substitute your own integration node name for INODE.

To start an associated queue manager for the integration node, use the **strmqm** command. For more information, see the topic *Starting and stopping a queue manager* in the IBM MQ documentation.

The integration node is started. If you are using Windows, the command initiates the Windows service for the integration node.

You can check that the integration node is running by using the **mqsilist** command; for example:

```
mqsilist
...
BIP1325I: Integration node 'NODEIPL101' with administration URI 'http://<host>:4417' is
 running.
```
You can also check that the integration node initialized successfully by reviewing the following logs:

- On Windows, check the Application Log in the Event Viewer.
- On Linux and UNIX, check the system log.

The log contains messages about verification procedures. If all tests are successful, only an initial start message is recorded. If one or more verification tests are unsuccessful, the log also includes messages that provide details of the tests that failed. If errors are reported, review the messages, and take the suggested actions to resolve these problems.

• To stop an integration node, enter the following command on the command line:

#### **mqsistop** INODE

Substitute your own integration node name for INODE.

To stop the associated queue manager, run the **endmqm** command. For more information, see the topic *Starting and stopping a queue manager* in the IBM MQ documentation.

You can check that the integration node is stopped by using the **mqsilist** command; for example:

```
mqsilist
...
BIP1326I: Integration node 'ACE02NODE' is stopped.
```
#### **What to do next**

For more information about verifying the status of an integration node, see "Verifying an [integration](#page-131-0) node" on [page](#page-131-0) 120.

# <span id="page-260-0"></span>**Viewing integration node properties**

You can view integration node properties by looking at the contents of the node.conf.yaml configuration file for the integration node.

# **Procedure**

1. Use a YAML editor to open the node.conf.yaml configuration file for the integration node, which is created automatically when you create the integration node.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor; however, if you modify the contents of the file, you must ensure that you do not include any tab characters, which are not valid in YAML.

For more information about working with YAML, see [http://www.yaml.org/start.html.](http://www.yaml.org/start.html)

2. Optional: If you want to modify any of the integration node properties, follow the instructions in "Configuring an integration node by modifying the [node.conf.yaml](#page-129-0) file" on page 118.

# <span id="page-260-1"></span>**Managing integration servers**

Manage your integration servers by using the IBM App Connect Enterprise Toolkit, the web user interface, or the command line. You can also use the IBM App Connect Enterprise REST API or the IBM Integration API to complete some of these actions.

# **About this task**

The IntegrationServer process is a process that is similar to other operating system processes. You can view how much CPU or memory it is consuming, by using standard operating system tools and commands.

You can see what applications, REST APIs, integration services, and shared libraries are deployed to the integration server, by using the Integration Explorer view in the IBM App Connect Enterprise Toolkit, the IBM App Connect Enterprise web user interface, or the REST API.

For more information about integration servers, see Integration servers and integration nodes.

Complete the steps in the following topics to start and stop an integration server, and connect to an integration server from the IBM App Connect Enterprise Toolkit:

- "Starting an [integration](#page-261-0) server" on page 250
- "Stopping an [integration](#page-265-0) server" on page 254
- ["Connecting](#page-266-0) to an integration server by using the Toolkit" on page 255
- "Connecting to an [independent](#page-267-0) integration server from the Toolkit by specifying a userid and password" on [page](#page-267-0) 256

For more information about creating, configuring, and deleting an integration server, see the following topics:

- "Creating an [integration](#page-179-0) server" on page 168
- "Configuring an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172
- "Deleting an [integration](#page-186-0) server" on page 175

# <span id="page-261-0"></span>**Starting an integration server**

You can start an integration server and all the resources deployed to it by using the IBM App Connect Enterprise Toolkit, the web user interface, the **IntegrationServer** command, or the administration REST API.

# **About this task**

If resources are deployed to your integration server, the started or stopped state of the resources is retained when you next start the integration server.

To start an integration server, you can use the following methods:

- "Starting an [integration](#page-261-1) server that is managed by an integration node, by using the IBM App Connect [Enterprise](#page-261-1) Toolkit" on page 250
- "Starting an [integration](#page-262-0) server that is managed by an integration node, by using the web user interface" on [page](#page-262-0) 251
- "Starting an independent integration server by using the [IntegrationServer](#page-262-1) command" on page 251
- "Starting a managed integration server by using the [mqsistartmsgflow](#page-264-0) command" on page 253
- "Starting an integration server by using the [administration](#page-349-0) REST API" on page 338

You can also create and start a local, independent integration server by using the IBM App Connect Enterprise Toolkit, as described in "Creating and starting a local, [independent](#page-181-0) integration server by using the [Toolkit"](#page-181-0) on page 170.

# <span id="page-261-1"></span>**Starting an integration server that is managed by an integration node, by using the IBM App Connect Enterprise Toolkit**

# **Procedure**

To start an integration server under an integration node by using the IBM App Connect Enterprise Toolkit, complete the following steps.

- 1. Open the IBM App Connect Enterprise Toolkit, and switch to the Integration Development perspective.
- 2. In the Integration Explorer view, expand the integration node, right-click the integration server, and then click **Start**.

# **Results**

The selected integration server is started. The Integration Explorer view is updated to indicate that the

![](_page_261_Picture_18.jpeg)

# <span id="page-262-0"></span>**Starting an integration server that is managed by an integration node, by using the web user interface**

# **Procedure**

To start an integration server under an integration node by using the web user interface, complete the following steps.

- 1. Start the web user interface for your integration node, as described in ["Accessing](#page-100-0) the web user [interface"](#page-100-0) on page 89.
- 2. Find the integration server that you want to start, select it, and then click **Start**.

# **Results**

The selected integration server is started, along with the resources deployed to that server. The web user interface is updated to indicate that the server and resources are running; for example:

| IBM App Connect                       |                                                                                                       |           |
|---------------------------------------|-------------------------------------------------------------------------------------------------------|-----------|
| Node: NODEIPL102 / Server: N101ISAA   |                                                                                                       |           |
| Onl<br>N101ISAA                       |                                                                                                       | O started |
|                                       | Policies<br>Resource statistics<br>Contents<br>Properties<br>Statistics                               |           |
| O, Search                             | 승                                                                                                     | Deploy C  |
|                                       |                                                                                                       |           |
| LeadXML<br>API<br>on server: N101ISAA | LeadXML2ACoIC<br>TemperatureConverter<br>API<br>Service<br>on server: N101ISAA<br>on server: N101ISAA |           |
| O Started                             | O Started<br>O Started                                                                                |           |

# <span id="page-262-1"></span>**Starting an independent integration server by using the IntegrationServer command**

You can use the **IntegrationServer** command to start an independent integration server (an integration server that is not managed by an integration node).

# **Before you begin**

- Ensure that you have set up your command environment, as described in "Setting up a [command](#page-75-1) [environment"](#page-75-1) on page 64.
- Create a work directory and configure the integration server, as described in ["Configuring](#page-183-0) an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172.

# **Procedure**

To start an independent integration server, complete the following steps:

1. Run the **IntegrationServer** command, specifying the path to the work directory of the integration server.

```
For example:
```
**IntegrationServer** --work-dir *c:\mywrk\myaceworkdir*

where *c:\mywrk\myaceworkdir* is the integration work directory that you created when you configured the integration server.

For more information about creating the work directory, see ["Configuring](#page-183-0) an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172 and command.

If the integration server contains any independent resources (resources that are not in an application or library), you must specify the **--default-application-name** parameter the first time that you run the **IntegrationServer** command for this integration server. This parameter creates a new default application, and all independent resources that are associated with the integration server are moved into it. For example:

**IntegrationServer** --work-dir *c:\mywrk\myaceworkdir* --default-application-name *myDefaultApp*

For more information, see command.

If you have created a vault in your work directory, you must supply the correct vault key when starting the integration server. To supply the vault key, you can specify either the **--vault-key** or **--vaultrc-location** parameters on the **IntegrationServer** command, or you can set the MQSI\_VAULT\_KEY or MQSI\_VAULTRC\_LOCATION environment variables. If you specify none of these, the .mqsivaultrc file will be looked for in your HOME directory. If you are using the .mqsivaultrc file, it must be configured to contain the correct vault key. For more information about using the vault, see ["Configuring](#page-188-0) encrypted security credentials" on page 177.

If you have created integration tests for flows on the integration server, you can run those tests by using the **--test-project** parameter on the **IntegrationServer** command to specify the name of the integration test project that contains the tests. For example:

**IntegrationServer** –work-dir c:\tmp\work-dir --test-project MyIntegrationTestProject

where the **--work-dir** parameter specifies the work directory of the integration server that will run the tests, and the **--test-project** specifies the name of the test project to be run. The tests in the specified test project run automatically when the integration server starts. For more information, see "Running tests by using the [command](#page-1943-1) line" on page 1932.

When you run the **IntegrationServer** command, the integration server starts, using the configuration that is defined in its server.conf.yaml file and any overrides that have been set by commands. When you run commands that modify an integration server, an overrides directory is created under the working directory for the integration server, as described in ["Configuring](#page-183-0) an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172.

2. You can now interact with the running integration server, by using the IBM App Connect Enterprise Toolkit or the web user interface.

You can also investigate the administrative REST API provided by IBM App Connect Enterprise. For example, you might want to verify that the integration server is running, by sending a REST GET request to port 7600 and checking to see if there is a response:

curl -X GET http://localhost:7600/apiv2

If you want to use the curl tool, you might need to download and install it in addition to IBM App Connect Enterprise.

The REST administration port, which is the primary method of communicating with the integration server, is set by default to 7600 (through the **adminRestApiPort** property in the server.conf.yaml configuration file).

- 3. Optional: Use the IBM App Connect Enterprise Toolkit to connect to the integration server:
	- a) In the **Integration Explorer** view, right-click **Integration servers**, and then click **Connect to an integration server**. In the Connection details dialog, enter the host name and port for the integration server. Ensure that the port matches the value of the **admin-rest-api** property specified on the **IntegrationServer** command or the **RestAdminListener / port** property that was specified in the server.conf.yaml file (in this example, the port is 7600, and the host name is localhost). If the integration server is secured, you must also specify the user name and password.
	- b) Click **Finish**.

The connection for your integration server is now displayed in the **Integration Explorer** view in the toolkit.

- c) You can now deploy a BAR file (or an application or REST API) by dragging it from the Application Development view and dropping it onto the integration server in the Integration Explorer view. For more information about deployment, see "Deploying integration solutions during [development"](#page-2475-0) on page [2464](#page-2475-0) and "Deploying integration solutions to a production [environment"](#page-2491-0) on page 2480.
- d) You can view the properties of the integration server, by selecting it in the Integration Explorer view, and then clicking the **Properties** tab. This shows the properties that were specified for the integration server in the server.conf.yaml configuration file, as described in ["Configuring](#page-183-0) an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172.

# <span id="page-264-0"></span>**Starting a managed integration server by using the mqsistartmsgflow command**

# **Procedure**

You can use the **mqsistartmsgflow** command to start an integration server that is managed by an integration node, by completing the following steps:

- 1. Open a command line for your current installation.
- 2. Enter the **mqsistartmsgflow** command, specifying the parameters for the integration server that you want to start.
	- If the integration node is local, specify the integration node name. For example:

```
mqsistartmsgflow INODE -e default
```
• If the integration node is remote, you can specify a configuration file. For example:

```
mqsistartmsgflow -n INODE.broker -e default
```
• If the integration node is remote, you can alternatively specify the connection parameters **-i** and **-p**. For example:

```
mqsistartmsgflow -i 9.20.193.11 -p 4414 -e default
```
• If you want to start all the integration servers on an integration node, specify the **--allintegration-servers** flag instead of **-e**.For example:

```
mqsistartmsgflow INODE --all-integration-servers
```
See the **mqsistartmsgflow** command description for more details about these options.

### **What to do next**

Start or stop resources that are deployed on your integration server; see "Starting or stopping [deployed](#page-328-0) [resources"](#page-328-0) on page 317.

# <span id="page-265-0"></span>**Stopping an integration server**

You can stop an integration server under an integration node by using the IBM App Connect Enterprise Toolkit, the web user interface, or the administration REST API. You can stop an independent integration server by stopping its IntegrationServer process.

# **About this task**

If resources are deployed to your integration server, the started or stopped state of the applications, integration services, and message flows is remembered when you stop the integration server. You can start or stop deployed resources before the integration server is stopped; see ["Starting](#page-328-0) or stopping deployed [resources"](#page-328-0) on page 317.

For an integration server under an integration node, the integration node processes all inflight messages and associated transactions for each message flow before it stops.

To stop an integration server under an integration node, you can use one of the following methods:

- "Stopping an [integration](#page-265-1) node's server by using the IBM App Connect Enterprise Toolkit" on page 254
- "Stopping an [integration](#page-265-2) server by using the web user interface" on page 254
- "Stopping an integration server by using the [administration](#page-349-1) REST API" on page 338

**Tip:** If you use the Enterprise Toolkit or web user interface to stop an integration server under an integration node, a .stopped file is added to the server's directory. When the integration node is next restarted, the integration server will not be restarted automatically (unless the .stopped file is deleted before the integration node is started).

To stop an independent integration server by following these steps:

- **On Windows**, you can stop an integration server either by stopping the IntegrationServer process (for example, in the Windows Task Manager), or by pressing **Ctrl+C** in the App Connect Enterprise command console.
- **On Linux**, you can stop the integration server by sending the SIGINT signal to the IntegrationServer process.

# <span id="page-265-1"></span>**Stopping an integration node's server by using the IBM App Connect Enterprise Toolkit**

# **Procedure**

To stop an integration server under an integration node by using the IBM App Connect Enterprise Toolkit, complete the following steps:

- 1. Open the IBM App Connect Enterprise Toolkit, and switch to the Integration Development perspective.
- 2. In the Integration Explorer view, expand the integration node, right-click the integration server, and then click **Stop**.

# **Results**

The selected integration server is stopped, and a .stopped file is added to the server's directory. The Integration Explorer view is updated to indicate that the server is stopped.

# <span id="page-265-2"></span>**Stopping an integration server by using the web user interface**

# **Procedure**

To stop an integration server by using the web user interface:

1. Start the web user interface for your integration node, as described in ["Accessing](#page-100-0) the web user [interface"](#page-100-0) on page 89.

2. Expand the list of folders to find the one that you want to stop, right-click it, and then click **Stop**.

# **Results**

The selected integration server is stopped, and a .stopped file is added to the server's directory. The web user interface is updated to indicate that the server is stopped.

# <span id="page-266-0"></span>**Connecting to an integration server by using the Toolkit**

Before you can administer an integration server by using the IBM App Connect Enterprise Toolkit, you must connect to the integration server.

# **Before you begin**

• Create an [integration](#page-179-0) server

# **About this task**

You can create a connection to an integration server by using the Integration Explorer view of the IBM App Connect Enterprise Toolkit. You can create the connection by using either the connection wizard or settings from a .broker file.

By default, when you create a connection to an integration server, the Toolkit connects to it automatically when the Toolkit is started. However, if you want to create the connection details without automatically connecting the Toolkit to the integration server, you can turn off the automatic connection setting by clicking **Window** > **Preferences** > **Integration Development** > **Connection Settings**, and then deselecting **Automatic connection to remote Integration Nodes and Integration Servers**. Then click **Apply and Close**.

# **Procedure**

Create a connection to an integration server by using one of the following methods:

- Create a connection to an integration server by specifying the hostname and port settings in the connection wizard:
	- a) Open the Integration Explorer view in the IBM App Connect Enterprise Toolkit.
	- b) Right-click the Integration Servers folder and then click **Connect to an Integration Server**.
	- c) In the **Connect to an integration server** wizard, enter the following values:
		- The **Hostname** or IP address of the computer on which your integration server is running.
		- The **Port** used by the administration REST API. This property must be a valid positive number.
		- (Optional). The **User name** for a web administration account that you want to use to secure the connection. For more information, see command.
		- (Optional). The **Password** that is associated with the web administration account for the **User name**. For more information, see command and ["Managing](#page-2521-0) web user accounts" on page 2510.
		- To save the **Password** value, select the **Save password** checkbox.

The password is encrypted in Eclipse Secure Storage, which is a local file that is shared by all Eclipse-based products on the computer, including the IBM App Connect Enterprise Toolkit. If you select this option and Eclipse Secure Storage is not already set up, you must complete some additional steps to store the password securely:

- a. Set a master password for Eclipse Secure Storage.
	- On Windows, the master password is generated automatically.

On Linux and UNIX, the **Secure Storage** window opens, and you must set a master password for Eclipse Secure Storage. Enter a value for **Password**, and use the same value for **Confirm password**.

b. You are prompted to set master password recovery.

If you select **Yes**, the **Password Recovery** pane opens. In the **Password Recovery** pane, enter your questions and answers for password recovery.

- To connect to the integration server by using HTTP with the Secure Sockets Layer (SSL), select the **Use HTTPS** checkbox.
- d) Click **Finish** to connect to the integration server.
- Create a connection to an integration server by using settings from a .broker file:
	- a) Open the Integration Explorer view in the IBM App Connect Enterprise Toolkit.
	- b) Right-click the Integration Servers folder and then click **Connect to an Integration Server using an Integration Connection file**.
	- c) Select the .broker file and then click **Open** to connect to the integration server.

The connection to the integration server is created in your workspace.

### **Results**

You can now view properties and manage your integration server and resources, in the IBM App Connect Enterprise Toolkit.

You can export the remote connection details to a .broker file by right-clicking the integration server and selecting **Export the Integration Server to an Integration Connection file**.

# <span id="page-267-0"></span>**Connecting to an independent integration server from the Toolkit by specifying a userid and password**

Connect to an independent integration server from the IBM App Connect Enterprise Toolkit by specifying a userid and password.

#### **Before you begin**

• Create an independent integration server by running the **IntegrationServer** command as described in command, or by using a wizard in the IBM App Connect Enterprise Toolkit, as described in ["Creating](#page-181-0) and starting a local, [independent](#page-181-0) integration server by using the Toolkit" on page 170.

#### **About this task**

You can configure an independent integration server to require a userid and password to be specified when a user tries to connect to it from the IBM App Connect Enterprise Toolkit.

#### **Procedure**

Configure the independent integration server with a userid and password by completing the following steps:

1. Stop the independent integration server by stopping its IntegrationServer process as described in "Stopping an [integration](#page-265-0) server" on page 254.

2. Enable authentication on the independent integration server by running the **mqsichangeauthmode** command.

For example, if the work directory for your independent integration server is myWorkDir, you can run the following command:

mqsichangeauthmode -w myWorkDir -b active

For more information, see command.

3. Create a web user account and password for an independent integration server by running the **mqsiwebuseradmin** command.

For example, if the work directory for your independent integration server is myWorkDir, you can run the following command to create the web user *Admin* with the password *Passw0rd!*:

mqsiwebuseradmin -w myWorkDir -c -u Admin -a Passw0rd!

For more information, see mqsiwebuseradmin command.

4. Start the independent integration server by running the **IntegrationServer** command.

For example, if the work directory for your independent integration server is myWorkDir, you can run the following command:

**IntegrationServer** --work-dir *myWorkDir*

For more information, see command.

Connect to the independent integration server from the IBM App Connect Enterprise Toolkit by completing the following steps:

- 5. In the Integration Explorer view, right-click **Integration servers** and then click **Connect to an integration server**.
- 6. In the **Connection details** wizard, enter the following information:

#### • **Host name**

Enter the name or the URL of the host where the independent integration server is running. For example, localhost.

• **Port**

Specify the port number through which the REST API is used for integration server administration. For example, 7600.

• **User name**

Specify user name for the web user account that you created. For example, Admin.

• **Password**

Specify password for the web user account that you created. For example, Passw0rd!.

#### **What to do next**

Start or stop resources that are deployed on your integration server. For more information, see ["Starting](#page-328-0) or stopping deployed [resources"](#page-328-0) on page 317.

# <span id="page-269-0"></span>**Viewing integrations by using an IBM App Connect Dashboard**

Use an IBM App Connect Dashboard to view local and remote integrations, and integrations that are running on containers.

### **About this task**

You can start an IBM App Connect Dashboard by running the **Dashboard** command, and logging in to it in a web browser. You can then use it to create connections to independent and managed integration servers.

Multiple users can log on to the same IBM App Connect Dashboard. You can view the connections that you create under your account, and you can export them to be viewed by other users in the same dashboard, or in a different dashboard. You can import and view connections that other users create in the same dashboard, or in a different dashboard. When you export connections, you can encrypt credentials by specifying a password, which other users must use when they import your connections.

By selecting the appropriate tab, you can view the state of all integration nodes, or integration servers that have connections in an IBM App Connect Dashboard, and that your account is authorized to view. By traversing the menus, you can view information about any resource that is deployed to any of the integration servers.

Create an IBM App Connect Dashboard, configure integration servers to connect to it, create and share connections, and view information as described in the following topics:

### **Procedure**

- "Starting an IBM App Connect Dashboard by using the Dashboard [command"](#page-269-1) on page 258
- "Logging in and out of an IBM App Connect [Dashboard"](#page-271-0) on page 260
- ["Configuring](#page-272-0) an integration server to connect to an IBM App Connect Dashboard" on page 261
- "Creating [connections](#page-275-0) in an IBM App Connect Dashboard" on page 264

View integrations in an IBM App Connect Dashboard, as described in the following topics:

- "Viewing integration servers that are connected to an IBM App Connect [Dashboard](#page-277-0) " on page 266
- "Viewing the state of integration servers that are connected to an IBM App Connect [Dashboard](#page-279-0) " on [page](#page-279-0) 268

• "Viewing [information](#page-280-0) from deployed resources in an IBM App Connect Dashboard " on page 269 Share connection information with other users in an IBM App Connect Dashboard, as described in the following topic:

• "Sharing connection [information](#page-281-0) with other users in an IBM App Connect Dashboard " on page 270

# <span id="page-269-1"></span>**Starting an IBM App Connect Dashboard by using the Dashboard command**

Start an IBM App Connect Dashboard by using the **Dashboard** command.

#### **Procedure**

Start an IBM App Connect Dashboard by using the **Dashboard** command.

You must specify a value for the **--work-dir** parameter. You can create a work directory before you run the command. If the work directory that you specify does not exist, it is created when you run the command.

You can include the **--port-number** parameter in the command. If you do not, the command creates a dashboard.conf.yaml file in the work directory with the port number set to the default value of 7700. You can allocate a non-default port by using one of the following methods:

- Before you run the **Dashboard** command, create a work directory and edit the dashboard.conf.yaml to reference a non-default port number. Then, run the **Dashboard** command without the **--port-number** parameter.
- Run the **Dashboard** command, and specify a non-default value for the **--port-number** parameter.

If the default port number is in use, or if the port number that you specify is in use, an error message appears in the command output.

If you supply a keystore, you must edit the **sslCertificate** parameter in the **--workdir**\dashboard.conf.yaml file to show the path to the keystore file. You can supply the keystore password by using one of the following methods:

- Before you run the **Dashboard** command, create a work directory and edit the **sslPassword** parameter in **--work-dir**\dashboard.conf.yaml to show your password. Then, run the **Dashboard** command without the **--ssl-password** parameter.
- If you prefer not to specify the password in the **--work-dir**\dashboard.conf.yaml file, you can run the **Dashboard** command with the **--ssl-password** parameter. For more information, see command.

```
Connections:
 Https:
 # Reject connections to TLS endpoints presenting a certificate not signed by a trusted CA
 (i.e. self-signed certificates)
 rejectUnauthorized: true
RestAdminListener:
 port: 7700 # Set the Admin REST API Port for ACE Web UI and Toolkit. Defaults
 to 7700
 # Note the Admin REST API will be insecure without the following being set
 host: 'localhost' # Set the hostname otherwise we bind to the unspecified address
 # SSL Server auth
 # sslCertificate: '/path/to/myKeystore.p12'
 # sslPassword: 'passw0rd'
 # SSL Client auth
 # requireClientCert: true # Request a certificate from the client
 # caPath: '/path/to/CA/certificates' # CA certs, all files at this path will be read
```
For example, to start the dashboard, and use a work directory of C:\myDashboardWorkDir, and accept the default port, run the following command:

Dashboard --work-dir C:\myDashboardWorkDir

To start the dashboard, and use a work directory of C:\myDashboardWorkDir1, and specify a nondefault port, run the following command. In this example, a value of 7701 is used for **--port-number**:

Dashboard --work-dir C:\myDashboardWorkDir1 --port-number 7701

To start the dashboard, and use a work directory of C:\myDashboardWorkDir2, and specify a nondefault port, and specify an *ssl* password, run the following command:

```
Dashboard --work-dir C:\myDashboardWorkDir2 --port-number 7702 --ssl-password mySSLPassword
```
In this example, a value of 7702 was used for **--port-number**, and a value of *mySSLPassword* was used for **--ssl-password**.

To use the command with the **--ssl-password** parameter, you must configure the --work-dir \dashboard.conf.yaml file with a value for the **sslCertificate** parameter. You can configure the dashboard.conf.yaml file after you run the command. Alternatively, before you run the command, you can create the work directory C:\myDashboardWorkDir2, and copy the provided sample dashboard.conf.yaml file into the directory. Then, configure the dashboard.conf.yaml file with values for *sslCertificate*, and *sslPassword* before you run the command.

The sample dashboard.conf.yaml file is located in the samples\configuration folder of the installation directory. For example, C:\Program Files\IBM\ACE\11.0.0.11\server\sample \configuration,

### **Results**

The dashboard process starts.

### **What to do next**

Log in to the IBM App Connect Dashboard, as described ["Logging](#page-271-0) in and out of an IBM App Connect [Dashboard"](#page-271-0) on page 260.

# <span id="page-271-0"></span>**Logging in and out of an IBM App Connect Dashboard**

Log in to an IBM App Connect Dashboard by creating a new account, or by logging in with an existing account, and enable multiple users on the same dashboard. Log out of an IBM App Connect Dashboard by selecting **log out** from the **Help menu**.

### **Before you begin**

Start an IBM App Connect Dashboard as described in "Starting an IBM App Connect [Dashboard](#page-269-1) by using the Dashboard [command"](#page-269-1) on page 258.

### **About this task**

You can log in to the IBM App Connect Dashboard by creating a new account, or by logging in with an existing account, and you can enable multiple users to access the same dashboard. You can log out by selecting **Log out** from the **Help menu**.

#### **Procedure**

1. Start the IBM App Connect Dashboard in a web browser by using the following method:

• From a web browser, enter the URL for the web user interface into a web browser, in the following form:

*protocol*://*hostname*:*port*

- *protocol* is either http or https.
- *hostname* is the host that contains the work directory that you created by running the **Dashboard** command, as described in "Starting an IBM App Connect [Dashboard](#page-269-1) by using the Dashboard [command"](#page-269-1) on page 258.
- *port* is the port on which the dashboard listens for requests. The default value is 7700.

For example, if the dashboard is running on your local workstation on port 7700, you can enter the following URL:

https://localhost:7700

A web browser window opens, and the logon screen for IBM App Connect Dashboard is displayed.

Log in to the IBM App Connect Dashboard by creating a new account, as described in Step [2,](#page-272-1) or by logging in with an existing account, as described in Step [3](#page-272-2). Multiple users can log in to the same dashboard at the same time by completing either of these steps.

- <span id="page-272-1"></span>2. Log in to the IBM App Connect Dashboard by creating a new account, by completing the following steps:
	- a) Click **Create a new account**. The Save password dialog is displayed.
	- b) In the Username field, type a value for the new username that you want to create.
	- c) In the Password field, type a value for a password for the new username that you created.
	- d) In the Confirm password field, type the value of the password that you created.

### e) Click **Create and log in**.

The IBM App Connect Dashboard is opened, and the Dashboard view is displayed.

- <span id="page-272-2"></span>3. Log in to the IBM App Connect Dashboard by logging in to an existing account, by completing the following steps:
	- a) In the Username field, type the username for an existing account.
	- b) In the Password field, type the password for the username that you entered.
	- c) Click **Login**.
	- The IBM App Connect Dashboard is opened, and the Dashboard view is displayed.

When you finish working on the IBM App Connect Dashboard, you can log out by completing step [4](#page-272-3)

<span id="page-272-3"></span>4. Optional: Log out of the IBM App Connect Dashboard by clicking **Log out** from the **Help menu**. The dashboard closes, and the logon screen is displayed.

# **What to do next**

Create and configure integration servers to connect to an IBM App Connect Dashboard, as described in ["Configuring](#page-272-0) an integration server to connect to an IBM App Connect Dashboard" on page 261.

# <span id="page-272-0"></span>**Configuring an integration server to connect to an IBM App Connect Dashboard**

Configure an integration server to connect to an IBM App Connect Dashboard.

# **About this task**

If you start an integration node, you can visualize the managed integration servers in the dashboard by creating a connection to the integration node from the dashboard. The only way that you can visualize a managed integration server in the dashboard is by creating a connection to the integration node in the dashboard.

If you start an independent integration server, you can visualize it in the dashboard by creating a connection to it from the dashboard.

If you configure an independent integration server with an agentA configuration file for a switch, it registers with the switch. Then, you can create a connection to the switch in the dashboard to visualize the independent integration server.

If you configure an independent integration server with an agentA configuration file, other users who can download the agentA file from the switch server can perform remote administration on your integration server from an IBM App Connect Dashboard. Any users and roles that are created for securing the administrative RESTAPI, are not applicable to remote administration with an agentA file. For more information, see "Managing resources by using the [administration](#page-345-0) REST API" on page 334.

As shown in the diagram, if multiple integration servers are connected to a single switch server, remote administration can be performed on the connected integration servers from an IBM App Connect Dashboard. In this example, access for users A and B is controlled separately through the administration REST API of the respective Integration Servers. However, user C can perform remote administration on both integration servers by using the switch server and the agentA configuration file.

![](_page_273_Figure_0.jpeg)

You cannot configure an integration node with an agentA configuration file. You can configure only independent servers with an agentA configuration file.

# **Procedure**

If an integration server has a publicly accessible end point, you can connect directly to it from the IBM App Connect Dashboard, as described in step [1.](#page-273-0)

If an integration server is behind a firewall, you must configure the integration server with an agentA file, and then connect to it from the IBM App Connect Dashboard by using a switch server. You can obtain an agentA file by using a managed service, or by creating a switch operand in IBM Cloud Pak for Integration, as described in step [2.](#page-274-0)

If you want to connect to an integration server that is running on a container, you must also configure it with an agentA file.

<span id="page-273-0"></span>1. Connect directly to an integration server that has a publicly accessible end point, as described in "Creating [connections](#page-275-0) in an IBM App Connect Dashboard" on page 264.

If you configure an independent integration server with an agentA configuration file for a switch, it registers with the switch. Then, you can create a connection to the switch in the dashboard to visualize the independent integration server.

- <span id="page-274-1"></span><span id="page-274-0"></span>2. Configure the integration server with an agentA file by using a managed service, as described in substep [a,](#page-274-1) or by creating a *SwitchServer* operand in IBM App Connect Operator, as described in substep [b](#page-274-2).
	- a) Configure the integration server with an agentA file by using a managed service by completing the following steps:
		- i) Download the agentA file by completing the following steps:
			- a) If you have not created an App Connect Agent, click **New** on the **Private Network Connections** tab in App Connect, and then click **App Connect Agent**.
			- b) On the **Actions** menu for the App Connect Agent, select **View setup instructions** to open a window in which the instructions are displayed.
			- c) Download the configuration by clicking the button under step 2 of the instructions, which are displayed in the window, which you opened in step 2.
		- ii) Copy the downloaded agenta.json configuration file to the directory --work-dir/config/ iibswitch/agenta, where --work-dir is the work directory that you specified when you created the integration server. You might need to create the agenta directory at the same level as the agentx directory that is there by default. You cannot configure agenta and agentx on the same integration server.
	- b) Create an agentA file as described in App Connect Switch Server [reference](https://www.ibm.com/support/knowledgecenter/SSTTDS_11.0.0/com.ibm.ace.icp.doc/certc_install_switchserveroperandreference.html). Then, configure the integration server with the agentA file by creating a SwitchServer operand in IBM App Connect Operator version 1.0.0 or later (operand 11.0.0.10-r3-eus) by running the following commands. The parameter values that are shown are examples only.
		- i) oc get Configuration my-switch-agenta -o=jsonpath={.spec.secretName} my-switch-agenta
		- ii) oc get secret my-switch-agenta -o=jsonpath={.data.configuration} eyJuYW1lIjoiYWdlbnRhIiwic3dpdGNoIjp7InVybCI6IndzczovL21hcnRpbi1zcy1zd2l0Y2gtYWNlLW1hcnRpb ... 0tLVxuIl0sInJlamVjdFVuYXV0aG9yaXplZCI6dHJ1ZX19fQ==
		- iii) oc get secret my-switch-agenta -o=jsonpath={.data.configuration} | base64 -d | jq

<span id="page-274-2"></span>The output from running the commands is similar to the following example:

```
{
 "name": "agenta",
 "switch": {
 "url": "wss://example.ibm.com:443",
 "certs": {
 "key": "-----BEGIN PRIVATE KEY-----\nMIIEvwIBADANBgk ... bNo12hvjjI2NJBwVIA==
\n-----END PRIVATE KEY-----\n",
 "cert": "-----BEGIN CERTIFICATE-----\nMIID8jCCAtqgAwIB ... Zu/Ep+k/\n-----END
 CERTIFICATE-----\n",
 "ca": [
 "-----BEGIN CERTIFICATE-----\nMIIEXjCCA0agA ... HpL0V1+U7xrajhpjh+tbTmD6\n-----
END CERTIFICATE-----\n"
 ],
 "rejectUnauthorized": true
 }
 }
```
- }
- iv) Save the output to a local file, for example, /my/work/dir/config/iibswitch/agenta/ agenta.json.
- v) Edit /my/work/dir/config/iibswitch/agenta/agenta.json by adding an **agentID** field at the same level as the **name** field.

Alternatively, you can set the *MQSI\_AGENT\_ID* environment variable in the environment for the independent integration server.

The value for **agentID** must be a *uuidv4* string.

The following example shows an agenta.json file that was edited to add an **agentID** field that is populated with a *uuidv4* string.

```
{
 "name": "agenta",
 "agentId": "7690095b-3db8-40d2-8584-d09335a0dab9"
 "switch": {
 "url": "wss://example.ibm.com:443",
 "certs": {
 "key": "-----BEGIN PRIVATE KEY-----\nMIIEvwIBADANBgk ... bNo12hvjjI2NJBwVIA==
\n-----END PRIVATE KEY-----\n",
 "cert": "-----BEGIN CERTIFICATE-----\nMIID8jCCAtqgAwIB ... Zu/Ep+k/\n-----END
 CERTIFICATE-----\n",
 "ca": [
 "-----BEGIN CERTIFICATE-----\nMIIEXjCCA0agA ... HpL0V1+U7xrajhpjh+tbTmD6\n-----
END CERTIFICATE-----\n"
 ],
 "rejectUnauthorized": true
 }
 }
}
```
vi) Copy the edited agenta.json configuration file to the directory --work-dir/config/ iibswitch/agenta, where --work-dir is the work directory that you specified when you created the integration server. You might need to create the agenta directory at the same level as the agentx directory that is there by default. You cannot configure agenta and agentx on the same integration server.

# **What to do next**

Create connections in an IBM App Connect Dashboard, as described "Creating [connections](#page-275-0) in an IBM App Connect [Dashboard"](#page-275-0) on page 264.

# <span id="page-275-0"></span>**Creating connections in an IBM App Connect Dashboard**

Create connections in an IBM App Connect Dashboard.

# **Before you begin**

Start an IBM App Connect Dashboard by using the **Dashboard** command, and access it in a web browser, as described in "Starting an IBM App Connect Dashboard by using the Dashboard [command"](#page-269-1) on page [258](#page-269-1).

### **About this task**

In the IBM App Connect Dashboard, you can create connections to managed integration servers and independent integration servers that are created with IBM App Connect Enterprise 11.0 Fix Pack 11 or later.

The Switch Server must be IBM App Connect Enterprise 11.0 Fix Pack 11 or later, or be a Switch Server that was created from an App Connect deployment in a containerized environment. For example, IBM App Connect Operator version 1.0.0 or later (operand 11.0.0.10-r3-eus). For more information, see [Installing](https://www.ibm.com/support/knowledgecenter/SSTTDS_11.0.0/com.ibm.ace.icp.doc/certc_install_appconnoperator.html) the IBM App Connect [Operator](https://www.ibm.com/support/knowledgecenter/SSTTDS_11.0.0/com.ibm.ace.icp.doc/certc_install_appconnoperator.html).

Alternatively, if you have an instance of the service for App Connect on IBM Cloud, you can use the Switch Server that is created for you. For more information, see [App Connect.](https://cloud.ibm.com/catalog/services/app-connect)

# **Procedure**

- 1. In the IBM App Connect Dashboard, click **Deployment locations** to go the Deployment locations view.
- 2. Click **Create connection** to open the **Create connection** dialog box.
- 3. Click in the **Select a connection type** field to open the menu.
- <span id="page-276-0"></span>4. Select one of the following connection types:
	- Switch
	- Independent server
	- Integration node

If you want to connect to a local integration node or a remote integration node, select **Integration node**.

If you want to connect to a local independent integration server, or a remote independent integration server, select **Independent server**.

If you want to connect to an integration server that runs behind a firewall, or in a container, select **Switch**.

- 5. Complete the **Name** field. If you want to include a description, you can complete the **Description** field for your connection.
	- a) In the **Name** field, type a name for your new connection. If you are connecting to an integration node, or an independent integration server, the connection can have the same name as the integration node or integration server. Alternatively, you can give the connection any name that is not in use for a connection. Valid characters to use for a connection are A-Z, a-z, 0-9, -, and \_. For example, if you want to create a connection to a local integration node named *myNode*, you can name the connection myNode.
	- b) Optional: In the **Description** field, type a description. For example, Local integration node.

If you selected **Integration node** or **Integration server** at Step "4" on [page](#page-276-0) 265, you must complete Step [6.](#page-276-1) If you selected **Switch** at Step "4" on [page](#page-276-0) 265, you must complete Step [7.](#page-277-1)

<span id="page-276-1"></span>6. Optional: Enter the connection values for an integration node, or an independent integration server.

- a) You must complete the **address** field. In the **address** field, type the URL for the local or remote integration node or the local or remote integration server with the format, *protocol://hostname:port*.
	- *protocol* is either http or https.
	- *hostname* is for the host of the target integration server you are trying to connect to.
	- *port* is the port (on the *hostname*) of the admin RESTAPI of the target integration node or integration server that you are trying to connect to.

For example, http://localhost:4414

- <span id="page-276-2"></span>b) Optional: If you enabled security, you must complete the **Username** field. Type the username that you authorized for access.
- c) Optional: If you enabled security, you must complete the **Password** field. Type the password for the username that you entered in substep [b.](#page-276-2)
- d) If the **address** field URL *protocol* is https, you can complete the following fields. These fields are visible only when you input a URL with a *protocol* of https into the **address** field.
	- **PEM-formatted CA file**. If the server certificate is from a non-default CA, complete this field. Alternatively, you can update the --work-dir/dashboard.conf.yaml file parameter **rejectUnauthorized** to *false*.

Connections:

```
 Https:
 # Reject connections to TLS endpoints presenting a certificate not signed by a
 trusted CA (i.e. self-signed certificates)
 rejectUnauthorized: false
```
- **PKCS12 keystore file**. If you need to provide a client certificate for client authentication, complete this field.
- **Keystore passphrase**. If you provide a *PKCS12 Keystore file*, complete this field.
- e) In the **Create Connection** dialog box, click **Connect**. The new connection appears in the list of connections in the Deployment locations view.
- <span id="page-277-1"></span>7. Optional: If you are connecting to a switch server, you must import an agentA file. You can obtain an agentA file, as described in ["Configuring](#page-272-0) an integration server to connect to an IBM App Connect [Dashboard"](#page-272-0) on page 261.
	- a. In the **Create connection** dialog box, click **Click to select an agentA file** in the **AgentA file** field to open a file explorer window.
	- b. In the file explorer window, go to the directory where your agentA file is located, and select the file.
	- c. In the file explorer window, click **Open** to select the file. The field **File imported** appears in the **Create connection** dialog box. The field is populated with the name of the file that you selected.
	- d. In the **Create Connection** dialog box, click **Connect**. The new connection appears in the list of connections in the Deployment locations view.

If you connect to an integration server by using a Switch Server, you must be aware of the properties of the integration server that you connect to.

If you connect to an independent integration server that is running on a virtual machine, and the integration server is stateful, any changes that you make from the IBM App Connect Dashboard are persistent. If the integration server is stateless, the changes are not persistent, and they are lost if the virtual machine crashes.

If the integration server is running in a container, then it was created declaratively, and has ephemeral storage. If you change the integration server from the IBM App Connect Dashboard, for example, by deploying a BAR file, that change is performed. However, if multiple replicas of the integration server exist, the change is only performed on one of the replicas. If the container crashes, the changes are lost.

# **What to do next**

View connections in the IBM App Connect Dashboard, as described in "Viewing [integration](#page-277-0) servers that are connected to an IBM App Connect [Dashboard](#page-277-0) " on page 266.

# <span id="page-277-0"></span>**Viewing integration servers that are connected to an IBM App Connect Dashboard**

Use an IBM App Connect Dashboard to view managed integration servers, or independent integration servers.

# **Before you begin**

Start an IBM App Connect Dashboard by using the **Dashboard** command, and access it in a web browser, as described in "Starting an IBM App Connect Dashboard by using the Dashboard [command"](#page-269-1) on page [258](#page-269-1).

Create connections in an IBM App Connect Dashboard, as described in "Creating [connections](#page-275-0) in an IBM App Connect [Dashboard"](#page-275-0) on page 264.

In the IBM App Connect Dashboard, you can view only the connections that you create under your account, or connections that other users share with your account. For more information, see ["Sharing](#page-281-0) connection [information](#page-281-0) with other users in an IBM App Connect Dashboard " on page 270.

# **Procedure**

1. In the IBM App Connect Dashboard, click the **Dashboard** icon to go to the Dashboard view. You can view any of the following integration servers:

- Local or remote managed integration servers on IBM App Connect Enterprise.
- Local or remote independent integration servers on IBM App Connect Enterprise.
- Integration servers that are connected to the IBM App Connect Dashboard by a switch server.

View a connection in the IBM App Connect Dashboard by completing one of the following steps:

- 2. Optional: Local or remote managed integration server on IBM App Connect Enterprise. View a local or a remote managed integration server by completing the following steps:
	- a) In the Dashboard view, click **Nodes**. Any local or remote integration nodes that are connected to the IBM App Connect Dashboard, and that your account is authorized to view, are displayed.

The tile for each integration node contains the following information:

- The name of the integration node.
- The text "Node" to confirm that the connection is to an integration node.
- The URL of the connection. For example, *http://localhost:4414*.

You can search for a specific integration node by typing the name of the integration node into the **Search** field and pressing Enter. If an integration node with the specified name is connected to the IBM App Connect Dashboard, it is highlighted in the Dashboard view.

For more information about connection names, see "Creating [connections](#page-275-0) in an IBM App Connect [Dashboard"](#page-275-0) on page 264.

b) View the managed integration server by accessing the menu in the connection tile for the integration node. Click the **Open List of Options** icon in the tile of an integration node. Then, click Open in the menu.

If the integration node has any managed integration servers, they are displayed in the Dashboard view.

The tile for each managed integration server contains the following information:

- The name of the managed integration server.
- The text "Server" to confirm that the tile is for an integration server.
- The status of the managed integration server is shown as *Started* or *Stopped*.

You can search for a specific managed integration server by typing the name or part of the name of the integration server into the **Search** field and pressing Enter. If a managed integration server with the specified name exists on the integration node, it is highlighted in the Dashboard view.

Alternatively, you can view manged integration servers by accessing the **Servers** tab, as described in step [3.](#page-278-0)

- <span id="page-278-0"></span>3. Optional: You can view local or remote independent integration servers, and local or remote managed integration servers by accessing the **Servers** tab. You can also view integration servers that are connected to the IBM App Connect Dashboard by a switch. View integration servers by completing the following steps:
	- a) In the Dashboard view, click **Servers**. Integration servers that your account is authorized to view, are displayed. You can view local or remote independent integration servers, and local or

remote managed integration servers. If you have a connection to a switch, the Servers view shows integration servers that are connected at the other side of that switch server.

A tile for an independent integration server differs from a tile for a managed integration server. It includes the URL. The following information is included on the tile of an independent integration server:

- The name of the work directory for the integration server. If you specified a name for the independent integration server when you created it, the name is shown instead of the work directory.
- The text "Server" to confirm that the connection is to an integration server.
- The URL of the connection. For example, *http://localhost:7700*.

The tile for an integration server that is connected to the IBM App Connect Dashboard by a switch also contain the following details:

- If the server is replicated, the number of replications are shown.
- The text "connected via: *<name of switch server>*"

You can search for a specific independent integration server by typing the name of the work directory for the integration server. If you specified a name when you created the independent integration server, you can search by typing the name of the integration server. If an independent integration server with the specified work directory or name is connected to the IBM App Connect Dashboard, it is highlighted in the Dashboard view.

For more information about connection names, see "Creating [connections](#page-275-0) in an IBM App Connect [Dashboard"](#page-275-0) on page 264.

# **What to do next**

View the state of the integration servers, as described in "Viewing the state of [integration](#page-279-0) servers that are connected to an IBM App Connect [Dashboard](#page-279-0) " on page 268.

# <span id="page-279-0"></span>**Viewing the state of integration servers that are connected to an IBM App Connect Dashboard**

View the state of integration servers that are connected to an IBM App Connect Dashboard.

# **Before you begin**

Start an IBM App Connect Dashboard by using the **Dashboard** command, and access it in a web browser, as described in "Starting an IBM App Connect Dashboard by using the Dashboard [command"](#page-269-1) on page [258](#page-269-1).

Create connections in an IBM App Connect Dashboard, as described in "Creating [connections](#page-275-0) in an IBM App Connect [Dashboard"](#page-275-0) on page 264.

# **About this task**

You can view the state of local and remote managed integration servers, independent integration servers, or integration servers that are connected to the IBM App Connect Dashboard by a switch server. The integration servers must have a connection in the IBM App Connect Dashboard that your account is authorized to view. You can view the state of the integration servers by inspecting the connection tiles in the Dashboard view.

### **Procedure**

1. Use the IBM App Connect Dashboard to view integration servers, as described in "Viewing [integration](#page-277-0) servers that are connected to an IBM App Connect [Dashboard](#page-277-0) " on page 266.

2. Inspect the tile for the integration server. The status is shown as *Started* or *Stopped*.

You cannot change the state of an integration node or an integration server in the IBM App Connect Dashboard. For more information about starting and stopping integration nodes and integration servers, see "Starting and stopping an [integration](#page-258-0) node" on page 247, "Starting an [integration](#page-261-0) [server"](#page-261-0) on page 250, and "Stopping an [integration](#page-265-0) server" on page 254.

# **What to do next**

"Viewing [information](#page-280-0) from deployed resources in an IBM App Connect Dashboard " on page 269.

# <span id="page-280-0"></span>**Viewing information from deployed resources in an IBM App Connect Dashboard**

View information from deployed resourced in an IBM App Connect Dashboard.

# **Before you begin**

Start an IBM App Connect Dashboard by using the **Dashboard** command, and access it in a web browser, as described in "Starting an IBM App Connect Dashboard by using the Dashboard [command"](#page-269-1) on page [258](#page-269-1).

Create connections in an IBM App Connect Dashboard, as described in "Creating [connections](#page-275-0) in an IBM App Connect [Dashboard"](#page-275-0) on page 264.

# **About this task**

You can view information from integration servers that are connected to the IBM App Connect Dashboard, and that your account is authorized to view. To view information from a specific integration server, complete step "1" on [page](#page-280-1) 269. To view information from all the integration servers, complete step ["2"](#page-280-2) on [page](#page-280-2) 269.

# **Procedure**

- <span id="page-280-1"></span>1. To view information from a specific integration server, for example, the details of a message flow that is deployed in an application, complete the following steps:
	- a) In the Dashboard view of the IBM App Connect Dashboard, click **Servers**. Integration servers that are connected to the IBM App Connect Dashboard, and that your account is authorized to view, are displayed.
	- b) Click the **Open List of Options** icon for an integration server. Then, click Open in the menu. If any applications are deployed to the integration server, they are displayed in the Dashboard view.
	- c) Click the **Open List of Options** icon for an application. Then, click Open in the menu. If any message flows are contained in the deployed application, they are displayed in the Dashboard view.
	- d) Click the **Open List of Options** icon for a message flow. Then, click Open in the menu. You can view information about the message flow by clicking the **Properties** tab or the **Activity log** tab.
- <span id="page-280-2"></span>2. To view information from all integration servers that are connected to the IBM App Connect Dashboard, and that your account is authorized to view, click **Integrations** in the Dashboard view of the IBM App Connect Dashboard.

If any resources are deployed to any of the integration servers that your account is authorized to view, they are displayed in the Dashboard view. You can view information by clicking the **Open List of Options** icon on the tile of any resource that is displayed.

# **What to do next**

You can share connection information with other users, as described in "Sharing connection [information](#page-281-0) with other users in an IBM App Connect [Dashboard](#page-281-0) " on page 270.

# <span id="page-281-0"></span>**Sharing connection information with other users in an IBM App Connect Dashboard**

Sharing connection information with other users in an IBM App Connect Dashboard by exporting and importing configuration files.

# **About this task**

You can export connection information from your IBM App Connect Dashboard by downloading it in the form of a yaml file. If you want to encrypt any credentials in the exported connections, you must specify a password. If you need to restore this set of connections, you can import the yaml file in the same dashboard, or in a different dashboard. Other users can also import the yaml file on the same dashboard, or on a different dashboard. If a password was set when the connections were exported, you must use the password to import the connections, unless the exported yaml file does not contain any encrypted credentials.

### **Procedure**

- 1. Export connection information. You can export connection information by completing the following steps:
	- a. In the Deployment locations view, click **Export**. The "Export Connections" dialog box opens.
	- b. In the "Export Connections" dialog box, type a password in the Password (optional) field.

If you provide a password, it is used to encrypt any credentials in your exported connections. It is possible to view the file, but not the credentials. You need the password to import a connections file that contains encrypted credentials. You do not need a password to import a connections file that does not contain encrypted credentials, even if a password was provided when the file was exported.

- c. If you want to cancel the export action, click **Cancel**.
- d. Click **Export** to export the connections.

Your connections are downloaded as a YAML file into the Downloads folder in your local file system.

For example, C:\Users\<your user id>\Downloads.

If you need to restore this set of connections, you can import the file. Another user on the same dashboard can also import this file.

2. Import connection information.

You can import connection information that you or another user export from the same dashboard, or from a different dashboard. If a password was set when the connections were exported, and the yaml file contains encrypted credentials, you must use the password to import the connections. You can import connection information by completing the following steps:

- a. In the Deployment locations view, click **Import**. The Import Connections dialog box opens.
- b. In the Import Connections dialog box, click **Click to select a yaml file**. A File Explorer window opens.
- c. In the **File Explorer** window, go the location where the yaml file that you want to import is located.
- d. In the **File Explorer** window, select the yaml file and click **Open**. The File imported field in the Import Connections dialog box is populated with the name of the yaml file that you selected.
- e. If the yaml file that you import contains encrypted credentials, you must enter the password that was used when the yaml file was exported in the Password field.
- f. If you want to cancel the import of the file, click **Cancel**,
- g. Click **Import**. The yaml file is imported into the Downloads folder in your local file system.

For example, C:\Users\<your user id>\Downloads.

# <span id="page-282-0"></span>**Managing resources**

Manage the resources used by integration servers and integration nodes.

# **About this task**

Read the following topics for information about managing resources that are used by integration servers or integration nodes:

- ["Managing](#page-282-1) data caching" on page 271
- "Listing database [connections"](#page-325-0) on page 314
- ["Quiescing](#page-325-1) a database" on page 314
- "Using a JDBC [connection](#page-326-0) pool to manage database resources used by an integration server" on page [315](#page-326-0)
- ["Configuring](#page-240-2) properties for TCP/IP" on page 229

For information about managing resources that have been deployed to an integration server, see "Managing deployed [resources"](#page-327-0) on page 316.

# <span id="page-282-1"></span>**Managing data caching**

Store data that you want to reuse by using the embedded global cache or an external WebSphere eXtreme Scale grid.

# **About this task**

The topics in this section describe the data caching capability that is provided by WebSphere eXtreme Scale. For information about other caching solutions, see the following topics:

- ["Environment](#page-519-0) tree" on page 508
- ["Long-lived](#page-1622-0) variables" on page 1611

WebSphere eXtreme Scale provides IBM App Connect Enterprise with data caching capability.

Find out more about the embedded global cache and external WebSphere eXtreme Scale grids in the following topics:

- "Data caching [overview"](#page-283-0) on page 272
- ["Embedded](#page-288-0) global cache" on page 277
- ["WebSphere](#page-289-0) eXtreme Scale grids" on page 278
- "Global cache scenario: Storing state for [integrations"](#page-284-0) on page 273
- "Global cache [scenario:](#page-286-0) Caching static data" on page 275
- "Data caching [terminology"](#page-292-0) on page 281
- ["Configuring](#page-296-0) the embedded global cache" on page 285
- "Global cache sample: [Configuring](#page-297-0) one catalog and one container" on page 286
- "Global cache sample: Configuring one catalog and four [containers"](#page-299-0) on page 288
- "Global cache sample: Configuring two catalogs and four [containers"](#page-305-0) on page 294
- "Global cache sample: Configuring for high availability [\(multi-instance\)"](#page-311-0) on page 300
- ["Connecting](#page-320-0) to a WebSphere eXtreme Scale grid" on page 309
- "Enabling SSL for external [WebSphere](#page-321-0) eXtreme Scale grids" on page 310
- "Migrating global cache [configuration](#page-323-0) settings" on page 312
- ["Monitoring](#page-324-0) the global cache" on page 313

# <span id="page-283-0"></span>**Data caching overview**

WebSphere eXtreme Scale provides IBM App Connect Enterprise with data caching capability.

The topics in this section describe the data caching capability that is provided by WebSphere eXtreme Scale. For information about other caching solutions, see the following topics:

- ["Environment](#page-519-0) tree" on page 508
- ["Long-lived](#page-1622-0) variables" on page 1611

# **Introduction**

A global cache is a repository for data that you want to reuse. For example, you can use a global cache in IBM MQ message flows to store correlation information for use beyond a specific message flow node, instance of a message flow, or integration server. The cache facilitates the sharing of data within an integration server and between integration servers, and eliminates the need for an alternative solution, such as a database. You can use one message flow node to store data in the global cache, then a second node (in the same message flow or a separate flow), can retrieve that data from the global cache.

You can use a message flow node to interact with the global cache. Interactions with the cache happen outside the message flow transaction, and are committed immediately. If an exception is thrown downstream of the node that interacts with the cache, the cache interactions are not rolled back.

# **Scenarios and tutorials**

For illustrations of how you can use a global cache, see the following scenarios and tutorials:

- "Global cache scenario: Storing state for [integrations"](#page-284-0) on page 273
- "Global cache [scenario:](#page-286-0) Caching static data" on page 275
- Tutorial: Using a Mapping node to graphically access a Lookup table that is stored in the Global Cache; see the Tutorials Gallery in the IBM App Connect Enterprise Toolkit.

# **Embedded global cache or external WebSphere eXtreme Scale grid**

You can use the global cache that is supplied with IBM App Connect Enterprise, and you can configure IBM App Connect Enterprise to connect to an external WebSphere eXtreme Scale grid. You can work with multiple remote grids, and the embedded grid, at the same time. For more information, see ["Differences](#page-290-0) between the embedded global cache and an external [WebSphere](#page-290-0) eXtreme Scale grid" on page 279.

For a detailed description of the elements involved in a global cache or external grid, see the following information:

- ["Embedded](#page-288-0) global cache" on page 277
- ["WebSphere](#page-289-0) eXtreme Scale grids" on page 278

# **Interaction with the global cache or external grid**

You can interact with the global cache or external grid by using a Mapping node or a JavaCompute node. The node can put data into a map, retrieve data, and create a map if one does not exist. For more information, see Accessing the global cache by using a Mapping node or ["Accessing](#page-1792-0) the global cache by using a [JavaCompute](#page-1792-0) node" on page 1781.

# **Monitoring and administration of the global cache or external grid**

You can monitor the global cache or external grid by using the following tools:

- The activity log
- Resource statistics

You can administer the embedded cache by using the **mqsicacheadmin** command.

For more information, see ["Monitoring](#page-324-0) the global cache" on page 313.

# <span id="page-284-0"></span>*Global cache scenario: Storing state for integrations*

You can use a global cache to store state for integrations. With a global cache, each integration server can handle replies, even when the request was processed by another integration server.

When IBM App Connect Enterprise is used to integrate asynchronous systems, the integration server records information about the requester to correlate the replies correctly, as shown in the following diagram.

![](_page_284_Figure_11.jpeg)

When this integration is deployed to multiple integration servers for workload balancing, the reply will not necessarily return through the same integration server as the original request.

![](_page_285_Figure_0.jpeg)

With a global cache, each integration server can handle replies, even when the request was processed by another integration server.

![](_page_286_Figure_0.jpeg)

# <span id="page-286-0"></span>*Global cache scenario: Caching static data*

You can use a global cache to store static data. The use of a global cache facilitates horizontal scaling in situations where a cache is used to minimize network interactions to a back end system. With a global cache, you can increase the number of clients while maintaining a predictable response time for each client.

When IBM App Connect Enterprise acts as a façade to a back-end database, it must provide short response times to the client, even though the back-end database has high latency.

![](_page_286_Figure_4.jpeg)

IBM App Connect Enterprise can provide short response times by caching results in memory (for example, ESQL shared variables).

![](_page_287_Figure_1.jpeg)

However, this configuration does not scale well horizontally. When the number of clients increases, the number of integration servers can be increased to accommodate the clients, but each integration server has to maintain a separate in-memory cache.

![](_page_287_Figure_3.jpeg)

With a global cache, the number of clients can increase while a predictable response time is maintained for each client.

![](_page_288_Figure_0.jpeg)

# <span id="page-288-0"></span>*Embedded global cache*

Use the global cache that is supplied with IBM App Connect Enterprise to store data that you want to reuse.

The global cache is embedded in IBM App Connect Enterprise, and is disabled by default. To use the cache, you must enable and configure it by setting properties in the server.conf.yaml files for the integration servers that will share access to the cache.

The embedded global cache in IBM App Connect Enterprise can use a WebSphere eXtreme Scale enterprise data grid. Enterprise data grids use the eXtreme data format (XDF) instead of Java object serialization. XDF allows for class evolution, which means that you can evolve the class definitions that are used in the data grid without affecting older applications that are using previous versions of the class. For more information, see [Enterprise](http://www.ibm.com/support/knowledgecenter/SSTVLU_8.6.1/com.ibm.websphere.extremescale.doc/cxsedgover.html) data grid overview in the WebSphere eXtreme Scale product documentation.

**Note:** The App Connect Enterprise global cache is implemented using WebSphere eXtreme Scale technology. WebSphere eXtreme Scale is designed to offer a resilient cache topology by hosting a known number of catalog and container servers in a fixed topology. This is not compatible with the ephemeral nature of containers running in elastically-scaled cloud environments such as Kubernetes. Therefore, WebSphere eXtreme Scale does not support running the catalog or container server components in containerized environments such as Kubernetes, Docker, or Podman. As a result, App Connect Enterprise does not support the embedded cache when running an integration server in a containerized environment. The embedded cache is supported to make a client connection to an external WebSphere eXtreme Scale grid when running in a container.

To find out more about the differences between the embedded cache and the external grid, see ["Differences](#page-290-0) between the embedded global cache and an external WebSphere eXtreme Scale grid" on [page](#page-290-0) 279.

# **Customizing the embedded topology**

You can set properties explicitly for each integration server, by setting properties in each server.conf.yaml configuration file. For example, you might want to specify particular integration servers to host the catalog and container servers so that you can tune performance.

If you stop the integration server that contains the catalog server, the cache becomes unavailable and the data in the cache is lost. Therefore, you must ensure that you define the catalog server appropriately. If you restart the integration server that hosts the catalog server, it can no longer communicate with the container servers in other integration servers. Although these container servers are still running, they are no longer part of the cache, and your data is lost. Therefore, you must also restart the integration servers that host the container servers.

When you use multiple catalog servers, you can improve performance by taking the following steps:

- Provide other integration servers that host container servers only, rather than having only integration servers that host both catalog and container servers.
- Start and stop integration servers in sequence, rather than using the **mqsistart** or **mqsistop** commands to start or stop all integration servers at once. For example, start the integration servers that host catalog servers before you start the integration servers that host only container servers.

You can configure the global cache by using IBM App Connect Enterprise commands, or the IBM Integration API.

For more information, see ["Configuring](#page-296-0) the embedded global cache" on page 285.

# **Interaction with the global cache**

You can use Mapping nodes or JavaCompute nodes to store and retrieve data in a map in the global cache. When you get a global map from an external grid, the getGlobalMap method makes a connection to the grid if one does not exist. For more information, see Accessing the global cache by using a Mapping node or "Accessing the global cache by using a [JavaCompute](#page-1792-0) node" on page 1781.

When you get an MbGlobalMap object, you can also specify how long the data remains in the global cache before it is removed automatically. This time is known as the *time to live* and is counted from when that map entry is last updated. The value applies to all cache entries that are created by using that MbGlobalMap object in that instance of the message flow. Data that is already in the map that you specify, or that is created by another MbGlobalMap object, is not affected by the time to live value. You can create multiple MbGlobalMap objects in different flows or integration servers, all resolving to the same map in the global cache, but with different time to live values.

By default, the time to live is set to zero so that the data is never removed. To set a specific time to live, create a session policy, which you can reference from the MbGlobalMap object. For detailed instructions, see "Specifying how long data remains in the global cache by using the [JavaCompute](#page-1794-0) node" on page [1783](#page-1794-0).

# <span id="page-289-0"></span>*WebSphere eXtreme Scale grids*

Use one or more external WebSphere eXtreme Scale grids to store data that you want to reuse.

WebSphere eXtreme Scale provides a scalable, in-memory data grid. The data grid dynamically caches, partitions, replicates, and manages data across multiple servers. The catalog servers and container servers for the IBM App Connect Enterprise global cache collaborate to act as a WebSphere eXtreme Scale grid.

For more information about the grid that is embedded in IBM App Connect Enterprise, see ["Embedded](#page-288-0) global [cache"](#page-288-0) on page 277. To find out more about the differences between the embedded cache and the external grid, see ["Differences](#page-290-0) between the embedded global cache and an external WebSphere [eXtreme](#page-290-0) Scale grid" on page 279.

In addition to the grid that is available in IBM App Connect Enterprise (as the embedded global cache), you can integrate with WebSphere eXtreme Scale grids that are running elsewhere. You can work with multiple external grids, and the embedded grid, at the same time. For a diagram that shows how IBM App Connect Enterprise message flows interact with an external WebSphere eXtreme Scale grid, and for definitions of the terms that are associated with a grid, see "Data caching [terminology"](#page-292-0) on page 281. For more information about grids, see WebSphere Extreme Scale product [documentation](http://www.ibm.com/support/knowledgecenter/SSTVLU_8.6.1/) online.

You might have an existing WebSphere eXtreme Scale environment that uses a topology, such as one of the following examples:

- Embedded WebSphere eXtreme Scale servers in WebSphere Application Server network deployment installations
- A stand-alone WebSphere eXtreme Scale software grid

When you are connecting to an external grid, IBM App Connect Enterprise hosts the WebSphere eXtreme Scale client, but the cache is hosted on an external grid. Therefore, a separate WebSphere eXtreme Scale installation or appliance is required. An installation or appliance can host more than one grid.

To connect to an external grid, you need the following information:

- The name of the grid
- The host name and port of each catalog server for the grid
- Optional: the object grid file that can be used to override WebSphere eXtreme Scale properties

By using a policy to specify the parameters, you can connect to an external WebSphere eXtreme Scale grid. IBM App Connect Enterprise message flows can then access and modify data that is stored in the external grid. If you are connecting to a secure grid, you can create a security identity by using the **mqsisetdbparms** command. To connect to an external grid, follow the instructions in ["Connecting](#page-320-0) to a [WebSphere](#page-320-0) eXtreme Scale grid" on page 309.

You can enable SSL for client connections to external WebSphere eXtreme Scale grids by setting up a public key infrastructure, then enabling SSL for an integration server. For more details, see ["Enabling](#page-321-0) SSL for external [WebSphere](#page-321-0) eXtreme Scale grids" on page 310.

You can use Mapping nodes or JavaCompute nodes to store and retrieve data in a map in the global cache. When you get a global map from an external grid, the getGlobalMap method makes a connection to the grid if one does not exist. For more information, see Accessing the global cache by using a Mapping node or "Accessing the global cache by using a [JavaCompute](#page-1792-0) node" on page 1781.

You can monitor the external grid by viewing the activity log and resource statistics. For more information, see ["Monitoring](#page-324-0) the global cache" on page 313.

# <span id="page-290-0"></span>*Differences between the embedded global cache and an external WebSphere eXtreme Scale grid*

The embedded cache is optimized for use in IBM App Connect Enterprise. When the default configuration that is provided by the embedded cache does not meet your needs, use an external WebSphere eXtreme Scale grid. With an external grid, you can also make the data in the cache available to both integration flows and other applications outside of IBM App Connect Enterprise.

You can use the embedded global cache or an external WebSphere eXtreme Scale grid (or both) in your IBM App Connect Enterprise solution.

The embedded global cache is a WebSphere eXtreme Scale grid, which consists of WebSphere eXtreme Scale catalog and container servers that are hosted in integration servers. This grid is designed and optimized for use within (and between) integration servers. You can configure the topology of this grid by specifying the number of catalogs and containers, and where they are hosted, but you cannot modify the underlying WebSphere eXtreme Scale configuration of the grid. The embedded cache is supplied as part of IBM App Connect Enterprise and no further installation is needed to use the cache. By contrast, the external grid is not provided with IBM App Connect Enterprise and must be obtained and installed separately. However, with an external grid, you have complete control over the WebSphere eXtreme Scale configuration.

The catalog and container servers for the embedded grid are hosted in integration server processes. Therefore, the catalog and container servers share their Java virtual machines (JVMs) with all other components that are running in the integration server. These components include IBM App Connect Enterprise components, user-defined Java code, and data. As a result, the cache servers do not have control over their containing JVMs, and cannot modify or restart the JVMs. The maximum JVM heap size is determined by the relevant integration server property. Also, the lifecycle of each cache server is tied to the lifecycle of the integration server in which it is hosted.

With an external grid, you must create, administer, and manage the WebSphere eXtreme Scale server components outside of IBM App Connect Enterprise. Therefore, you can separate the availability and management of your cache from IBM App Connect Enterprise.

For more information about connecting to external WebSphere eXtreme Scale grids, see ["WebSphere](#page-289-0) [eXtreme](#page-289-0) Scale grids" on page 278.

# **Common reasons for choosing an external grid over the embedded cache**

Choose an external grid if you have any of the following requirements:

- You need to configure the grid for specific capabilities that are not supported by the embedded global cache.
- You have an architectural preference for the cached data not to be placed in the integration servers themselves.
- You want to separate the availability of the cache from the availability of the integration servers.
- You need an enterprise cache, with multiple applications (other than IBM App Connect Enterprise) that are accessing the data.
- You have (or want) sophisticated, or custom, tools to manage the cache.
- The cache needs to span multiple data centers for disaster recovery.

# **Comparison of function**

The following table shows the requirements that are supported in the embedded global cache or an external grid:

| Requirement                                                                                                                   | Embedded global cache | External<br>WXS<br>grid |
|-------------------------------------------------------------------------------------------------------------------------------|-----------------------|-------------------------|
| A<br>cache<br>is<br>available<br>to<br>IBM App<br>Connect<br>Enterprise with minimal<br>configuration                         | ✓                     |                         |
| Cache<br>components<br>are<br>hosted<br>inside<br>integration<br>server<br>processes                                          | ✓                     |                         |
| Simple<br>MbGlobalMap<br>access<br>exists<br>to<br>the<br>cache                                                               | ✓                     | ✓                       |
| Access<br>the<br>global<br>cache<br>through<br>the CacheGet, CachePut, and<br>CacheRemove<br>transforms<br>in<br>your<br>maps | ✓                     | ✓                       |
| Same cached data can be<br>accessed<br>by<br>multiple<br>integration<br>servers                                               | ✓                     | ✓                       |
| Connections<br>are<br>managed<br>by<br>IBM<br>App<br>Connect<br>Enterprise                                                    | ✓                     | ✓                       |
| Resource<br>statistics<br>and<br>activity<br>log<br>provided<br>for<br>cache<br>interactions                                  | ✓                     | ✓                       |
| Manage<br>your<br>cache<br>components<br>outside<br>of<br>IBM App Connect<br>Enterprise<br>processes                          |                       | ✓                       |
| Configure<br>the<br>number<br>of<br>partitions<br>and<br>the<br>number<br>and<br>type<br>of<br>replicas                       |                       | ✓                       |
| Configure<br>multiple<br>zones                                                                                                |                       | ✓                       |
| Define<br>your<br>own<br>backing<br>maps,<br>both<br>fixed<br>and<br>templates                                                |                       | ✓                       |

| Requirement                                                                                                                               | Embedded global cache | External<br>WXS<br>grid |
|-------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|-------------------------|
| Configure<br>your<br>preferred<br>locking<br>strategy,<br>eviction<br>strategy,<br>and<br>copy<br>mode                                    |                       | ✓                       |
| Use<br>plug-ins<br>(for<br>example,<br>eviction<br>or<br>loading)                                                                         |                       | ✓                       |
| Access<br>other<br>configuration<br>options<br>by<br>using<br>WebSphere<br>eXtreme<br>Scale<br>objectgrid.xml and<br>deployment.xml files |                       | ✓                       |
| Configure<br>the<br>grid<br>name,<br>zones,<br>quorum,<br>and<br>heartbeat<br>settings<br>on<br>the<br>components                         |                       | ✓                       |
| Enterprise<br>grid<br>capability,<br>which<br>can<br>be<br>used<br>by<br>multiple<br>applications                                         |                       | ✓                       |
| Administer<br>and<br>monitor<br>your<br>grid<br>outside<br>of<br>IBM App Connect<br>Enterprise                                            |                       | ✓                       |
| Multi-master<br>replication<br>to<br>synchronize<br>grids<br>in<br>different<br>data<br>centers                                           |                       | ✓                       |

# <span id="page-292-0"></span>*Data caching terminology*

The global cache is embedded in IBM App Connect Enterprise. You can also connect to an external WebSphere eXtreme Scale grid.

The embedded cache can be used by message flows running in any integration server, and you can set properties explicitly for each integration server. The examples in this section show integration servers that are managed by an integration node; however, the global cache can also be used by independent integration servers, which are not managed by an integration node.

The following diagram shows the embedded global cache in an integration node that contains six integration servers. Four integration servers host components for the global cache, but message flows in all six integration servers can use the cache.

![](_page_293_Figure_0.jpeg)

The following diagram shows how IBM App Connect Enterprise can connect to both an embedded cache and an external WebSphere eXtreme Scale grid. A policy is used to connect to the external grid.

![](_page_294_Figure_0.jpeg)

The following components are involved in the global cache:

#### **Catalog servers**

The catalog server is a component that is embedded in an integration server, and it controls the placement of data and monitors the health of containers. You must have at least one catalog server in your global cache.

To avoid losing cache data when a catalog server is lost, you can specify more than one catalog server. If the cache is shared by two integration servers, each of which hosts a catalog server, if one catalog server fails, the remaining catalog server can still be accessed. Having more than one catalog server can affect startup time until the cache is available.

When you are using multiple catalog servers, you can improve performance by taking the following steps:

- Provide other integration servers that host container servers only, rather than having only integration servers that host both catalog and container servers.
- Start and stop integration servers in sequence, rather than using the **mqsistart** or **mqsistop** commands to start or stop all integration servers at once. For example, start the integration servers that host catalog servers before you start the integration servers that host only container servers.

#### **Container servers**

A container server is a component that is embedded in the integration server that holds a subset of the cache data. Between them, all container servers in the global cache host all of the cache data at least once. If more than one container exists, the default cache policy ensures that all data is replicated at least once. In this way, the global cache can cope with the loss of container servers without losing data.

You can host more than one container server in a multi-instance integration node. If the active instance of the multi-instance integration node fails, the global cache switches to the container server in the standby instance.

#### **Catalog domain name**

When you are using a global cache that spans multiple integration nodes, ensure that all WebSphere eXtreme Scale servers that are clustered in one embedded grid use the same domain name. Only servers with the same domain name can participate in the same grid. WebSphere eXtreme Scale clients use the domain name to identify and distinguish between embedded grids.

Servers in different domains cannot collaborate in the same grid.

#### **Grids**

WebSphere eXtreme Scale provides a scalable, in-memory data grid. The data grid dynamically caches, partitions, replicates, and manages data across multiple servers. The catalog servers and container servers for the IBM App Connect Enterprise global cache collaborate to act as a WebSphere eXtreme Scale grid. For more information about grids, see [WebSphere](http://www.ibm.com/support/knowledgecenter/SSTVLU_8.6.1/) Extreme Scale product [documentation online](http://www.ibm.com/support/knowledgecenter/SSTVLU_8.6.1/).

#### **Maps**

Data is stored in maps. A map is a data structure that maps keys to values. One map is the default map, but the global cache can have several maps.

The cache uses WebSphere eXtreme Scale dynamic maps. Any map name is allowed, apart from names that begin with SYSTEM.BROKER, which is reserved for use by the integration node. The default map is named SYSTEM.BROKER.DEFAULTMAP; you can use or clear this map.

#### **ObjectGrid® file**

An ObjectGrid XML file is used to configure the WebSphere eXtreme Scale client. You can use this file to override WebSphere eXtreme Scale properties. For more information about configuring clients, see WebSphere Extreme Scale product [documentation](http://www.ibm.com/support/knowledgecenter/SSTVLU_8.6.1/) online.

You can configure WebSphere eXtreme Scale options by using the WXSServer policy. For more information, see ["Connecting](#page-320-0) to a WebSphere eXtreme Scale grid" on page 309.

You can use resource statistics and activity trace to monitor the status of the global cache and external grid, and to diagnose problems. You can also administer the embedded global cache by using the **mqsicacheadmin** command.

# <span id="page-296-0"></span>**Configuring the embedded global cache**

Configure the embedded global cache by setting properties in the server.conf.yaml configuration files.

# **Before you begin**

- For concept information, see "Data caching [overview"](#page-283-0) on page 272.
- When you are using the global cache, increase the JVM heap size for integration servers that are hosting cache components. For more information, see the *Planning environment capacity* section of the WebSphere Extreme Scale product [documentation](http://www.ibm.com/support/knowledgecenter/SSTVLU_8.6.1/) online.

# **About this task**

To use the global cache, set properties in the server.conf.yaml configuration files for the integration servers that will share the global cache. By default, the global cache is turned off.

You can configure the global cache by directly setting the properties in the **GlobalCache** section of the server.conf.yaml files for your integration servers. Alternatively, you can copy and paste the content of the global cache section to replace the existing content of the **GlobalCache** section of your server.conf.yaml files, and then modify as required. The **GlobalCache** section is a sub-section of the **ResourceManagers** section in the server.conf.yaml files. The sample files show how to configure the global cache for different scenarios, from a basic configuration using a single integration server that is hosting both a catalog server and a container server, to more complex configurations involving multiple integration servers.

The following sample configuration files are provided with IBM App Connect Enterprise, in the *install\_directory*\server\samples\globalcache directory. These files contain examples of various global cache configurations that you might require:

#### • **basic\_1\_catalog\_1\_container**

This scenario has one integration server, which hosts both a catalog server and a container server. It is recommended for development purposes.

#### • **basic\_1\_catalog\_4\_containers**

This scenario has four integration servers: one integration server hosts both a catalog server and a container server, and the other three integration servers host a container server each.

# • **basic\_2\_catalogs\_4\_containers**

This scenario has four integration servers: two integration servers host both a catalog server and a container server, and the other two integration servers host a container server each.

# • **ha\_multi\_instance**

This scenario has four integration servers: two integration servers host both a catalog server and a container server, and the other two integration servers host a container server each and must be used as part of a multi-instance integration node. In this scenario, a multi-instance integration node cannot be used to host an integration server with a catalog server.

Each of these sample files contains the global cache section of a server.conf.yaml configuration file. You can copy and paste the content of the global cache section to replace the existing content of the **GlobalCache** section of your server.conf.yaml files, and then modify as required.

Depending on the type of data you store in your cache, you can configure your embedded global cache to use different locking strategies, and you can configure the use of replica shards for read access. For more information, see ["Optimizing](#page-316-0) the embedded global cache for use with different types of cache data" on [page](#page-316-0) 305.

If you stop the integration server that contains the catalog server, the cache becomes unavailable. If you restart the integration server that hosts the catalog server, it can no longer communicate with the container servers in other integration servers. Although these container servers are still running, they are no longer part of the cache, and your data is lost. Therefore, you must also restart the integration servers that host the container servers.

# **Procedure**

Configure the global cache by completing the following steps:

1. Open the configuration file for your integration server (server.conf.yaml) by using a YAML editor.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor; however, you must ensure that you do not include any tab characters, which are invalid characters in YAML and would cause your configuration to fail. If you are using a plain text editor, ensure that you use a YAML validation tool to validate the content of your file. For more information about configuring an integration server, see "Configuring an integration server by modifying the [server.conf.yaml](#page-183-0) file" on [page](#page-183-0) 172.

2. Set the properties in the **GlobalCache** section of the server.conf.yaml configuration files, either directly or by copying and pasting the content of sample global cache configuration files to replace the existing content of the **GlobalCache** section.

The server.conf.yaml and sample configuration files contain information about the valid properties.

For information about configuring the global cache by using the sample configuration files, see the following topics:

- "Global cache sample: [Configuring](#page-297-0) one catalog and one container" on page 286
- "Global cache sample: Configuring one catalog and four [containers"](#page-299-0) on page 288
- "Global cache sample: Configuring two catalogs and four [containers"](#page-305-0) on page 294
- "Global cache sample: Configuring for high availability [\(multi-instance\)"](#page-311-0) on page 300
- 3. When you have modified and saved a server.conf.yaml file, restart the integration server for the changes to take effect.

For information about how to start an integration server, see "Starting an [integration](#page-261-0) server" on page [250](#page-261-0).

# <span id="page-297-0"></span>*Global cache sample: Configuring one catalog and one container*

Use this sample to create a basic global cache configuration, in which a single integration server hosts both a catalog server and a container server.

# **Before you begin**

- Read the task topic ["Configuring](#page-296-0) the embedded global cache" on page 285.
- For concept information, see "Data caching [overview"](#page-283-0) on page 272.
- When you are using the global cache, increase the JVM heap size for integration servers that are hosting cache components. For more information, see the *Planning environment capacity* section of the WebSphere Extreme Scale product [documentation](http://www.ibm.com/support/knowledgecenter/SSTVLU_8.6.1/) online.

# **About this task**

You can copy and paste the content of the global cache section of configuration files to replace the existing content of the **GlobalCache** section of your server.conf.yaml files and then modify them as required. The **GlobalCache** section is a sub-section of the **ResourceManagers** section in the server.conf.yaml files.

This sample shows how to configure the global cache for a basic scenario, using a single integration server that is hosting both a catalog server and a container server, as shown in the following diagram:

![](_page_298_Figure_0.jpeg)

For information about other samples, which show how to configure global cache for different scenarios, see the following topics:

- "Global cache sample: Configuring one catalog and four [containers"](#page-299-0) on page 288
- "Global cache sample: Configuring two catalogs and four [containers"](#page-305-0) on page 294
- "Global cache sample: Configuring for high availability [\(multi-instance\)"](#page-311-0) on page 300

# **Procedure**

Complete the following steps to create a basic global cache configuration, in which a single integration server hosts both a catalog server and a container server:

- 1. Create an integration server called integrationServer1.
- 2. Open the configuration file for your integration server (integrationServer1\server.conf.yaml) by using a YAML editor.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor; however, you must ensure that you do not include any tab characters, which are invalid characters in YAML and would cause your configuration to fail. If you are using a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

3. Copy and paste the content of the **GlobalCache** section in the supplied server.conf.yaml sample file (in the *install\_directory*\server\samples\globalcache \basic\_1\_catalog\_1\_container folder) to replace the existing content of the **GlobalCache** section of your server.conf.yaml file.

The **GlobalCache** section is a sub-section of the **ResourceManagers** section in the server.conf.yaml file.

```
# Integration server configuration file for use as global cache container
# Provides a "basic" configuration with a single integration server acting as both a catalog
 server and a container server
#
# General notes:
# - Integration server will load server.conf.yaml from directory set via --work-dir
# - To ensure valid YAML avoid any use of TAB characters
```
# - File paths may be taken as absolute, or relative to the integration server's work directory # GlobalCache: cacheOn: true # Set to true to enable Global Cache functionality # When using Global Cache it is advisable to change your jvmMinHeapSize and jvmMaxHeapSize depending on # the number of live objects in the heap, complexity of live objects in the heap and number of available cores. # see https://www.ibm.com/support/ knowledgecenter/SSTVLU\_8.6.0/com.ibm.websphere.extremescale.doc/cxsjvmtune.html cacheServerName: 'MyCatalogServer1' # The name of this cache server component (a cache server component can be a catalog and/or a container); it must be unique in your global cache system catalogServiceEndPoints: 'localhost:2800' # Comma-separated list of hostnames and ports for the catalog servers to use, e.g. 'localhost:2800' catalogDomainName: 'WMB\_MyCacheDomain' # Name of the shared global cache domain; this value should be shared by all catalog servers in the same domain catalogClusterEndPoints: 'MyCatalogServer1:localhost:2803:2801' # Comma-separated list of catalog server connection details in the format 'cacheServerName:catalogCacheServerHost:HAPort:clientPort' # If this is a catalog server, cacheServerName should match the value above, and if not, it will be the value used on the integration server hosting it # The list should be in the same order for all catalog and container servers which are interacting together in the same domain enableCatalogService: true # Set to true to launch a catalog service cache server component in this integration server enableContainerService: true # Set to true to launch a container service cache server component in this integration server enableJMX: true # Allow admin access to this container service via JMX listenerHost: 'localhost' # Comma-separated list of hostnames for this cacheServer component, e.g. 'localhost,myserver.mycompany.com' listenerPort: 2800 # Port number this cache server listens on; it must be unique on this machine # Four consecutive ports are assigned, e.g. 2800 for catalogCacheServerListenerPort, 2801 for clientPort, 2802 for JMXServicePort, 2803 for HAPort #deploymentPolicyCustomFile: '' # Override the deployment policy file (default is <install directory>/server/cachesupport/config/deployment.xml) #objectGridCustomFile: '' # Override the ObjectGrid file (default is <install directory>/server/cachesupport/config/objectgrid\_xio.xml) #overrideTraceSpec: '' # Set a trace level for the cache server components, e.g. ObjectGrid\*=event=enabled #clientsDefaultToSSL: false # Set to true to enable SSL for any client connections to the cache servers #sslAlias: '' # SSL Alias to use for the cache server component #sslProtocol: '' # SSL Protocol to use for SSL connections eg. default is "TLSv1.2"

4. Restart the integration server for the changes to take effect.

When it is restarted, integrationServer1 will be both a catalog server and a container server.

#### **What to do next**

If you have only one catalog server and you stop it, the cache becomes unavailable and your data is lost. However, if you have multiple catalog servers, one of them can be stopped and restarted without losing data; your data is lost only if all catalog servers are stopped.

# <span id="page-299-0"></span>*Global cache sample: Configuring one catalog and four containers*

Use this sample to create a global cache configuration involving four integration servers, one of which hosts both a catalog server and a container server, while the other three integration servers host a container server each.

# **Before you begin**

- Read the task topic ["Configuring](#page-296-0) the embedded global cache" on page 285.
- For concept information, see "Data caching [overview"](#page-283-0) on page 272.

• When you are using the global cache, increase the JVM heap size for integration servers that are hosting cache components. For more information, see the *Planning environment capacity* section of the WebSphere Extreme Scale product [documentation](http://www.ibm.com/support/knowledgecenter/SSTVLU_8.6.1/) online.

# **About this task**

You can copy and paste the content of the global cache section of configuration files to replace the existing content of the **GlobalCache** section of your server.conf.yaml files and then modify them as required. The **GlobalCache** section is a sub-section of the **ResourceManagers** section in the server.conf.yaml files.

This sample shows how to configure a global cache to be used by four integration servers: one integration server hosts both a catalog server and a container server, and the other three integration servers host a container server each, as shown in the following diagram:

![](_page_300_Figure_4.jpeg)

This scenario is equivalent to the default cache policy in previous versions of IBM Integration Bus and WebSphere Message Broker. It is also equivalent to the "policy\_two\_brokers" cache policy XML file, which used one catalog server.

For information about other samples, which show how to configure global cache for different scenarios, see the following topics:

- "Global cache sample: [Configuring](#page-297-0) one catalog and one container" on page 286
- "Global cache sample: Configuring two catalogs and four [containers"](#page-305-0) on page 294
- "Global cache sample: Configuring for high availability [\(multi-instance\)"](#page-311-0) on page 300

### **Procedure**

Complete the following steps to create a global cache configuration involving four integration servers, one of which hosts both a catalog server and a container server, and the other three host a container server each:

- 1. Create four integration servers called integrationServer1, integrationServer2, integrationServer3, and integrationServer4.
- 2. Open the configuration files for your integration servers (integrationServer<n> \server.conf.yaml) by using a YAML editor.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor; however, you must ensure that you do not include any tab characters, which are invalid characters in YAML and would cause your configuration to fail. If you are using a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

3. Copy and paste the content of the **GlobalCache** section in the supplied server.conf.yaml sample files (in the *install\_directory*\server\samples\globalcache \basic\_1\_catalog\_4\_containers folder) to replace the existing content of the **GlobalCache** section of your corresponding integrationServer<n>\server.conf.yaml files.

The **GlobalCache** section is a sub-section of the **ResourceManagers** section in the server.conf.yaml files.

#### **integrationServer1.server.conf.yaml:**

```
# Integration server configuration file for use as global cache container
# Provides an equivalent to the "default" configuration in previous versions of IBM
 Integration Bus and Websphere Message Broker
# Uses four integration servers where one is both a catalog server and a container server,
 and the other three are container servers
#
# General notes :
# - Integration Server will load server.conf.yaml from directory set via --work-dir
# - To ensure valid YAML avoid any use of TAB characters
# - File paths may be taken as absolute, or relative to the integration server's work
 directory
#
 GlobalCache:
 cacheOn: true # Set to true to enable Global Cache
 functionality
 # When using Global Cache it is advisable
 to change your jvmMinHeapSize and jvmMaxHeapSize depending on 
 # the number of live objects in the heap,
 complexity of live objects in the heap and number of available cores.
 # see https://www.ibm.com/support/
knowledgecenter/SSTVLU_8.6.0/com.ibm.websphere.extremescale.doc/cxsjvmtune.html 
 cacheServerName: 'MyCatalogServer1' # The name of this cache server component
 (a cache server component can be a catalog and/or a container); it must be unique in your
 global cache system
 catalogServiceEndPoints: 'localhost:2800' # Comma-separated list of hostnames and
 ports for the catalog servers to use, e.g. 'localhost:2800'
 catalogDomainName: 'WMB_MyCacheDomain' # Name of the shared global cache domain;
 this value should be shared by all catalog servers in the same domain
 catalogClusterEndPoints: 'MyCatalogServer1:localhost:2803:2801'
 # Comma-separated list of catalog server
 connection details in the format 'cacheServerName:catalogCacheServerHost:HAPort:clientPort'
 # If this is a catalog server,
 cacheServerName should match the value above, and if not, it will be the value used on the
 integration server hosting it
 # The list should be in the same order
 for all catalog and container servers which are interacting together in the same domain
 enableCatalogService: true # Set to true to launch a catalog service
 cache server component in this integration server
```

```
 enableContainerService: true # Set to true to launch a container
 service cache server component in this integration server
 enableJMX: true # Allow admin access to this container
 service via JMX 
 listenerHost: 'localhost' # Comma-separated list of hostnames for
 this cacheServer component, e.g. 'localhost,myserver.mycompany.com'
 listenerPort: 2800 # Port number this cache server listens
 on; it must be unique on this machine
 # Four consecutive ports are assigned,
 e.g. 2800 for catalogCacheServerListenerPort, 2801 for clientPort, 2802 for JMXServicePort,
 2803 for HAPort
 #deploymentPolicyCustomFile: '' # Override the deployment policy file
 (default is <install directory>/server/cachesupport/config/deployment.xml)
 #objectGridCustomFile: '' # Override the ObjectGrid file (default
 is <install directory>/server/cachesupport/config/objectgrid_xio.xml)
 #overrideTraceSpec: '' # Set a trace level for the cache server
 components, e.g. ObjectGrid*=event=enabled 
 #clientsDefaultToSSL: false # Set to true to enable SSL for any
 client connections to the cache servers
 #sslAlias: '' # SSL Alias to use for the cache server
 component 
 #sslProtocol: '' # SSL Protocol to use for SSL connections
 eg. default is "TLSv1.2"
```
#### **integrationServer2.server.conf.yaml:**

```
# Integration server configuration file for use as global cache container
# Provides an equivalent to the "default" configuration in previous versions of IBM
 Integration Bus and Websphere Message Broker
# Uses four integration servers where one is both a catalog server and a container server,
 and the other three are container servers
#
# General notes :
# - Integration Server will load server.conf.yaml from directory set via --work-dir
# - To ensure valid YAML avoid any use of TAB characters
# - File paths may be taken as absolute, or relative to the integration server's work
 directory
#
 GlobalCache:
 cacheOn: true # Set to true to enable Global Cache
 functionality
 # When using Global Cache it is advisable
 to change your jvmMinHeapSize and jvmMaxHeapSize depending on 
 # the number of live objects in the heap,
 complexity of live objects in the heap and number of available cores.
 # see https://www.ibm.com/support/
knowledgecenter/SSTVLU_8.6.0/com.ibm.websphere.extremescale.doc/cxsjvmtune.html 
 cacheServerName: 'MyContainerServer2' # The name of this cache server component
 (a cache server component can be a catalog and/or a container); it must be unique in your
 global cache system
 catalogServiceEndPoints: 'localhost:2800' # Comma-separated list of hostnames and
 ports for the catalog servers to use, e.g. 'localhost:2800'
 catalogDomainName: 'WMB_MyCacheDomain' # Name of the shared global cache domain;
 this value should be shared by all catalog servers in the same domain
 catalogClusterEndPoints: 'MyCatalogServer1:localhost:2803:2801'
 # Comma-separated list of catalog server
 connection details in the format 'cacheServerName:catalogCacheServerHost:HAPort:clientPort'
 # If this is a catalog server,
 cacheServerName should match the value above, and if not, it will be the value used on the
 integration server hosting it
 # The list should be in the same order
 for all catalog and container servers which are interacting together in the same domain
 enableCatalogService: false # Set to true to launch a catalog service
 cache server component in this integration server
 enableContainerService: true # Set to true to launch a container
 service cache server component in this integration server
 enableJMX: true # Allow admin access to this container
 service via JMX 
 listenerHost: 'localhost' # Comma-separated list of hostnames for
 this cacheServer component, e.g. 'localhost,myserver.mycompany.com'
 listenerPort: 2804 # Port number this cache server listens
 on; it must be unique on this machine
 # Four consecutive ports are assigned,
 e.g. 2804 for catalogCacheServerListenerPort, 2805 for clientPort, 2806 for JMXServicePort,
 2807 for HAPort
 #deploymentPolicyCustomFile: '' # Override the deployment policy file
 (default is <install directory>/server/cachesupport/config/deployment.xml)
```

```
 #objectGridCustomFile: '' # Override the ObjectGrid file (default
 is <install directory>/server/cachesupport/config/objectgrid_xio.xml)
 #overrideTraceSpec: '' # Set a trace level for the cache server
 components, e.g. ObjectGrid*=event=enabled 
 #clientsDefaultToSSL: false # Set to true to enable SSL for any
 client connections to the cache servers
 #sslAlias: '' # SSL Alias to use for the cache server
 component
 #sslProtocol: '' # SSL Protocol to use for SSL connections
 eg. default is "TLSv1.2"
```
#### **integrationServer3.server.conf.yaml:**

```
# Integration server configuration file for use as global cache container
# Provides an equivalent to the "default" configuration in previous versions of IBM
 Integration Bus and Websphere Message Broker
# Uses four integration servers where one is both a catalog server and a container server,
 and the other three are container servers
#
# General notes :
# - Integration Server will load server.conf.yaml from directory set via --work-dir
# - To ensure valid YAML avoid any use of TAB characters
# - File paths may be taken as absolute, or relative to the integration server's work
 directory
#
 GlobalCache:
 cacheOn: true # Set to true to enable Global Cache
 functionality
 # When using Global Cache it is advisable
 to change your jvmMinHeapSize and jvmMaxHeapSize depending on 
 # the number of live objects in the heap,
 complexity of live objects in the heap and number of available cores.
 # see https://www.ibm.com/support/
knowledgecenter/SSTVLU_8.6.0/com.ibm.websphere.extremescale.doc/cxsjvmtune.html 
 cacheServerName: 'MyContainerServer3' # The name of this cache server component
 (a cache server component can be a catalog and/or a container); it must be unique in your
 global cache system
 catalogServiceEndPoints: 'localhost:2800' # Comma-separated list of hostnames and
 ports for the catalog servers to use, e.g. 'localhost:2800'
 catalogDomainName: 'WMB_MyCacheDomain' # Name of the shared global cache domain;
 this value should be shared by all catalog servers in the same domain
 catalogClusterEndPoints: 'MyCatalogServer1:localhost:2803:2801'
 # Comma-separated list of catalog server
 connection details in the format 'cacheServerName:catalogCacheServerHost:HAPort:clientPort'
 # If this is a catalog server,
 cacheServerName should match the value above, and if not, it will be the value used on the
 integration server hosting it
 # The list should be in the same order
 for all catalog and container servers which are interacting together in the same domain
 enableCatalogService: false # Set to true to launch a catalog service
 cache server component in this integration server
 enableContainerService: true # Set to true to launch a container
 service cache server component in this integration server
 enableJMX: true # Allow admin access to this container
 service via JMX 
 listenerHost: 'localhost' # Comma-separated list of hostnames for
 this cacheServer component, e.g. 'localhost,myserver.mycompany.com'
 listenerPort: 2808 # Port number this cache server listens
 on; it must be unique on this machine
 # Four consecutive ports are assigned,
 e.g. 2808 for catalogCacheServerListenerPort, 2809 for clientPort, 2810 for JMXServicePort,
 2811 for HAPort
 #deploymentPolicyCustomFile: '' # Override the deployment policy file
 (default is <install directory>/server/cachesupport/config/deployment.xml)
 #objectGridCustomFile: '' # Override the ObjectGrid file (default
 is <install directory>/server/cachesupport/config/objectgrid_xio.xml)
 #overrideTraceSpec: '' # Set a trace level for the cache server
 components, e.g. ObjectGrid*=event=enabled 
 #clientsDefaultToSSL: false # Set to true to enable SSL for any
 client connections to the cache servers
 #sslAlias: '' # SSL Alias to use for the cache server
 component
```

```
 eg. default is "TLSv1.2"
```
#### **integrationServer4.server.conf.yaml:**

# Integration server configuration file for use as global cache container # Provides an equivalent to the "default" configuration in previous versions of IBM Integration Bus and Websphere Message Broker # Uses four integration servers where one is both a catalog server and a container server, and the other three are container servers # # General notes : # - Integration Server will load server.conf.yaml from directory set via --work-dir # - To ensure valid YAML avoid any use of TAB characters # - File paths may be taken as absolute, or relative to the integration server's work directory # GlobalCache: cacheOn: true # Set to true to enable Global Cache functionality # When using Global Cache it is advisable to change your jvmMinHeapSize and jvmMaxHeapSize depending on # the number of live objects in the heap, complexity of live objects in the heap and number of available cores. # see https://www.ibm.com/support/ knowledgecenter/SSTVLU\_8.6.0/com.ibm.websphere.extremescale.doc/cxsjvmtune.html cacheServerName: 'MyContainerServer4' # The name of this cache server component (a cache server component can be a catalog and/or a container); it must be unique in your global cache system catalogServiceEndPoints: 'localhost:2800' # Comma-separated list of hostnames and ports for the catalog servers to use, e.g. 'localhost:2800' catalogDomainName: 'WMB\_MyCacheDomain' # Name of the shared global cache domain; this value should be shared by all catalog servers in the same domain catalogClusterEndPoints: 'MyCatalogServer1:localhost:2803:2801' # Comma-separated list of catalog server connection details in the format 'cacheServerName:catalogCacheServerHost:HAPort:clientPort' # If this is a catalog server, cacheServerName should match the value above, and if not, it will be the value used on the integration server hosting it # The list should be in the same order for all catalog and container servers which are interacting together in the same domain enableCatalogService: false # Set to true to launch a catalog service cache server component in this integration server enableContainerService: true # Set to true to launch a container service cache server component in this integration server enableJMX: true # Allow admin access to this container service via JMX listenerHost: 'localhost' # Comma-separated list of hostnames for this cacheServer component, e.g. 'localhost,myserver.mycompany.com' listenerPort: 2812 # Port number this cache server listens on; it must be unique on this machine # Four consecutive ports are assigned, e.g. 2812 for catalogCacheServerListenerPort, 2813 for clientPort, 2814 for JMXServicePort, 2815 for HAPort #deploymentPolicyCustomFile: '' # Override the deployment policy file (default is <install directory>/server/cachesupport/config/deployment.xml) #objectGridCustomFile: '' # Override the ObjectGrid file (default is <install directory>/server/cachesupport/config/objectgrid\_xio.xml) #overrideTraceSpec: '' # Set a trace level for the cache server components, e.g. ObjectGrid\*=event=enabled #clientsDefaultToSSL: false # Set to true to enable SSL for any client connections to the cache servers #sslAlias: '' # SSL Alias to use for the cache server component #sslProtocol: '' # SSL Protocol to use for SSL connections eg. default is "TLSv1.2"

4. Restart the integration servers for the changes to take effect.

When they are restarted, integrationServer1 will be both a catalog server and a container server, and integrationServer2, integrationServer3, and integrationServer4 will be container servers.

# **What to do next**

If you have only one catalog server and you stop it, the cache becomes unavailable and your data is lost. However, if you have multiple catalog servers, one of them can be stopped and restarted without losing data; your data is lost only if all catalog servers are stopped.

# <span id="page-305-0"></span>*Global cache sample: Configuring two catalogs and four containers*

Use this sample to create a global cache configuration involving four integration servers, two of which host both a catalog server and a container server, while the other two integration servers host a container server each.

# **Before you begin**

- Read the task topic ["Configuring](#page-296-0) the embedded global cache" on page 285.
- For concept information, see "Data caching [overview"](#page-283-0) on page 272.
- When you are using the global cache, increase the JVM heap size for integration servers that are hosting cache components. For more information, see the *Planning environment capacity* section of the WebSphere Extreme Scale product [documentation](http://www.ibm.com/support/knowledgecenter/SSTVLU_8.6.1/) online.

# **About this task**

You can copy and paste the content of the global cache section of configuration files to replace the existing content of the **GlobalCache** section of your server.conf.yaml files and then modify them as required. The **GlobalCache** section is a sub-section of the **ResourceManagers** section in the server.conf.yaml files.

This sample shows how to configure a global cache to be used by four integration servers: two integration servers host both a catalog server and a container server, and the other two integration servers host a container server each, as shown in the following diagram:

![](_page_306_Figure_0.jpeg)

This scenario is equivalent to the "policy\_one\_broker\_ha" and "policy\_two\_brokers\_ha" cache policy XML files in previous versions of IBM Integration Bus and WebSphere Message Broker. It covers a similar highavailability configuration as the two XML files, by making use of two catalog servers.

For information about other samples, which show how to configure global cache for different scenarios, see the following topics:

- "Global cache sample: [Configuring](#page-297-0) one catalog and one container" on page 286
- "Global cache sample: Configuring one catalog and four [containers"](#page-299-0) on page 288
- "Global cache sample: Configuring for high availability [\(multi-instance\)"](#page-311-0) on page 300

# **Procedure**

Complete the following steps to create a global cache configuration involving four integration servers, two of which host both a catalog server and a container server, and the other two host a container server each:

1. Create four integration servers called integrationServer1, integrationServer2, integrationServer3, and integrationServer4.

2. Open the configuration files for your integration servers (integrationServer<n> \server.conf.yaml) by using a YAML editor.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor; however, you must ensure that you do not include any tab characters, which are invalid characters in YAML and would cause your configuration to fail. If you are using a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

3. Copy and paste the content of the **GlobalCache** section in the supplied server.conf.yaml sample files (in the *install\_directory*\server\samples\globalcache \basic\_2\_catalogs\_4\_containers folder) to replace the existing content of the **GlobalCache** section of your corresponding integrationServer<n>\server.conf.yaml files.

The **GlobalCache** section is a sub-section of the **ResourceManagers** section in the server.conf.yaml files.

#### **integrationServer1.server.conf.yaml:**

```
# Integration server configuration file for use as global cache container
# Provides an equivalent to the "One Broker HA" and Two Brokers HA" Cache Policy XML
 configurations in previous versions of IBM Integration Bus and Websphere Message Broker
# Uses four integration servers where two are both a catalog server and a container server,
 and the other two are container servers
#
# General notes :
# - Integration Server will load server.conf.yaml from directory set via --work-dir
# - To ensure valid YAML avoid any use of TAB characters
# - File paths may be taken as absolute, or relative to the integration server's work
 directory
#
 GlobalCache:
 cacheOn: true # Set to true to enable
 Global Cache functionality
 # When using Global Cache it
 is advisable to change your jvmMinHeapSize and jvmMaxHeapSize depending on 
 # the number of live objects
 in the heap, complexity of live objects in the heap and number of available cores.
 # see https://www.ibm.com/
support/knowledgecenter/SSTVLU_8.6.0/com.ibm.websphere.extremescale.doc/cxsjvmtune.html 
 cacheServerName: 'MyCatalogServer1' # The name of this cache
 server component (a cache server component can be a catalog and/or a container); it must be
 unique in your global cache system
 catalogServiceEndPoints: 'localhost:2800,localhost:2804' # Comma-separated list of
 hostnames and ports for the catalog servers to use, e.g. 'localhost:2800'
 catalogDomainName: 'WMB_MyCacheDomain' # Name of the shared global
 cache domain; this value should be shared by all catalog servers in the same domain
 catalogClusterEndPoints:
 'MyCatalogServer1:localhost:2803:2801,MyCatalogServer2:localhost:2807:2805'
 #
 Comma-separated list of catalog server connection details in the format
 'cacheServerName:catalogCacheServerHost:HAPort:clientPort'
 # If this is a catalog
 server, cacheServerName should match the value above, and if not, it will be the value used
 on the integration server hosting it
 # The list should be in the
 same order for all catalog and container servers which are interacting together in the same
 domain
 enableCatalogService: true # Set to true to launch a
 catalog service cache server component in this integration server
 enableContainerService: true # Set to true to launch a
 container service cache server component in this integration server
 enableJMX: true # Allow admin access to this
 container service via JMX 
 listenerHost: 'localhost' # Comma-separated list of
 hostnames for this cacheServer component, e.g. 'localhost,myserver.mycompany.com'
 listenerPort: 2800 # Port number this cache
 server listens on; it must be unique on this machine
 # Four consecutive ports
 are assigned, e.g. 2800 for catalogCacheServerListenerPort, 2801 for clientPort, 2802 for
 JMXServicePort, 2803 for HAPort
 #deploymentPolicyCustomFile: '' # Override the deployment
 policy file (default is <install directory>/server/cachesupport/config/deployment.xml)
 #objectGridCustomFile: '' # Override the ObjectGrid
 file (default is <install directory>/server/cachesupport/config/objectgrid_xio.xml)
```

```
 #overrideTraceSpec: '' # Set a trace level for the
 cache server components, e.g. ObjectGrid*=event=enabled 
 #clientsDefaultToSSL: false # Set to true to enable SSL
 for any client connections to the cache servers
 #sslAlias: '' # SSL Alias to use for the
 cache server component
 #sslProtocol: '' # SSL Protocol to use for SSL
 connections eg. default is "TLSv1.2"
```
#### **integrationServer2.server.conf.yaml:**

# Integration server configuration file for use as global cache container # Provides an equivalent to the "One Broker HA" and Two Brokers HA" Cache Policy XML configurations in previous versions of IBM Integration Bus and Websphere Message Broker # Uses four integration servers where two are both a catalog server and a container server, and the other two are container servers # # General notes : # - Integration Server will load server.conf.yaml from directory set via --work-dir # - To ensure valid YAML avoid any use of TAB characters # - File paths may be taken as absolute, or relative to the integration server's work directory # GlobalCache: cacheOn: true # Set to true to enable Global Cache functionality # When using Global Cache it is advisable to change your jvmMinHeapSize and jvmMaxHeapSize depending on # the number of live objects in the heap, complexity of live objects in the heap and number of available cores. # see https://www.ibm.com/ support/knowledgecenter/SSTVLU\_8.6.0/com.ibm.websphere.extremescale.doc/cxsjvmtune.html cacheServerName: 'MyCatalogServer2' # The name of this cache server component (a cache server component can be a catalog and/or a container); it must be unique in your global cache system catalogServiceEndPoints: 'localhost:2800,localhost:2804' # Comma-separated list of hostnames and ports for the catalog servers to use, e.g. 'localhost:2800' catalogDomainName: 'WMB\_MyCacheDomain' # Name of the shared global cache domain; this value should be shared by all catalog servers in the same domain catalogClusterEndPoints: 'MyCatalogServer1:localhost:2803:2801,MyCatalogServer2:localhost:2807:2805' # Comma-separated list of catalog server connection details in the format 'cacheServerName:catalogCacheServerHost:HAPort:clientPort' # If this is a catalog server, cacheServerName should match the value above, and if not, it will be the value used on the integration server hosting it # The list should be in the same order for all catalog and container servers which are interacting together in the same domain enableCatalogService: true # Set to true to launch a catalog service cache server component in this integration server enableContainerService: true # Set to true to launch a container service cache server component in this integration server enableJMX: true # Allow admin access to this container service via JMX listenerHost: 'localhost' # Comma-separated list of hostnames for this cacheServer component, e.g. 'localhost,myserver.mycompany.com' listenerPort: 2804 # Port number this cache server listens on; it must be unique on this machine # Four consecutive ports are assigned, e.g. 2804 for catalogCacheServerListenerPort, 2805 for clientPort, 2806 for JMXServicePort, 2807 for HAPort #deploymentPolicyCustomFile: '' # Override the deployment policy file (default is <install directory>/server/cachesupport/config/deployment.xml) #objectGridCustomFile: '' # Override the ObjectGrid file (default is <install directory>/server/cachesupport/config/objectgrid\_xio.xml) #overrideTraceSpec: '' # Set a trace level for the cache server components, e.g. ObjectGrid\*=event=enabled #clientsDefaultToSSL: false # Set to true to enable SSL for any client connections to the cache servers #sslAlias: '' # SSL Alias to use for the cache server component #sslProtocol: '' # SSL Protocol to use for SSL connections eg. default is "TLSv1.2"

#### **integrationServer3.server.conf.yaml:**

# Integration server configuration file for use as global cache container # Provides an equivalent to the "One Broker HA" and Two Brokers HA" Cache Policy XML configurations in previous versions of IBM Integration Bus and Websphere Message Broker # Uses four integration servers where two are both a catalog server and a container server, and the other two are container servers # # General notes : # - Integration Server will load server.conf.yaml from directory set via --work-dir # - To ensure valid YAML avoid any use of TAB characters # - File paths may be taken as absolute, or relative to the integration server's work directory # GlobalCache: cacheOn: true # Set to true to enable Global Cache functionality # When using Global Cache it is advisable to change your jvmMinHeapSize and jvmMaxHeapSize depending on # the number of live objects in the heap, complexity of live objects in the heap and number of available cores. # see https://www.ibm.com/ support/knowledgecenter/SSTVLU\_8.6.0/com.ibm.websphere.extremescale.doc/cxsjvmtune.html cacheServerName: 'MyContainerServer3' # The name of this cache server component (a cache server component can be a catalog and/or a container); it must be unique in your global cache system catalogServiceEndPoints: 'localhost:2800,localhost:2804' # Comma-separated list of hostnames and ports for the catalog servers to use, e.g. 'localhost:2800' catalogDomainName: 'WMB\_MyCacheDomain' # Name of the shared global cache domain; this value should be shared by all catalog servers in the same domain catalogClusterEndPoints: 'MyCatalogServer1:localhost:2803:2801,MyCatalogServer2:localhost:2807:2805' # Comma-separated list of catalog server connection details in the format 'cacheServerName:catalogCacheServerHost:HAPort:clientPort' # If this is a catalog server, cacheServerName should match the value above, and if not, it will be the value used on the integration server hosting it # The list should be in the same order for all catalog and container servers which are interacting together in the same domain enableCatalogService: false # Set to true to launch a catalog service cache server component in this integration server enableContainerService: true # Set to true to launch a container service cache server component in this integration server enableJMX: true # Allow admin access to this container service via JMX listenerHost: 'localhost' # Comma-separated list of hostnames for this cacheServer component, e.g. 'localhost,myserver.mycompany.com' listenerPort: 2808 # Port number this cache server listens on; it must be unique on this machine # Four consecutive ports are assigned, e.g. 2808 for catalogCacheServerListenerPort, 2809 for clientPort, 2810 for JMXServicePort, 2811 for HAPort #deploymentPolicyCustomFile: '' # Override the deployment policy file (default is <install directory>/server/cachesupport/config/deployment.xml) #objectGridCustomFile: '' # Override the ObjectGrid file (default is <install directory>/server/cachesupport/config/objectgrid\_xio.xml) #overrideTraceSpec: '' # Set a trace level for the cache server components, e.g. ObjectGrid\*=event=enabled #clientsDefaultToSSL: false # Set to true to enable SSL for any client connections to the cache servers #sslAlias: '' # SSL Alias to use for the cache server component #sslProtocol: '' # SSL Protocol to use for SSL connections eg. default is "TLSv1.2"

**integrationServer4.server.conf.yaml:**

# Integration server configuration file for use as global cache container # Provides an equivalent to the "One Broker HA" and Two Brokers HA" Cache Policy XML configurations in previous versions of IBM Integration Bus and Websphere Message Broker # Uses four integration servers where two are both a catalog server and a container server, and the other two are container servers #

# General notes : # - Integration Server will load server.conf.yaml from directory set via --work-dir # - To ensure valid YAML avoid any use of TAB characters # - File paths may be taken as absolute, or relative to the integration server's work directory # GlobalCache: cacheOn: true # Set to true to enable Global Cache functionality # When using Global Cache it is advisable to change your jvmMinHeapSize and jvmMaxHeapSize depending on # the number of live objects in the heap, complexity of live objects in the heap and number of available cores. # see https://www.ibm.com/ support/knowledgecenter/SSTVLU\_8.6.0/com.ibm.websphere.extremescale.doc/cxsjvmtune.html cacheServerName: 'MyContainerServer4' # The name of this cache server component (a cache server component can be a catalog and/or a container); it must be unique in your global cache system catalogServiceEndPoints: 'localhost:2800,localhost:2804' # Comma-separated list of hostnames and ports for the catalog servers to use, e.g. 'localhost:2800' catalogDomainName: 'WMB\_MyCacheDomain' # Name of the shared global cache domain; this value should be shared by all catalog servers in the same domain catalogClusterEndPoints: 'MyCatalogServer1:localhost:2803:2801,MyCatalogServer2:localhost:2807:2805' # Comma-separated list of catalog server connection details in the format 'cacheServerName:catalogCacheServerHost:HAPort:clientPort' # If this is a catalog server, cacheServerName should match the value above, and if not, it will be the value used on the integration server hosting it # The list should be in the same order for all catalog and container servers which are interacting together in the same domain enableCatalogService: false # Set to true to launch a catalog service cache server component in this integration server enableContainerService: true # Set to true to launch a container service cache server component in this integration server enableJMX: true # Allow admin access to this container service via JMX listenerHost: 'localhost' # Comma-separated list of hostnames for this cacheServer component, e.g. 'localhost,myserver.mycompany.com' listenerPort: 2812 # Port number this cache server listens on; it must be unique on this machine # Four consecutive ports are assigned, e.g. 2812 for catalogCacheServerListenerPort, 2813 for clientPort, 2814 for JMXServicePort, 2815 for HAPort #deploymentPolicyCustomFile: '' # Override the deployment policy file (default is <install directory>/server/cachesupport/config/deployment.xml) #objectGridCustomFile: '' # Override the ObjectGrid file (default is <install directory>/server/cachesupport/config/objectgrid\_xio.xml) #overrideTraceSpec: '' # Set a trace level for the cache server components, e.g. ObjectGrid\*=event=enabled #clientsDefaultToSSL: false # Set to true to enable SSL for any client connections to the cache servers #sslAlias: '' # SSL Alias to use for the cache server component #sslProtocol: '' # SSL Protocol to use for SSL connections eg. default is "TLSv1.2"

4. Restart the integration servers for the changes to take effect.

When they are restarted, integrationServer1 and integrationServer2 will be both catalog servers and container servers, while integrationServer3 and integrationServer4 will be container servers.

# **What to do next**

If you have only one catalog server and you stop it, the cache becomes unavailable and your data is lost. However, if you have multiple catalog servers, one of them can be stopped and restarted without losing data; your data is lost only if all catalog servers are stopped.

# <span id="page-311-0"></span>*Global cache sample: Configuring for high availability (multi-instance)*

Use this sample to create a global cache configuration involving three integration servers, two of which host both a catalog server and a container server. The other integration server hosts only a container server, and must be used as part of a multi-instance integration node.

# **Before you begin**

- Read the task topic ["Configuring](#page-296-0) the embedded global cache" on page 285.
- For concept information, see "Data caching [overview"](#page-283-0) on page 272.
- When you are using the global cache, increase the JVM heap size for integration servers that are hosting cache components. For more information, see the *Planning environment capacity* section of the WebSphere Extreme Scale product [documentation](http://www.ibm.com/support/knowledgecenter/SSTVLU_8.6.1/) online.

# **About this task**

You can copy and paste the content of the global cache section of configuration files to replace the existing content of the **GlobalCache** section of your server.conf.yaml files and then modify them as required. The **GlobalCache** section is a sub-section of the **ResourceManagers** section in the server.conf.yaml files.

This sample shows how to configure a global cache to be used by three integration servers: two integration servers host both a catalog server and a container server, while the other integration server hosts only a container server, and must be used as part of a multi-instance integration node. In this scenario, a multi-instance integration node cannot be used to host an integration server with a catalog server.

![](_page_312_Figure_0.jpeg)

This scenario is equivalent to the policy\_multi\_instance cache policy XML file in previous versions of IBM Integration Bus and WebSphere Message Broker. It covers a similar multi-instance integration node configuration as the XML file.

For information about other samples, which show how to configure global cache for different scenarios, see the following topics:

- "Global cache sample: [Configuring](#page-297-0) one catalog and one container" on page 286
- "Global cache sample: Configuring one catalog and four [containers"](#page-299-0) on page 288
- "Global cache sample: Configuring two catalogs and four [containers"](#page-305-0) on page 294

Complete the following steps to create a global cache configuration involving three integration servers, two of which host both a catalog server and a container server, while the other integration server hosts only a container server, and must be used as part of a multi-instance integration node:

- 1. Create two integration servers called integrationServer1 and integrationServer2.
- 2. Open the configuration files for your integration servers

(integrationServer1\server.conf.yaml and integrationServer2\server.conf.yaml) by using a YAML editor.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor; however, you must ensure that you do not include any tab characters, which are invalid characters in YAML and would cause your configuration to fail. If you are using a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

3. Copy and paste the content of the **GlobalCache** section from the supplied

integrationServer1.server.conf.yaml and integrationServer2.server.conf.yaml sample files in the *install\_directory*\server\samples\globalcache\ha\_multi\_instance folder, to replace the existing content of the **GlobalCache** sections of your corresponding integrationServer1\server.conf.yaml and integrationServer2\server.conf.yaml files.

The **GlobalCache** section is a sub-section of the **ResourceManagers** section in the server.conf.yaml file.

#### **integrationServer1.server.conf.yaml:**

```
# Integration server configuration file for use as global cache container
# Provides an equivalent to the "Muti-Instance" Cache Policy XML configuration in previous
 versions of IBM Integration Bus and Websphere Message Broker
# Uses two integration servers (1 and 2) that are both a catalog server and a container
 server
# It also uses an integration server (3) which is a container server; this integration server
 must be part of a multi-instance integration node
# A multi-instance integration node cannot be used to host an integration server with a
 catalog server
#
# General notes :
# - Integration Server will load server.conf.yaml from directory set via --work-dir
# - To ensure valid YAML avoid any use of TAB characters
# - File paths may be taken as absolute, or relative to the integration server's work
 directory
#
 GlobalCache:
 cacheOn: true # Set to true to enable
 Global Cache functionality
 # When using Global Cache it
 is advisable to change your jvmMinHeapSize and jvmMaxHeapSize depending on 
 # the number of live objects
 in the heap, complexity of live objects in the heap and number of available cores.
 # see https://www.ibm.com/
support/knowledgecenter/SSTVLU_8.6.0/com.ibm.websphere.extremescale.doc/cxsjvmtune.html 
 cacheServerName: 'MyCatalogServer1' # The name of this cache
 server component (a cache server component can be a catalog and/or a container); it must be
 unique in your global cache system
 catalogServiceEndPoints: 'server1.mycompany.com:2800,server2.mycompany.com:2800'
 # Comma-separated list of
 hostnames and ports for the catalog servers to use, e.g. 'localhost:2800'
 catalogDomainName: 'WMB_MyCacheDomain' # Name of the shared global
 cache domain; this value will be shared by all catalog servers in the same domain
 catalogClusterEndPoints:
 'MyCatalogServer1:server1.mycompany.com:2803:2801,MyCatalogServer2:server2.mycompany.com:2803:2801'
 #
 Comma-separated list of catalog server connection details in the format
 'cacheServerName:catalogCacheServerHost:HAPort:clientPort'
 # If this is a catalog
 server, cacheServerName should match the value above, and if not, it will be the value used
 on the integration server hosting it
 # The list should be in the
 same order for all catalog and container servers which are interacting together in the same
 domain
```

```
 enableCatalogService: true # Set to true to launch a
 catalog service cache server component in this integration server
 enableContainerService: true # Set to true to launch a
 container service cache server component in this integration server
 enableJMX: true # Allow admin access to this
 container service via JMX 
 listenerHost: 'server1.mycompany.com' # Comma-separated list of
 hostnames for this cacheServer component, e.g. 'localhost,myserver.mycompany.com'
 listenerPort: 2800 # Port number this cache
 server listens on; it must be unique on this machine
 # Four consecutive ports
 are assigned, e.g. 2800 for catalogCacheServerListenerPort, 2801 for clientPort, 2802 for
 JMXServicePort, 2803 for HAPort
 #deploymentPolicyCustomFile: '' # Override the deployment
 policy file (default is <install directory>/server/cachesupport/config/deployment.xml)
 #objectGridCustomFile: '' # Override the ObjectGrid
 file (default is <install directory>/server/cachesupport/config/objectgrid_xio.xml)
 #overrideTraceSpec: '' # Set a trace level for the
 cache server components, e.g. ObjectGrid*=event=enabled
 #clientsDefaultToSSL: '' # Set to true to enable SSL
 for any client connections to the cache servers
 #sslAlias: '' # SSL Alias to use for the
 cache server components
 #sslProtocol: '' # SSL Protocol to use for SSL
 connections eg. default is "TLSv1.2"
```
#### **integrationServer2.server.conf.yaml:**

```
# Integration server configuration file for use as global cache container
# Provides an equivalent to the "Muti-Instance" Cache Policy XML configuration in previous
 versions of IBM Integration Bus and Websphere Message Broker
# Uses two integration servers (1 and 2) that are both a catalog server and a container
 server
# It also uses an integration server (3) which is a container server; this integration server
 must be part of a multi-instance integration node
# A multi-instance integration node cannot be used to host an integration server with a
 catalog server
#
# General notes :
# - Integration Server will load server.conf.yaml from directory set via --work-dir
# - To ensure valid YAML avoid any use of TAB characters
# - File paths may be taken as absolute, or relative to the integration server's work
 directory
#
 GlobalCache:
 cacheOn: true # Set to true to enable
 Global Cache functionality
 # When using Global Cache it
 is advisable to change your jvmMinHeapSize and jvmMaxHeapSize depending on 
 # the number of live objects
 in the heap, complexity of live objects in the heap and number of available cores.
 # see https://www.ibm.com/
support/knowledgecenter/SSTVLU_8.6.0/com.ibm.websphere.extremescale.doc/cxsjvmtune.html 
 cacheServerName: 'MyCatalogServer2' # The name of this cache
 server component (a cache server component can be a catalog and/or a container); it must be
 unique in your global cache system
 catalogServiceEndPoints: 'server1.mycompany.com:2800,server2.mycompany.com:2800'
 # Comma-separated list of
 hostnames and ports for the catalog servers to use, e.g. 'localhost:2800'
 catalogDomainName: 'WMB_MyCacheDomain' # Name of the shared global
 cache domain; this value will be shared by all catalog servers in the same domain
 catalogClusterEndPoints:
 'MyCatalogServer1:server1.mycompany.com:2803:2801,MyCatalogServer2:server2.mycompany.com:2803:2801'
 #
 Comma-separated list of catalog server connection details in the format
 'cacheServerName:catalogCacheServerHost:HAPort:clientPort'
 # If this is a catalog
 server, cacheServerName should match the value above, and if not, it will be the value used
 on the integration server hosting it
 # The list should be in the
 same order for all catalog and container servers which are interacting together in the same
 domain
 enableCatalogService: true # Set to true to launch a
 catalog service cache server component in this integration server
 enableContainerService: true # Set to true to launch a
 container service cache server component in this integration server
 enableJMX: true # Allow admin access to this
 container service via JMX
```

```
 listenerHost: 'server2.mycompany.com' # Comma-separated list of
 hostnames for this cacheServer component, e.g. 'localhost,myserver.mycompany.com'
 listenerPort: 2800 # Port number this cache
 server listens on; it must be unique on this machine
 # Four consecutive ports
 are assigned, e.g. 2800 for catalogCacheServerListenerPort, 2801 for clientPort, 2802 for
 JMXServicePort, 2803 for HAPort
 #deploymentPolicyCustomFile: '' # Override the deployment
 policy file (default is <install directory>/server/cachesupport/config/deployment.xml)
 #objectGridCustomFile: '' # Override the ObjectGrid
 file (default is <install directory>/server/cachesupport/config/objectgrid_xio.xml)
 #overrideTraceSpec: '' # Set a trace level for the
 cache server components, e.g. ObjectGrid*=event=enabled 
 #clientsDefaultToSSL: false # Set to true to enable SSL
 for any client connections to the cache servers
 #sslAlias: '' # SSL Alias to use for the
 cache server component 
 #sslProtocol: '' # SSL Protocol to use for SSL
 connections eg. default is "TLSv1.2"
```
- 4. Create a multi-instance integration node called MultiInstanceNode on two servers, as described in "Creating a [multi-instance](#page-133-0) integration node" on page 122.
- 5. Create an integration server called integrationServer3 under the multi-instance integration node.
- 6. Copy and paste the content of the **GlobalCache** section from the supplied integrationServer3.server.conf.yaml sample file in the samples\globalcache \multi\_instance folder, to replace the existing content of the **GlobalCache** section in the *SharedWorkPath*\components\INODE\servers\IntegrationServer3\server.conf.yaml file.

The **GlobalCache** section is a sub-section of the **ResourceManagers** section in the server.conf.yaml file.

#### **integrationServer3.server.conf.yaml:**

```
# Integration server configuration file for use as global cache container
# Provides an equivalent to the "Muti-Instance" Cache Policy XML configuration in previous
 versions of IBM Integration Bus and Websphere Message Broker
# Uses two integration servers (1 and 2) that are both a catalog server and a container
 server
# It also uses an integration server (3) which is a container server; this integration server
 must be part of a multi-instance integration node
# A multi-instance integration node cannot be used to host an integration server with a
 catalog server
#
# General notes :
# - Integration Server will load server.conf.yaml from directory set via --work-dir
# - To ensure valid YAML avoid any use of TAB characters
# - File paths may be taken as absolute, or relative to the integration server's work
 directory
#
 GlobalCache:
 cacheOn: true # Set to true to enable
 Global Cache functionality
 # When using Global Cache it
 is advisable to change your jvmMinHeapSize and jvmMaxHeapSize depending on 
 # the number of live objects
 in the heap, complexity of live objects in the heap and number of available cores.
 # see https://www.ibm.com/
support/knowledgecenter/SSTVLU_8.6.0/com.ibm.websphere.extremescale.doc/cxsjvmtune.html 
 cacheServerName: 'MyContainerServer3' # The name of this cache
 server component (a cache server component can be a catalog and/or a container); it must be
 unique in your global cache system
 catalogServiceEndPoints: 'server1.mycompany.com:2800,server2.mycompany.com:2800'
 # Comma-separated list of
 hostnames and ports for the catalog servers to use, e.g. 'localhost:2800'
 catalogDomainName: 'WMB_MyCacheDomain' # Name of the shared global
 cache domain; this value will be shared by all catalog servers in the same domain
 catalogClusterEndPoints:
 'MyCatalogServer1:server1.mycompany.com:2803:2801,MyCatalogServer2:server2.mycompany.com:2803:2801'
 #
 Comma-separated list of catalog server connection details in the format
 'cacheServerName:catalogCacheServerHost:HAPort:clientPort'
 # If this is a catalog
 server, cacheServerName should match the value above, and if not, it will be the value used
 on the integration server hosting it
```

```
 # The list should be in the
 same order for all catalog and container servers which are interacting together in the same
 domain
 enableCatalogService: false # Set to true to launch a
 catalog service cache server component in this integration server
 enableContainerService: true # Set to true to launch a
 container service cache server component in this integration server
 enableJMX: true # Allow admin access to this
 container service via JMX 
 listenerHost: 'server1.mycompany.com,server2.mycompany.com' # Comma-separated list of
 hostnames for this cacheServer component, e.g. 'localhost,myserver.mycompany.com'
 listenerPort: 2804 # Port number this cache
 server listens on; it must be unique on this machine
 # Four consecutive ports
 are assigned, e.g. 2804 for catalogCacheServerListenerPort, 2805 for clientPort, 2806 for
 JMXServicePort, 2807 for HAPort
 #deploymentPolicyCustomFile: '' # Override the deployment
 policy file (default is <install directory>/server/cachesupport/config/deployment.xml)
 #objectGridCustomFile: '' # Override the ObjectGrid
 file (default is <install directory>/server/cachesupport/config/objectgrid_xio.xml)
 #overrideTraceSpec: '' # Set a trace level for the
 cache server components, e.g. ObjectGrid*=event=enabled 
 #clientsDefaultToSSL: false # Set to true to enable SSL
 for any client connections to the cache servers
 #sslAlias: '' # SSL Alias to use for the
 cache server component
 #sslProtocol: '' # SSL Protocol to use for SSL
 connections eg. default is "TLSv1.2"
```
- 7. Change server1.mycompany.com and server2.mycompany.com in the files to match the host names of the servers hosting the integration nodes.
- 8. Restart the integration servers for the changes to take effect.

When they are restarted, IntegrationServer1 and IntegrationServer2 will be both catalog servers and container servers. IntegrationServer3 will be a container server.

# **What to do next**

If you have only one catalog server and you stop it, the cache becomes unavailable and your data is lost. However, if you have multiple catalog servers, one of them can be stopped and restarted without losing data; your data is lost only if all catalog servers are stopped.

# <span id="page-316-0"></span>*Optimizing the embedded global cache for use with different types of cache data*

You can configure your embedded global cache to use different locking strategies for different cache maps, and you can configure the use of replica shards of a cache map for read access.

# **Before you begin**

For more information about the default global cache topology, see "Data caching [overview"](#page-283-0) on page [272](#page-283-0).

# **About this task**

The embedded global cache in IBM App Connect Enterprise supports the configuration of the following properties:

• Locking strategies: Using the appropriate locking strategy can reduce the associated computational work and help improve achievable throughput. The following table details the strategies that are supported and the situations in which the strategies might be used:

| Locking<br>strategy      | Use case                                                                     |
|--------------------------|------------------------------------------------------------------------------|
| Pessimistic<br>(default) | Cache<br>data<br>is<br>updated<br>frequently<br>from<br>multiple<br>sources. |

| Locking<br>strategy | Use case                                                                                                                                                                                   |
|---------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Optimistic          | Cache<br>data<br>is<br>updated<br>from<br>multiple<br>sources<br>but<br>the<br>same<br>cache<br>record<br>is<br>unlikely<br>to<br>be<br>updated<br>by<br>two<br>sources<br>simultaneously. |
| None                | Cache<br>data<br>is<br>static<br>or<br>updated<br>infrequently<br>from<br>a<br>single<br>source.                                                                                           |

For more information about the locking strategies, see the WebSphere eXtreme Scale documentation, [http://www.ibm.com/support/knowledgecenter/SSTVLU\\_8.6.1/com.ibm.websphere.extremescale.doc/](http://www.ibm.com/support/knowledgecenter/SSTVLU_8.6.1/com.ibm.websphere.extremescale.doc/cxslockstrategy.html) [cxslockstrategy.html](http://www.ibm.com/support/knowledgecenter/SSTVLU_8.6.1/com.ibm.websphere.extremescale.doc/cxslockstrategy.html).

**Note:** The optimistic locking strategy that is used in IBM App Connect Enterprise uses the "Optimistic no versioning locking" configuration that is described in the WebSphere eXtreme Scale documentation.

• Read access to replica shards of a cache map. Reading from replica shards of a cache map can help to distribute workload amongst container servers. By default, data is read from only the primary shard of a cache map but you can configure the embedded global cache to support read access to replica shards. You might configure this property if your applications can tolerate the use of cache data that might be out-of-date. For more information about read access to replica shards of a cache map, see the WebSphere eXtreme Scale documentation, [http://www.ibm.com/support/knowledgecenter/](http://www.ibm.com/support/knowledgecenter/SSTVLU_8.6.1/com.ibm.websphere.extremescale.doc/cxsreadreplx.html) [SSTVLU\\_8.6.1/com.ibm.websphere.extremescale.doc/cxsreadreplx.html](http://www.ibm.com/support/knowledgecenter/SSTVLU_8.6.1/com.ibm.websphere.extremescale.doc/cxsreadreplx.html).

# **Procedure**

If you want to configure locking strategies or read access to replica shards of a cache map, you must complete the following steps:

- 1. Create a copy of the following files from the *InstallDir*\server\sample\globalcache directory where *InstallDir* is the IBM App Connect Enterprise installation directory:
	- objectgrid.xml
	- deployment.xml
- 2. Open the objectgrid.xml file and add or edit the backingMap name entries in the <objectGrid name="WMB"> section with patterns that match the names of your cache maps.
- 3. Open the deployment.xml file and add or edit the map ref entries in the <objectgridDeployment objectgridName="WMB"> section with patterns that match the names of your cache maps.

#### **Note:**

- You must not remove the entry that matches the default cache map for the IBM App Connect Enterprise embedded global cache (SYSTEM.BROKER.\*).
- The backingMap name entries in the objectgrid.xml file must be the same as the map ref entries in the deployment.xml file.
- 4. Optional: If you want to configure locking strategies for cache maps in the embedded global cache, see ["Configuring](#page-317-0) locking strategies for the embedded global cache" on page 306.
- 5. Optional: If you want to configure the embedded global cache to read data from a replica shard of a cache map, see ["Configuring](#page-319-0) the embedded global cache to read data from replica shards of a cache [map"](#page-319-0) on page 308.

#### <span id="page-317-0"></span>*Configuring locking strategies for the embedded global cache*

You can configure your embedded global cache to use locking strategies to suit the types of data that you store in your cache.

# **Before you begin**

Complete the following steps:

• Create the objectgrid.xml and deployment.xml files and configure the cache map names; for more information, see ["Optimizing](#page-316-0) the embedded global cache for use with different types of cache [data"](#page-316-0) on page 305.

# **About this task**

You define the locking strategy for each cache map in your embedded global cache by configuring the objectgrid.xml file. You then configure the embedded global cache by updating the server.conf.yaml configuration file for the integration server to point to the objectgrid.xml file. The embedded global cache can use only one objectgrid.xml file.

# **Procedure**

- 1. Open the objectgrid.xml file, and configure the locking strategy for each backingMap entry by completing one of the following steps:
	- To configure the pessimistic locking strategy for a cache map, set the **lockStrategy** parameter to PESSIMISTIC.

For example:

```
<backingMap name="USER.PESSIMISTIC.*" template="true" timeToLive="0"
 ttlEvictorType="LAST_UPDATE_TIME" lockStrategy="PESSIMISTIC" copyMode="COPY_TO_BYTES"/>
```
• To configure the optimistic locking strategy for a cache map, set the **lockStrategy** parameter to OPTIMISTIC\_NO\_VERSIONING. You can also set the **nearCacheInvalidationEnabled** parameter to true.

For example:

```
<backingMap name="USER.OPTIMISTIC.*" template="true" timeToLive="0"
 ttlEvictorType="LAST_UPDATE_TIME" lockStrategy="OPTIMISTIC_NO_VERSIONING"
 nearCacheInvalidationEnabled="true" copyMode="COPY_TO_BYTES"/>
```
• To configure no locking for a cache map, set the **lockStrategy** parameter to NONE. You can also set the **nearCacheInvalidationEnabled** parameter to true.

For example:

```
<backingMap name="USER.NONE.*" template="true" timeToLive="0"
 ttlEvictorType="LAST_UPDATE_TIME" lockStrategy="NONE" nearCacheInvalidationEnabled="true"
 copyMode="COPY_TO_BYTES"/>
```
**Note:** Enabling near-cache invalidation removes stale data from the cache as quickly as possible. For more information, see the WebSphere eXtreme Scale documentation, [https://www.ibm.com/support/](https://www.ibm.com/support/knowledgecenter/SSTVLU_8.6.1/com.ibm.websphere.extremescale.doc/txsnearcacheinv.html) [knowledgecenter/SSTVLU\\_8.6.1/com.ibm.websphere.extremescale.doc/txsnearcacheinv.html.](https://www.ibm.com/support/knowledgecenter/SSTVLU_8.6.1/com.ibm.websphere.extremescale.doc/txsnearcacheinv.html)

The following example file shows three entries, and includes an entry (SYSTEM.BROKER.\*) that matches the default cache map for the IBM App Connect Enterprise embedded global cache.

**Note:** You can modify the locking strategy for the SYSTEM.BROKER.\* entry but you must not remove the entry.

```
<?xml version="1.0" encoding="UTF-8"?>
<objectGridConfig xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
 xsi:schemaLocation="http://ibm.com/ws/objectgrid/config ../objectGrid.xsd" 
 xmlns="http://ibm.com/ws/objectgrid/config"> 
 <objectGrids>
 <objectGrid name="WMB">
 <backingMap name="USER.OPTIMISTIC.*" template="true" timeToLive="0"
 ttlEvictorType="LAST_UPDATE_TIME" lockStrategy="OPTIMISTIC_NO_VERSIONING"
 nearCacheInvalidationEnabled="true" copyMode="COPY_TO_BYTES"/>
 <backingMap name="USER.PESSIMISTIC.*" template="true" timeToLive="0"
 ttlEvictorType="LAST_UPDATE_TIME" lockStrategy="PESSIMISTIC" copyMode="COPY_TO_BYTES"/>
 <backingMap name="USER.NONE.*" template="true" timeToLive="0"
 ttlEvictorType="LAST_UPDATE_TIME" lockStrategy="NONE" nearCacheInvalidationEnabled="true"
 copyMode="COPY_TO_BYTES"/>
```

```
 <backingMap name="SYSTEM.BROKER.*" template="true" timeToLive="0"
 ttlEvictorType="LAST_UPDATE_TIME" lockStrategy="PESSIMISTIC" copyMode="COPY_TO_BYTES"/>
 </objectGrid>
 </objectGrids>
</objectGridConfig>
```
**Note:** If you add any additional backingMap entries, you must add the equivalent entries in the deployment.xml; see ["Optimizing](#page-316-0) the embedded global cache for use with different types of cache [data"](#page-316-0) on page 305. You cannot configure any other options in this file.

- 2. Save the objectgrid.xml file.
- 3. Configure the location of the objectgrid.xml file, by modifying the **objectGridCustomFile** property in the server.conf.yaml configuration file for the integration server.

If you made changes to the deployment.xml file to keep the file consistent with the objectgrid.xml, you must also complete this step for your copy of the deployment.xml file. For information about the equivalent commands, see ["Configuring](#page-319-0) the embedded global cache to read data from [replica](#page-319-0) shards of a cache map" on page 308.

4. Restart the integration server for the changes to take effect.

### **Results**

You have configured the IBM App Connect Enterprise embedded global cache to use one or more locking strategies.

<span id="page-319-0"></span>*Configuring the embedded global cache to read data from replica shards of a cache map* You can configure your embedded global cache to read data from replica shards of a cache map instead of the primary cache map.

# **Before you begin**

Complete the following steps:

- Read the information about reading data from replica shards and the applications for which it is appropriate, in ["Optimizing](#page-316-0) the embedded global cache for use with different types of cache data" on [page](#page-316-0) 305.
- Create the objectgrid.xml and deployment.xml files and configure the cache map names, as described in ["Optimizing](#page-316-0) the embedded global cache for use with different types of cache data" on page [305.](#page-316-0)

# **About this task**

If more than one container server exists, the default cache policy ensures that all data is replicated at least once, so that each container server can host primary and replica shards of the cache data. By default, data is read only from the primary shard but you can configure the embedded global cache to support read access to replica shards.

You define that your embedded global cache can read data from replica shards of a cache map by configuring the deployment.xml file. You then configure the embedded global cache by updating the server.conf.yaml configuration file for the integration server to point to the deployment.xml file. The embedded global cache can use only one deployment.xml file.

# **Procedure**

1. Open the deployment.xml file, and set the **replicaReadEnabled** parameter to true on the mapSet element.

For example:

```
<?xml version="1.0" encoding="UTF-8"?>
<deploymentPolicy xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xsi:schemaLocation="http://ibm.com/ws/objectgrid/deploymentPolicy ../
deploymentPolicy.xsd" 
 xmlns="http://ibm.com/ws/objectgrid/deploymentPolicy">
```

```
 <objectgridDeployment objectgridName="WMB">
 <mapSet name="mapSet" numberOfPartitions="13" minSyncReplicas="0" maxSyncReplicas="1"
 replicaReadEnabled="true">
 <map ref="USER.OPTIMISTIC.*"/> 
 <map ref="USER.PESSIMISTIC.*"/>
 <map ref="USER.NONE.*"/> 
 <map ref="SYSTEM.BROKER.*"/> 
 <zoneMetadata>
 <shardMapping shard="P" zoneRuleRef="wmbRule"/> 
 <shardMapping shard="S" zoneRuleRef="wmbRule"/>
 <zoneRule name="wmbRule" exclusivePlacement="false"> 
 <zone name="WMBZone"/> 
 </zoneRule>
 </zoneMetadata> 
 </mapSet>
 </objectgridDeployment>
</deploymentPolicy>
```
**Note:** If you add any additional map entries, you must add the equivalent entries in the objectgrid.xml; see ["Optimizing](#page-316-0) the embedded global cache for use with different types of cache [data"](#page-316-0) on page 305. You cannot configure any other options in this file.

- 2. Save the deployment.xml file.
- 3. Configure the location of the deployment.xml file in the integration server by modifying the **deploymentPolicyCustomFile** property in the server.conf.yaml configuration file.

If you made changes to the objectgrid.xml file to keep the file consistent with the deployment.xml, you must also complete this step for your copy of the objectgrid.xml file. For information about the equivalent commands, see ["Configuring](#page-317-0) locking strategies for the embedded global [cache"](#page-317-0) on page 306.

4. Restart the integration server for the changes to take effect.

# **Results**

You have configured read access to replica shards of one or more cache maps in the IBM App Connect Enterprise embedded global cache.

# **Connecting to external WebSphere eXtreme Scale grids**

### **About this task**

For information about WebSphere eXtreme Scale grids, see the concept topic ["WebSphere](#page-289-0) eXtreme Scale [grids"](#page-289-0) on page 278.

IBM App Connect Enterprise supports the IBM eXtremeIO (XIO) transport mechanism for communicating with WebSphere eXtreme Scale external grids. You do not need to specify this transport mechanism as part of the integration server configuration.

For detailed information about how to connect to an external WebSphere eXtreme Scale grid, and how to enable SSL on those connections, see the following topics:

- ["Connecting](#page-320-0) to a WebSphere eXtreme Scale grid" on page 309
- "Enabling SSL for external [WebSphere](#page-321-0) eXtreme Scale grids" on page 310

#### <span id="page-320-0"></span>*Connecting to a WebSphere eXtreme Scale grid*

You can store data in a WebSphere eXtreme Scale grid for use by other message flows.

# **Before you begin**

• Read the concept information about external grids in ["WebSphere](#page-289-0) eXtreme Scale grids" on page 278.

- Ask your WebSphere eXtreme Scale administrator for the following information about the external grid to which you are connecting:
	- The name of the grid
	- The host name and port of each catalog server for the grid
	- Optional: The object grid file that can be used to override WebSphere eXtreme Scale properties
- To enable SSL for connections to external WebSphere eXtreme Scale grids, follow the instructions in "Enabling SSL for external [WebSphere](#page-321-0) eXtreme Scale grids" on page 310.

To connect to a WebSphere eXtreme Scale grid by using a policy, complete the following steps.

1. Optional: If you are connecting to a secure grid, use the **mqsisetdbparms** command to create a security identity, as shown in the following example.

**mqsisetdbparms** INODE -n wxs::id1 -u userId -p password

- 2. Create a WXS Server policy by using the Policy editor in the IBM App Connect Enterprise Toolkit (see "Creating policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on page 327).
- 3. Use the values that are provided by your WebSphere eXtreme Scale administrator to configure the connection to the external grid.

When you specify the security identity, omit the prefix (wxs::) that you used when creating the security identity with the **mqsisetdbparms** command.

If the object grid file is on a shared drive on Windows, you must use the \\hostname\directory path syntax to the shared drive, instead of a mapped drive letter. The IBM App Connect Enterprise user ID that is used to access the \\hostname\directory path must have read access to the file system and must use the same password that is required to access the shared drive.

# **What to do next**

After you create the WXS Server policy, you can interact with the external grid by using a Mapping node or a JavaCompute node (see Accessing the global cache by using a Mapping node or ["Accessing](#page-1792-0) the global cache by using a [JavaCompute](#page-1792-0) node" on page 1781).

When you get a global map from an external grid, the getGlobalMap method makes a connection to the grid if one does not exist. To modify a flow that previously used the embedded cache to connect to an external grid instead, you must update your Mapping node or JavaCompute node by specifying the name of the map on the external grid and the name of the policy that is used to connect to the grid. You can work with multiple external grids, and the embedded grid, at the same time.

Statistics are recorded for the interactions between message flows and the external grid. The global cache activity log also provides a high-level overview of how IBM App Connect Enterprise interacts with the external grid. For more information, see ["Monitoring](#page-324-0) the global cache" on page 313.

# <span id="page-321-0"></span>*Enabling SSL for external WebSphere eXtreme Scale grids*

Enable SSL for an external WebSphere eXtreme Scale grid by setting up a public key infrastructure, then enabling SSL on the integration server.

# **Before you begin**

Read the concept information in ["WebSphere](#page-289-0) eXtreme Scale grids" on page 278 and ["Public](#page-2503-2) key [cryptography"](#page-2503-2) on page 2492.

# **About this task**

You can enable SSL for client connections to external WebSphere eXtreme Scale grids. You cannot enable SSL for servers in the embedded global cache.

To enable SSL communication, configure the keystore, truststore, passwords, and certificates. To enable server authentication, import the public certificate from the WebSphere eXtreme Scale server into the integration server truststore. If the server requires client authentication, you must also create a private key in the integration server keystore that the WebSphere eXtreme Scale server trusts.

You then modify the server.conf.yaml configuration file for the integration server and set properties to enable SSL and specify the required protocol. You can also nominate a particular key to use if you have more than one. SSL connections can be made only from integration servers that are not hosting catalog or container servers.

The following steps describe how to enable SSL for an external WebSphere eXtreme Scale grid.

# **Procedure**

1. Set up a public key infrastructure by following the instructions in ["Setting](#page-2646-1) up a public key [infrastructure"](#page-2646-1) on page 2635.

You can set up the public key infrastructure at integration node or integration server level.

Connections to external WebSphere eXtreme Scale grids cannot implicitly use public certificates that are located in the JVM cacerts file.

Modify the properties in the server.conf.yaml configuration file for the integration server:

2. Use a YAML editor to open the server.conf.yaml file.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor. However, you must ensure that you do not include any tab characters, which are not accepted in YAML and would cause your integration server configuration to fail. If you choose to use a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

For more information about working with YAML, see [http://www.yaml.org/start.html.](http://www.yaml.org/start.html)

- 3. Ensure that you are enabling SSL on an integration server that does not host a catalog or container server, by setting the **enableCatalogService** and **enableContainerService** properties in the server.conf.yaml configuration file to false.
- 4. To enable SSL, set the following properties in the server.conf.yaml file:
	- To enable SSL, set the **clientsDefaultToSSL** property true.
	- To specify an SSL protocol, set **sslProtocol** to a value that is recognized by the IBM JSSE2 security provider.
	- If the external grid requires client authentication and you have more than one trusted private key in the integration node keystore, set **sslAlias** to the appropriate key.
- 5. Restart the integration server for the changes to take effect.
- 6. Connect to the WebSphere eXtreme Scale grid by following the instructions in ["Connecting](#page-320-0) to a [WebSphere](#page-320-0) eXtreme Scale grid" on page 309.

# **Results**

Keystore, truststore, and protocol settings are verified the first time that a connection is made from the integration server (either to the embedded grid, or for the first remote connection). Errors in the configuration are reported as a warning, and SSL connections are then prohibited. For example, a warning is issued if a keystore file is not found, the file is corrupted, or the keystore password is incorrect.

If you enable SSL and try to connect from an integration server that hosts WebSphere eXtreme Scale server components, the connection fails with a detailed exception message, BIP7144, which explains why the connection failed. If an SSL handshake exception occurs, the message flow fails and the exception message BIP7147 is issued.

# <span id="page-323-0"></span>**Migrating global cache configuration settings**

You can migrate your global cache settings by completing some additional configuration as part of your migration from IBM Integration Bus V10 to IBM App Connect Enterprise V11.

When you migrate from IBM Integration Bus V10 to IBM App Connect Enterprise V11, you can migrate your global cache configuration settings by completing the following steps, in addition to those described in the Chapter 2, ["Migrating,"](#page-30-0) on page 19 section:

- "Migrating settings from your IBM [Integration](#page-323-1) Bus cache policy XML files" on page 312
- "Migrating settings from your IBM Integration Bus objectgrid.xml and [deployment.xml](#page-324-1) files" on page [313](#page-324-1)

# <span id="page-323-1"></span>*Migrating settings from your IBM Integration Bus cache policy XML files*

In IBM Integration Bus V10, cache policy XML files were used to configure the global cache. In IBM App Connect Enterprise, the properties that were set in those files are now set in the server.conf.yaml configuration files instead.

The following example shows a policy XML file that is similar to the sample policy\_two\_brokers\_ha.xml file that was provided with IBM Integration Bus Version 10:

```
<cachePolicy xmlns="http://www.ibm.com/xmlns/prod/websphere/messagebroker/globalcache/
policy-1.0">
    <broker name="integrationNode1" listenerHost="localhost">
        <catalogs>1</catalogs>  
        <portRange>
            <startPort>2800</startPort>
            <endPort>2803</endPort>
        </portRange>
    </broker>
    <broker name="integrationNode2" listenerHost="localhost">
        <catalogs>1</catalogs>
        <portRange>
            <startPort>2804</startPort>
            <endPort>2815</endPort>
        </portRange>
    </broker>
</cachePolicy>
```
In IBM Integration Bus Version 10, if you applied the example cache policy XML file to two integration nodes called integrationNode1 and integrationNode2, which were running on the same host (in this example, localhost) with several integration servers, your integration nodes would have the following configuration as a result:

- Integration Node 1:
	- Integration Server 1: one catalog server and one container server (taking ports 2800-2803)
	- Further integration servers would have no catalog servers or container servers
- Integration Node 2:
	- Integration Server 2: one catalog server and one container server (taking ports 2804 2807)
	- Integration Server 3: container server (taking ports 2808 2811)
	- Integration Server 4: container server (taking ports 2812 2815)
	- Further integration servers would have no catalog or container servers

In IBM App Connect Enterprise, equivalent sample server.conf.yaml configuration files are provided under the sample directory basic\_2\_catalogs\_4\_containers, in which IntegrationServer1 would be under IntegrationNode1, and IntegrationServer2, IntegrationServer3, and IntegrationServer4 would be under IntegrationNode2.

This configuration is static and persists across integration server restarts, which means that an integration server that is configured as a catalog server will always be a catalog server, and you can tune your integration servers accordingly. For example, this might include giving container servers a larger JVM heap size, because this is where your cache is stored.

# <span id="page-324-1"></span>*Migrating settings from your IBM Integration Bus objectgrid.xml and deployment.xml files*

In IBM Integration Bus V10, the objectgrid.xml and deployment.xml files had to be copied into set locations beneath your integration node and integration server workpaths, before they would take effect. In IBM App Connect Enterprise, you set the **objectGridCustomFile** and **deploymentPolicyCustomFile** properties in the server.conf.yaml configuration file to point to these files. You can choose to put the files in the same workpath locations as in IBM Integration Bus V10, but, if you do so, you must specify the custom file properties in the server.conf.yaml file to point to this location.

# <span id="page-324-0"></span>**Monitoring the global cache**

You can use the **mqsicacheadmin** command, resource statistics, and the activity log to monitor the global cache. You can use resource statistics and the activity log to monitor external grids.

# **About this task**

The following tools provide information about the global cache and how it is performing.

#### **mqsicacheadmin command**

The **mqsicacheadmin** command provides information about the global cache that is embedded in an integration server. For example, you can find out the size of a map and list the hosts that are participating in the cache. You can also use this command to clear data from a map. See ["Running the](#page-324-2) [mqsicacheadmin](#page-324-2) command" on page 313.

#### **Activity log**

Activity logs provide a high-level overview of how IBM App Connect Enterprise interacts with external resources, therefore helping you to understand what your message flows are doing. See ["Viewing](#page-2867-0) Activity Logs for message flows in the web user [interface"](#page-2867-0) on page 2856.

#### **Resource statistics**

Resource statistics are collected by an integration server to record performance and operating details of the resources that it uses. See "Managing resource statistics [collection"](#page-2752-0) on page 2741.

# <span id="page-324-2"></span>*Running the mqsicacheadmin command*

# **Procedure**

To use the command to find information about the global cache that is embedded in an integration server, complete the following steps.

1. Before you run the **mqsicacheadmin** command, ensure that the integration server is running and that the global cache is available.

The cache is disabled by default. To use the cache, set the properties in the Global Cache section of the server.conf.yaml configuration file for the integration server. For more information, see ["Configuring](#page-296-0) the embedded global cache" on page 285.

2. Run the **mqsicacheadmin** command, specifying the appropriate parameters, as described in command. Use the **-c** parameter to run a WebSphere eXtreme Scale command.

For example, to list all container servers and their shards in the embedded cache, run the WebSphere eXtreme Scale command, **showPlacement**:

**mqsicacheadmin** myIntegrationNode -c showPlacement

To clear all data from the map called *myMap* in the integration node *myIntegrationNode*, run the following command:

**mqsicacheadmin** myIntegrationNode -c clearGrid -m myMap

The data is cleared immediately; you do not need to restart the integration node for this action to take effect.

You do not have to specify an integration node name with this command. For example, use the **-cep** parameter to connect to a catalog server and show the routing table for each WebSphere eXtreme Scale shard:

**mqsicacheadmin** -cep server.company.com:2800 -c routetable

The **-cep** parameter specifies the catalog service endpoints, and you can use this parameter to specify a comma-separated list of catalog servers; the first valid server to be contacted will be used.

3. Examine the output and usage information that is returned by the command.

# <span id="page-325-0"></span>**Listing database connections**

IBM App Connect Enterprise does not provide an interface that you can use to list the connections that it has to a database. You must use the facilities of the database suppliers to list connections.

For further information about how to list database connections, refer to the documentation that is provided by your database vendor.

# <span id="page-325-1"></span>**Quiescing a database**

The integration node and database exhibit specific behaviors when you quiesce the database.

If you access databases from one or more message flows, your database administrator might occasionally want to issue the quiesce instruction on a database. This action is a function of the database, not of the integration node.

The following three assumptions are made for the database that you are quiescing:

- The database can be quiesced (not all databases support this function).
- New connections to the database are blocked by the database when it is quiescing.
- Message flows that access the database eventually become idle.

The following list shows the behavior that is expected while a database is quiescing:

- Run the command that quiesces the database. When this command starts, the connections that are in use remain in use, but no new connections to the database are allowed.
- Messages that are being processed by message flows, which use existing connections to the database, continue to use their connections until the connections become idle. Therefore if messages continue to be received by the message flow, it might be a long time before the quiesce occurs. To ensure that messages are no longer processed, stop the message flow. Stopping the message flow stops messages being processed, and releases the database connections that the flow was using. This action ensures that the database connections that the flow holds become idle.
- Database connections for the message flow become idle. This situation causes the integration node to release the connections to the databases that the message flow is using. When all connections to the

database from the integration node, and from any other applications that are using the database, are released, the database can complete its quiesce function.

For more information, see "Database [connections"](#page-1142-1) on page 1131.

# <span id="page-326-0"></span>**Using a JDBC connection pool to manage database resources used by an integration server**

Use integration node JDBC provider resources to configure the use of thread pools independently of message flow and input node thread pools.

# **About this task**

IBM App Connect Enterprise manages JDBC connections in the following ways:

- Non-pooled connections:
	- IBM App Connect Enterprise creates a JDBC connection on demand for each message flow instance that requires one.
	- Each JDBC connection is associated with the message flow instance for which it was created. This association is maintained until the connection is closed.
	- Each JDBC connection that is idle for 60 seconds is closed, and is no longer associated with a message flow instance.
	- After a JDBC connection that was associated with a message flow instance is closed, if the same message flow instance requires a JDBC connection, IBM App Connect Enterprise creates a new JDBC connection on demand.
- Pooled connections:
	- When a message flow instance requires a JDBC connection, IBM App Connect Enterprise assigns an unused connection from the pool.
	- If all pooled JDBC connections are being used, and the maximum pool size has not been reached, IBM App Connect Enterprise creates a new pooled JDBC connection. The maximum pool size is specified in the Maximum size of connection pool property of the JDBC Providers policy (JDBCProviders).
	- Each pooled JDBC connection remains associated with a message flow instance only for the processing of one input message.
	- When a message flow instance completes the processing of an input message, the association with a JDBC connection is removed, and the JDBC connection is returned to the pool.
	- Each pooled JDBC connection that is idle for 15 minutes is closed, and is removed from the pool.
	- Pooled JDBC connections are not applicable to the DatabaseRetrieve and DatabaseRoute nodes.

Using a JDBC connection pool enables you to scale database access independently of the number of message flow threads.

The purpose of the JDBC connection pooling function in IBM App Connect Enterprise is to:

- Minimize the time and resource needed to create new connections, by making pooled connections available for reuse by other message flow threads when transactions complete.
- Enable greater control over the number of concurrent database connections that can be in use at any time for a specific JDBC data source.

Although these aims overlap with those of J2EE Java connection pooling, the priority is not to maximize the performance of individual JDBC calls to the database. In this respect, non-pooled JDBC connections might be more efficient in some scenarios.

You can create a JDBC connection pool by setting the Maximum size of connection pool property of the JDBC Providers policy to a non-zero integer value. This property acts at the integration server level to specify the maximum number of JDBC connection threads that can be used. A value of zero defaults to the standard WebSphere Message Broker Version 8.0 behavior, where one JDBC connection is created for each message flow thread.

All message flows within an integration server that use the same JDBC Providers policy also share a connection pool. You can monitor the behavior of a JDBC connection pool by using integration node resource statistics

The Maximum size of connection pool property is applicable to JDBC connections obtained using the getJDBCType4Connection() API of the JavaCompute node, and to database operations in graphical data maps that are called by the Mapping node.

**Note:** The Maximum size of connection pool property does not apply to the JDBC connections used by the DatabaseRetrieve or DatabaseRoute nodes.

# <span id="page-327-0"></span>**Managing deployed resources**

You can manage the resources that you have deployed to integration servers by using commands, the IBM App Connect Enterprise Toolkit, or the web user interface. You can also use the IBM Integration API or commands to complete some of these actions.

# **About this task**

- "Setting the start mode of message flows and [applications](#page-327-1) at run time" on page 316
- "Starting or stopping deployed [resources"](#page-328-0) on page 317
- "Viewing version [information](#page-330-0) and custom keyword values in your deployed solutions" on page 319
- "Deleting deployed [resources"](#page-330-1) on page 319
- ["Managing](#page-334-0) a deployed REST API" on page 323

# <span id="page-327-1"></span>**Setting the start mode of message flows and applications at run time**

You can configure the run state of applications, integration services, and message flows when you deploy or when you restart an integration server.

# **Before you begin**

This topic assumes that a BAR file has been created and contains an application, integration service or message flow. For more information, see the following topics:

- ["Creating](#page-2480-0) a BAR file" on page 2469
- "Adding [resources](#page-2481-0) to a BAR file" on page 2470

# **About this task**

You can set the default behavior of message flows and applications when you deploy or restart an integration server. For example, you might have a message flow that creates resources that are required by other message flows. Therefore, you might want to start one message flow before all others when the flows are deployed, or when the integration server or containing application is started. You can set one message flow to start automatically, then set other message flows to require a manual restart.

You can configure the run state by using the startMode property on the **mqsiapplybaroverride** command. Use the **mqsireadbar** command to view the current values of properties in the BAR file. You can set the startMode property to one of the following values:

#### **Maintained**

This value is the default, and indicates that the flow or application is started when deployment is complete, and remains running until a stop command is issued. After a stop command has been issued, the flow or application remains stopped until a start command is issued. The state of the flow or application remains unchanged after redeployment, or after the integration server or containing

application has been restarted. When an application holds one or more flows, the state of the flows within the application is preserved if the application is stopped and then started again.

#### **Manual**

This value indicates that the flow or application must always be started manually after deployment. or after the integration server or containing application has been restarted. The flow or application is in stopped state after deployment or redeployment, and after the integration server or containing application is restarted, even if the flow or application was running before the deployment or restart.

#### **Automatic**

This value indicates that the flow or application is always started automatically after deployment, redeployment, or after the integration server or containing application is restarted.

You can set this property for message flows and applications. The state of an application overrides the state of any message flows that it contains. For example, if an application is stopped, no flows in that application can run, even if they have been set to start automatically.

To find out how to use the **mqsiapplybaroverride** command to set the startMode property, see command.

### **What to do next**

Deploy the BAR file by following the instructions in ["Deploying](#page-2491-0) integration solutions to a production [environment"](#page-2491-0) on page 2480.

# <span id="page-328-0"></span>**Starting or stopping deployed resources**

Use the IBM App Connect Enterprise Toolkit or the web user interface to start or stop applications, integration services, and message flows. Use the **mqsistart** or **mqsistop** commands to start or stop applications, libraries or message flows.

# **About this task**

You cannot start or stop libraries or subflows. If a message flow includes a subflow that is defined in a .subflow file, you can start your message flow only if the subflow is deployed to the same integration server.

If you stop the integration server in which an application, integration service, or message flow is running then, by default, the mode of the resource (started or stopped) is retained. However, you can configure the resources so that, when you deploy or restart an integration server, the resources start in a specific mode; see "Setting the start mode of message flows and [applications](#page-327-1) at run time" on page 316.

You can use the following methods to stop and start applications, libraries, integration services, and message flows:

- "Starting and stopping an [application,](#page-328-1) integration service, or message flow by using the IBM App Connect [Enterprise](#page-328-1) Toolkit" on page 317
- "Starting and stopping an [application,](#page-329-0) integration service, or message flow by using the web user [interface"](#page-329-0) on page 318
- "Starting and stopping an application or a message flow by using the mqsistart or mqsistop [commands"](#page-329-1) on [page](#page-329-1) 318
- "Starting and stopping an application or a message flow by using the [mqsistartmsgflow](#page-329-2) or [mqsistopmsgflow](#page-329-2) commands" on page 318

# <span id="page-328-1"></span>**Starting and stopping an application, integration service, or message flow by using the IBM App Connect Enterprise Toolkit**

### **Procedure**

1. In the Integration Explorer view, expand the integration server.

- 2. Right-click the application, integration service, or message flow:
	- To start the resource, click **Start**.
	- To stop the resource, click **Stop**.

# **Results**

A message is sent to the integration server to start or stop the resource.

# <span id="page-329-0"></span>**Starting and stopping an application, integration service, or message flow by using the web user interface**

# **Procedure**

1. Start the IBM App Connect Enterprise web user interface, as described in ["Accessing](#page-100-0) the web user [interface"](#page-100-0) on page 89.

Your integration servers, message flows, and other resources are displayed.

2. Navigate to the resource that you want to work with, select it, and then click **Start** or **Stop**.

# **Results**

A message is sent to start or stop the applications, integration services, and message flows that you specified.

# <span id="page-329-1"></span>**Starting and stopping an application or a message flow by using the mqsistart or mqsistop commands**

# **Procedure**

In the Command Console, run the **mqsistart** or **mqsistop** commands with the appropriate parameters for the deployed resource you want to start or stop. For more information, see command and command.

# **Results**

A message is sent to the integration server to start or stop the resource.

# <span id="page-329-2"></span>**Starting and stopping an application or a message flow by using the mqsistartmsgflow or mqsistopmsgflow commands**

# **Procedure**

In the Command Console, run the **mqsistartmsgflow** or **mqsistopmsgflow** commands with the appropriate parameters for the deployed resource you want to start or stop. For more information, see command and command.

# **Results**

A message is sent to the integration server to start or stop the resource.

# <span id="page-330-0"></span>**Viewing version information and custom keyword values in your deployed solutions**

You can view version and custom keyword information in your deployed resources.

# **About this task**

If version or custom keyword information was added to your resources during development, you can view the values in resources that are deployed to an integration server by using the following methods:

• "Viewing version and custom keyword [information](#page-330-2) by using the IBM App Connect Enterprise Toolkit" on [page](#page-330-2) 319

# <span id="page-330-2"></span>**Viewing version and custom keyword information by using the IBM App Connect Enterprise Toolkit**

# **Procedure**

To view the version and custom keyword information that is associated with the resources that are deployed to an integration server by using the IBM App Connect Enterprise Toolkit, complete the following steps:

- 1. In the **Integration servers** pane of the IBM App Connect Enterprise Toolkit, locate the integration server where your resources are deployed.
- 2. Click a deployed resource to see the properties that are associated with the resource.

### **Results**

If the resource has a version or custom keyword value, the values are displayed in the **Keywords** section of the **Properties** tab.

# **What to do next**

For information about adding version or custom keyword information to your development resources, or viewing version or custom keyword information in your packaged resources, see the following topics:

- "Adding version information and custom keyword values to your [development](#page-2477-1) resources" on page 2466
- "Viewing version [information](#page-2479-0) and custom keyword values in your packaged solutions" on page 2468

# <span id="page-330-1"></span>**Deleting deployed resources**

Use the IBM App Connect Enterprise Toolkit or the web user interface to remove deployed integration solution resources such as applications and libraries from an integration server.

# **About this task**

You can delete applications, libraries, integration services, and message flows from an integration server by using any of the following methods:

- "Deleting a deployed resource by using the web user [interface"](#page-331-0) on page 320
- ["Removing](#page-331-1) a deployed object by using the IBM App Connect Enterprise Toolkit" on page 320
- "Removing a deployed object by using the [mqsideploy](#page-331-2) command" on page 320
- "Removing a deployed object by using the IBM [Integration](#page-332-0) API" on page 321

**Note:** You cannot delete message flows or other resources that are contained in an integration service, application, or library.

You cannot delete shared libraries if they are being referenced by any of the other resources that are deployed on the integration server.

You cannot delete policy projects that contain non-dynamic policies. The changing or deletion of policies within a policy project is only supported for certain types of policy. To delete a policy project, which contains non-dynamic policies, it is necessary to delete all deployed resources from the integration server and then redeploy all resources.

For more information about policy properties, see Policy properties.

# <span id="page-331-0"></span>**Deleting a deployed resource by using the web user interface**

# **Procedure**

1. Start the IBM App Connect Enterprise web user interface, as described in ["Accessing](#page-100-0) the web user [interface"](#page-100-0) on page 89.

Your servers (integration servers), message flows, and other resources are displayed.

2. Select the resource that you want to delete and click **Delete**.

# **Results**

A message is sent to the integration server to delete the selected resource.

# <span id="page-331-1"></span>**Removing a deployed object by using the IBM App Connect Enterprise Toolkit**

# **About this task**

To remove an object from an integration server by using the IBM App Connect Enterprise Toolkit, complete the following steps.

# **Procedure**

- 1. In the Integration Explorer view, right-click the object that you want to remove.
- 2. Click **Delete**, then **OK** to confirm.

### **Results**

The request is sent to the integration server, and a synchronous response is sent back.

# <span id="page-331-2"></span>**Removing a deployed object by using the mqsideploy command**

# **About this task**

To remove an object from an integration server by using the **mqsideploy** command, complete the following steps.

# **Procedure**

- 1. Open a command window that is configured for your environment.
- 2. Enter the appropriate command for your operating system and configuration, by using the following examples as a guide.

```
mqsideploy -i ipAddress -p port -e integrationServerName
-d file1.cmf:file2.bar:file3.dictionary:file4.xml
```

```
mqsideploy --admin-host ipAddress --admin-port port -e integrationServerName
-d file1.cmf:file2.bar:file3.dictionary:file4.xml
```
The **-i** (IP address) and **-p** (port) parameters represent the connection details for an independent integration server or an integration node. If you want to run this command against an integration

node on the same computer, you can specify the integration node name instead, as in the following example:

```
mqsideploy integrationNodeName -e integrationServerName
-d file1.cmf:file2.bar:file3.dictionary:file4.xml
```
If you have a .broker file that contains the connection details for an independent integration server or integration node, you can specify this file by using the **-n** parameter, as in the following example:

**mqsideploy -n** *integrationNodeFileName* **-e** *integrationServerName* -d file1.cmf:file2.bar:file3.dictionary:file4.xml

where *integrationNodeFileName* is the path and file name of the .broker file.

The **-d** parameter is a colon-separated list of files that you want to remove from the named integration server. When you run the command, the deployed objects (file1.cmf, file2.bar, file3.dictionary, file4.xml) are removed from the specified integration server.

Optionally, specify the **-m** parameter to remove all currently deployed message flows and message sets from the integration server as part of the deployment. If you do not set **-m**, the contents of the BAR file are deployed in addition to what is already deployed to the integration server. Any deployed objects with the same name as an item inside the BAR file are replaced by the version inside the BAR file. When you remove a message flow or message set, the **-m** parameter is ignored.

For more information about alternative long names for parameters, and for more information about the command, see command.

# **Results**

The command reports when responses are received from the integration node. If the command completes successfully, a zero return code (0) is displayed.

# <span id="page-332-0"></span>**Removing a deployed object by using the IBM Integration API**

# **About this task**

To remove deployed objects from an integration server, get a handle to the relevant ExecutionGroupProxy object, then run the deleteDeployedObjectsByName method. Use the following code as an example.

```
import com.ibm.broker.config.proxy.*;
public class DeleteDeployedObjects {
 public static void main(String[] args) {
 BrokerConnectionParameters bcp =
 new IntegrationNodeConnectionParameters
 ("localhost", 4414);
 try {
 BrokerProxy b =
 BrokerProxy.getInstance(bcp);
 ExecutionGroupProxy e =
 b.getExecutionGroupByName("default");
 e.deleteDeployedObjectsByName(
 new String[] { "file1.msgflow",
 "file2.msgflow",
 "file3.xsd",
 "file4.msgflow" }, 0);
 }
 catch (ConfigManagerProxyException e) {
 e.printStackTrace();
 }
 }
}
```
# **What to do next**

If you remove one or more message flows, you can now remove the resource files that are associated with those message flows; for example, JAR files.

# <span id="page-333-0"></span>**Deleting deployed policies**

You can delete only policy projects that contain dynamic policies. To delete a policy project that contains non-dynamic policies, you must delete all deployed resources from the integration server.

You can delete the following types of policy after they are deployed. When you redeploy the policy project, all message flows that are using the policy are stopped and restarted:

- ActivityLog
- Aggregation
- CDServer
- CICSConnection
- Collector
- CORBA
- EmailServer
- FtpServer
- IMSConnect
- JDEdwardsConnection
- Kafka
- MQEndpoint
- MQTTPublish
- MQTTSubscribe
- ODMServer
- PeopleSoftConnection
- Resequence
- SAPConnection
- SecurityProfiles
- SiebelConnection
- SMTP
- TCPIP Client policy (TCPIPClient)
- TCPIP Server policy (TCPIPServer)
- Timer
- UserDefined
- WorkloadManagement

To delete the following policies after they are deployed, you must delete all deployed resources from the integration server:

- DotNet Application Domain policy (DotNetAppDomain)
- Java Class Loader policy (JavaClassLoader)
- JDBC Providers policy (JDBCProviders)
- JMS Providers policy (JMSProviders)
- Monitoring profiles
- WXSServer policy

For more information about policy properties, see Policy properties.

# <span id="page-334-0"></span>**Managing a deployed REST API**

After you deploy a REST API, you can manage it from the command line or the web user interface.

# **Before you begin**

You must create a REST API in the IBM App Connect Enterprise Toolkit, see ["Creating](#page-2030-1) a REST API" on page [2019](#page-2030-1) and ["Packaging](#page-2056-0) and deploying a REST API" on page 2045.

You can view the REST API after it is deployed by using the web user interface, see web user interface.

# **About this task**

After you deploy the REST API, you can manage it from the command line or the web user interface. When you are using the command line to manage a deployed REST API and the command you are using requires the name of an application, you must specify the name of the REST API. For example:

mqsilist integrationNodeName -e integrationServerName -k restApiName -d2

You can view the REST API after it is deployed by using the web user interface, see web user interface.

# **Procedure**

To view information about the deployed REST API in the web user interface, complete the following steps:

- 1. Open the web user interface in a web browser. Locate the deployed REST API in the navigator.
- The REST API is listed under the integration server, in the REST APIs category.
- 2. Expand the navigation of the deployed REST API.
- The currently deployed message flow, subflows, and any other deployed resources are displayed.
- 3. Click the drop-down arrow for the deployed REST API.

A list of actions that you can perform on a deployed REST API displayed. Depending on your access rights, you can start, stop, or delete the REST API, or start or stop statistics for the REST API.

4. Click the deployed REST API.

The **Overview** tab for the deployed REST API is displayed.

In the **Quick View** section of the **Overview** tab, the base URL for REST API invocations is displayed. The REST API base URL value contains the scheme (http:// or https://), hostname, port number, and base path of the REST API that is running. By using an HTTP client, you can use this URL, along with other details of the operation that is being called, to call an operation in the deployed REST API.

In the **Quick View** section of the **Overview** tab, the URL for the REST API definitions is displayed. You can use the REST API definitions URL to access the Swagger document or the OpenAPI 3.0 document for the deployed REST API. You can use this URL with Swagger tools, such as Swagger UI or Swagger Codegen or OpenAPI 3.0 tools. The Swagger document or OpenAPI 3.0 document available at this URL is automatically updated to contain the correct scheme (http:// or https://), hostname , port number, and base path of the REST API that is running. Therefore, you can use the Swagger document or OpenAPI 3.0 document without modification.

5. Click the **API** tab.

The details of resources and operations within the deployed REST API are displayed. Operations are displayed with their HTTP method, name, description, and information about whether that operation is implemented as a subflow.

6. Click an operation.

The parameters for that operation are displayed, along with their name, type, description, and whether a parameter is required.

# **Results**

The information about a deployed REST API is displayed.

# <span id="page-335-0"></span>**Overriding properties at run time with policies**

Use policies to control the behavior of message flows, and the nodes in message flows, at run time.

### **Before you begin**

For more information about policies, read "Policies [overview"](#page-335-1) on page 324.

# **About this task**

By taking advantage of policies, you can define a common approach to controlling particular node properties, such as connection credentials, and certain aspects of message flow behavior, including flow rate. You can create and update policies at any time in the solution lifecycle.

# **Procedure**

1. Create a policy by using the Policy editor and, if appropriate, attach it to a message flow node (see "Creating policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on page 327).

Policies are XML files; therefore, you can create a policy by using an XML editor if you do not want to use the Toolkit. Policy documents are defined by an XML Schema Definition (Policy.xsd), which is found in the default installation directory. For example, on Windows, you can find the policy definition file at C:\Program Files\IBM\ACE\version\common\schemas\Policy.

2. Deploy the policy in a policy project.

You can either deploy the policy project in an independent BAR file or in the same BAR file as the associated message flow (see "Adding [resources](#page-2481-0) to a BAR file" on page 2470).

Deployed policies are shown in the run sub-directory of the integration server work directory, within a sub-directory with the name of the policy project. You can see the properties of deployed policies in the Integration Explorer of the IBM App Connect Enterprise Toolkit or on the Policies tab of the web user interface (see ["Accessing](#page-100-0) the web user interface" on page 89). You can also see which properties are being used by the deployed flow at run time by using the REST API or web user interface.

3. Optional: You can override a deployed policy by putting an updated policy project in the overrides sub-directory of the integration server work directory (see ["Overriding](#page-339-0) deployed policies at run time with the overrides [directory"](#page-339-0) on page 328).

# <span id="page-335-1"></span>**Policies overview**

Policies can control particular node properties, such as connection credentials, and certain aspects of message flow behavior, including flow rate. Policies provide a shared and managed definition that you can reuse.

Policies contain defined operational properties, and enable the following user capabilities:

- Developers can use policies to control runtime behavior and reuse configuration information in multiple places, therefore eliminating duplication of effort. Where policies are used to override message flow properties at run time, information like connection details can be updated without having to update message flows.
- Administrators can use policies to define key configuration data for each environment and to override properties that were specified by message flow developers. This ability is useful if connection details are different for different environments (such as development, test, and production systems.) Administrators can also update policies with sensitive data that might not be available to developers.
- Operators can use policies to monitor and modify configuration data dynamically.

You can attach a policy to one or more entities that you want to control, such as message flows, message flow nodes, or integration servers. For example, if you add an AggregateControl node to your flow, the

Aggregate name property on the message flow node can be used to associate fan-in and fan-out flows. Alternatively, it can specify the name of an Aggregation policy. If you specify just the name of the policy in the Aggregate name property, the policy is retrieved from the default policy project. Alternatively, you can specify a policy in a different policy project by using the following format in the message flow node property:

{*PolicyProjectName*}:*PolicyName*

If the named policy cannot be found, the message flow cannot be started.

You can also reference a policy from a JavaCompute node by using the name of the policy in the Java code; for example,

MbPolicy myUserPolicy = getPolicy("UserDefined", "{MyPolicyProject}:MyUserPolicy");

Policies are XML documents, which are defined by an XML Schema Definition (Policy.xsd) that is found in the default installation directory. For example, on Windows, you can find the policy definition file at C: \Program Files\IBM\ACE\*version*\common\schemas\Policy.

# **Configurable services**

Policies replace configurable services in App Connect Enterprise. You can migrate your existing configurable services to policies by using the **mqsiextractcomponents** command (see command).

The **mqsicreateconfigurableservice** command is deprecated in App Connect Enterprise, and no longer creates configurable services. However, if you use the **mqsicreateconfigurableservice** command in your IBM Integration Bus scripts, this command creates equivalent policies (where supported) in App Connect Enterprise (see command (deprecated)).

Policies that are created by the **mqsicreateconfigurableservice** command are created in the default policy project (DefaultPolicies) and are associated with an integration node. These policies are inherited by all integration servers on that integration node. You can override a policy that is inherited by an integration server from the integration node by deploying an updated version of the policy to that integration server. Alternatively, you can put an updated policy in the overrides subdirectory of the integration server work directory (see "Order of [precedence](#page-337-0) for overrides" on page 326).

# **Policy projects**

When you run the **mqsicreateworkdir** command, a configuration file called server.conf.yaml is created, which contains default settings for your integration server. This configuration file defines a default policy project, which is used to store unqualified policies. When you create a policy in the IBM App Connect Enterprise Toolkit, you must create it in a policy project. When you reference a policy from a message flow or message flow node, use the policy name if the policy is in the default policy project. If the policy is in a different policy project, prefix the name of the policy with the name of the policy project, with the format {*policyProject*}:*PolicyName*. You can use policy projects to organize your resources, and you can add as many policies to a policy project as you want. For example, your policy project might organize policies in the following ways:

- Your policy project might contain all policies for a particular integration server.
- The project might contain all policies of a particular type (for example, all JDBC Providers policies) for an integration server.
- It might contain all policies for a specific application.

For more information about creating policies, see "Creating policies with the IBM App Connect [Enterprise](#page-338-0) [Toolkit"](#page-338-0) on page 327.

# **Default policy project and policies**

A default policy project called DefaultPolicies is defined in the server.conf.yaml file for the integration server. Policies that are created by the **mqsicreateconfigurableservice** command are created in this default policy project. You can also specify certain default policies to control resources on an integration server by setting them in the server.conf.yaml file for that integration server (see "Configuring an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172). For example, the following excerpt from the server.conf.yaml file shows that you can specify a default Monitoring Profile policy to configure monitoring for message flows. For more information, see ["Monitoring](#page-2786-0) profiles" on page [2775.](#page-2786-0)

```
Defaults:
 #defaultApplication: '' # Name a default application under which independent
 resources will be placed
 #policyProject: 'DefaultPolicies' # Name of the Policy project that will be used for
 unqualified Policy references. Default is 'DefaultPolicies'
 Policies:
 # Set default policy names, optionally qualified with a policy project as {policy
 project}:name
 #monitoringProfile: '' # Default Monitoring profile
```
After you create the policy, set the name of the policy in the server.conf.yaml file. If the default policy is in the default policy project, you do not need to specify the name of the policy project. If the default policy is in a non-default policy project, qualify the name of the policy with the name of the policy project ({*policyProject*}:*PolicyName*).

# **Policy deployment**

You deploy policies in policy projects in an independent BAR file, or in a BAR file with the associated message flow. As an administrator, you can also override deployed policies by using the overrides subdirectory of the integration server. For more information, see ["Overriding](#page-339-0) deployed policies at run time with the overrides [directory"](#page-339-0) on page 328. If a policy name is set specifically on a message flow or message flow node, you must deploy the policy before the message flow can be started. If a policy is not specified explicitly on a message flow or message flow node, you must deploy the policy before or with the message flow.

You can change and redeploy policies after they are deployed, by redeploying the policy project. When you redeploy a dynamic policy, all message flows that are using it are stopped and restarted. For nondynamic policies, which cannot be deployed while applications and message flows are using them, you must restart all applications as part of the deploy operation by specifying the **--restart-allapplications** parameter on the **mqsideploy** or **ibmint deploy** command. For more information about the types of policy that can be redeployed, see Policy properties.

Deployed policies are shown in the run subdirectory of the integration server work directory, within a subdirectory that has the name of the policy project. You can see the properties of deployed policies in the Integration Explorer of the IBM App Connect Enterprise Toolkit or on the **Policies** tab of the web user interface (see ["Accessing](#page-100-0) the web user interface" on page 89). You can also see which properties are being used by the deployed flow at run time by using the REST API or web user interface.

For more information about policy deployment, see "What to do next" in ["Creating](#page-338-0) policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on page 327.

# <span id="page-337-0"></span>**Order of precedence for overrides**

You can override a deployed policy by putting an updated policy project in the overrides subdirectory of the integration server work directory and restarting the integration server (see ["Overriding](#page-339-0) deployed policies at run time with the overrides [directory"](#page-339-0) on page 328).

The following precedence rules apply to operational property values:

- The properties in HTTP or HTTPS Connector policies completely override those properties that were set by the HTTP or HTTPS Connector in the ResourceManagers section of the server.conf.yaml file.
- A value in a policy in the overrides subdirectory of the work directory overrides a value in a deployed policy.
- A value in a deployed policy overrides a value in an integration node-level policy that is created by the **mqsicreateconfigurableservice** command .
- A value in an integration node-level policy takes precedence over a value that is overridden in a BAR file or set on the node.
- When no policy exists for an operational property value, the value that is overridden in a BAR file takes precedence over the value that is set on the node.
- When no policy or BAR file override exists for an operational property value, the value that is set on the node takes precedence.

**Tip:** If you designed your message flow to include a local environment override, any property value that is set by the local environment override overrides a value that is set by a policy, a BAR file override, or on the node.

Policies replace configurable services in IBM App Connect Enterprise 11.0. In previous versions, if you used a configurable service to override node properties at run time, a blank property in a configurable service overrode a node property with an empty value. However, when you use a policy, an empty property in a policy does not override the node property with an empty value. In this case, the value that is set by the node property is used.

# **Policy types**

In addition to the policy types that are listed in Policy properties, monitoring profiles and policy sets and bindings are forms of policy that can be used to override properties at run time. For more information about these types of policy, see ["Monitoring](#page-2786-0) profiles" on page 2775 and ["Policy](#page-2673-0) sets" on page 2662.

# <span id="page-338-0"></span>**Creating policies with the IBM App Connect Enterprise Toolkit**

To control message flow behavior at run time, create one or more policies in one or more policy projects and deploy the policy projects.

# **Before you begin**

For more information about policies, read "Policies [overview"](#page-335-1) on page 324.

# **About this task**

Policies are used to override property values so that you can control the behavior of message flows and message flow nodes at run time. You create one or more policies in a policy project, then you deploy one or more policy projects. Policies are XML files; therefore you can create a policy by using an XML editor. Policies are defined by an XML Schema Definition (Policy.xsd), which is found in the default installation directory. (For example, on Windows, you can find the policy definition file at C:\Program Files\IBM \ACE\version\common\schemas\Policy.) However, the following steps describe how to create a policy and a policy project in the IBM App Connect Enterprise Toolkit.

# **Procedure**

- 1. In the Application Development view of the IBM App Connect Enterprise Toolkit, click **New**, then select **Policy**.
- 2. Select an existing policy project or click **New** to create a policy project.
- 3. Enter a name for your policy.

The policy name can include alphanumeric characters and the underscore character. The name cannot include spaces and must start with a letter.

- 4. Click **Finish**.
	- A .policyxml file is created and is opened in the Policy editor.
- 5. In the Policy editor, select the policy type from the list.
- 6. If your chosen policy type has more than one template, select the appropriate template from the list. The template provides default values for some fields.

7. Edit or set appropriate values for your policy.

Mandatory properties are marked with an asterisk. For more information about property values for specific policies, see Policy properties.

8. Save your policy.

Any errors are reported on the **Problems** tab.

# **Results**

A policy that contains the overriding property values is generated. You can see your policy and policy project in the Application Development view.

The values in the policy override the equivalent properties that were configured in the **Properties** view for the node when the message flow was developed.

# **What to do next**

1. Attach the policy to a message flow node by setting the policy name in the appropriate property of the message flow node.

If you want to override a message flow node property with a policy at run time, you need to set the policy name on the message flow node. For example, to configure storage of events for aggregation nodes at run time, first create an Aggregation policy. Next, set the **Aggregate name** property on the AggregateControl or AggregateReply node to the name of the policy. If you do not use an Aggregation policy, the **Aggregate name** property on the Aggregation nodes is used to associated fan-in and fanout flows.

If the policy is deployed in the default policy project for the integration server, specify just the policy name in the message flow property.If the policy is deployed in a non-default policy project, prefix the name of the policy with the policy project name:

{*PolicyProjectName*}:*PolicyName*

You can also reference a policy from a JavaCompute node by using the name of the policy in the Java code; for example:

2. Deploy the policy.

You can deploy one or more policy projects, either in an independent BAR file, or in the same BAR file as the associated message flow.

If a policy name is set specifically on a message flow or message flow node, you must deploy the policy before the message flow can be started. If a policy is not specified explicitly on a message flow or message flow node, you must deploy the policy before or with the message flow (see ["Adding](#page-2481-0) [resources](#page-2481-0) to a BAR file" on page 2470).

Deployed policies are shown in the run sub-directory of the integration server work directory, within a sub-directory with the name of the policy project. You can see the properties of deployed policies in the Integration Explorer of the IBM App Connect Enterprise Toolkit or on the Policies tab of the web user interface (see ["Accessing](#page-100-0) the web user interface" on page 89). You can also see which properties are being used by the deployed flow at run time by using the REST API or web user interface.

# <span id="page-339-0"></span>**Overriding deployed policies at run time with the overrides directory**

You can override a deployed policy by putting an updated policy in the overrides subdirectory of the integration server work directory.

# **About this task**

Policies that are deployed to an integration server are stored in the run directory for that integration server. Each integration server also has an overrides directory, which can contain policies that are read by the integration server when it is starting up. If a policy in the overrides subdirectory has the same name as a policy that is deployed in a BAR file, the policy in the overrides subdirectory takes precedence.

# **Procedure**

To override a deployed policy at run time, complete the following steps.

- 1. In the overrides subdirectory of the integration server, create a subdirectory with the name of the policy project that contains the policy that you want to override. For example, *myPolicyProject*.
- 2. Export the policy project that contains the policy that you want to update from the IBM App Connect Enterprise Toolkit to your file system. You need to include the file policy.descriptor.
- 3. Edit the appropriate property values in the .monprofile.xml file.
- 4. Save the updated .policyxml file and the policy.descriptor file to the subdirectory that you created in Step 1.
- 5. Restart the integration server.

# <span id="page-340-0"></span>**Configuring a default policy project**

You can configure a default policy project for an integration server by setting the policy project name in the integration server's server.conf.yaml configuration file.

# **Before you begin**

- Read ["Overriding](#page-335-0) properties at run time with policies" on page 324 for background information.
- Create a policy project for the required message flow nodes.
- Deploy your message flows to the integration server.

# **About this task**

You can configure a default policy project to be used by an integration server, by setting the **policyProjects** property in the Defaults section of the integration server's server.conf.yaml configuration file, as shown in the following example. The policy project that you specify is then used when a policy is required but no policy name has been specified. The default value for the **policyProject** property is DefaultPolicies.

```
Defaults:
 #defaultApplication: '' # Name a default application under which independent
 resources will be placed
 #policyProject: 'DefaultPolicies' # Name of the Policy project that will be used for
 unqualified Policy references, default is 'DefaultPolicies'
 Policies:
 # Set default policy names, optionally qualified with a policy project as {policy
 project}:name
 #monitoringProfile: '' # Default Monitoring profile
 Credentials:
 # Names a default credential name to be used when a more specific credential is not
 available for the credential type.
 #httpproxy: ''
 #jdbc: ''
 #kafka: ''
 #kerberos: ''
 #ldap: ''
 #odbc: ''
 #mq: ''
 #wsrr: ''
```
# **Procedure**

To configure a default policy project for an integration server, complete the following steps:

1. Use a YAML editor to open the server.conf.yaml file.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor. However, you must ensure that you do not include any tab characters, which are not accepted in YAML and would cause your integration server configuration to fail. If you choose to use a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

For more information about working with YAML, see [http://www.yaml.org/start.html.](http://www.yaml.org/start.html)

2. Set the **policyProject** property in the Defaults section of the server.conf.yaml file, by removing the comment (#) from the start of the policyProject line and either specifying the name of an existing policy project or keeping the default value of 'DefaultPolicies', as shown in the following example:

policyProject: 'DefaultPolicies' # Name of the Policy project that will be used for unqualified Policy references

3. Restart the integration server. The properties that you set in the server.conf.yaml file take effect when the integration server is started. If you modify these properties again, you must also start the integration server again for the subsequent changes to take effect. For more information, see ["Starting](#page-261-0) an [integration](#page-261-0) server" on page 250.

# <span id="page-341-0"></span>**Viewing administration activity in the admin log**

App Connect Enterprise stores a log of administration activity for each integration node and integration server.

# **About this task**

Admin logs are generated for administration activities that occur at the level of integration nodes, managed integration servers, and independent integration servers. At the integration node level, the admin log contains information about events such as starting and stopping integration servers. At the integration server level, the admin log contains information about the admin events that occur on that server. The logs contain information such as the date and time of an action, the description and result of the action (success or failure), and the username and authorized role of the user who initiated the action.

The admin log is enabled by default, and you can view the data either by selecting the **Admin Log** tab in the App Connect Enterprise web user interface, or by using the administration REST API. The web user interface shows the most recent data for the integration node or server since it started, including the BIP message number, message text, timestamp, username, and authorized role. It also shows a set of tags for each entry, which can be used to identify such things as the message flow, the application, and the action that was performed. Admin events that are held in the integration node or server in-memory buffer are loaded and displayed when the tab is first selected. To display events that have occurred since the tab was opened, click **Refresh**. The timestamp shows when the tab was last refreshed.

You can filter the entries that are displayed in the web user interface, as described in ["Filtering](#page-342-0) admin log entries in the web user [interface"](#page-342-0) on page 331.

In addition to displaying admin log entries in the web user interface, you can write admin log entries for an integration node or server to a file, as described in ["Writing](#page-343-0) admin log entries to a file" on page 332. For independent integration servers, you can configure administration logging to write to the console. For information about configuring administration logging, see "Configuring [administration](#page-344-0) logging" on page [333](#page-344-0).

Admin log entries are created for administration actions that are made through all MQSI commands, regardless of whether the integration node or server is running. When a command is run against a running integration node or server, the admin log entries are made by the integration node or server. These admin log events are held in an in-memory list, which can be accessed through the administration REST API and viewed through the **Admin Log** tab of the web user interface. If the admin logging **fileLog** option has been enabled for the integration node or server, the entries are also written to the AdminLog file. When a command is run against an integration node or server that is not running, the command writes the event to the AdminLog file, but it is not accessible to the administration REST API and cannot be viewed through the web user interface.

The username and role that are logged in an admin log entry depend on whether the request is made against a local or remote integration node or integration server (independent or managed), and on whether REST administration basic authentication or authorization is enabled:

- For command, toolkit, web user interface, and REST API requests issued to a *local* integration node or integration server (where *local* means on the same machine):
	- The username is always the logged-in user on the machine.
	- If authorization is enabled, the authorized role is also set to the username.
- For command, toolkit, web user interface, and REST API requests issued to a *remote* integration node or integration server (where *remote* means on a separate machine or using a connection that is specified using a hostname and port):
	- If basic authentication is enabled, the username is set to the authenticated user as verified through a locally-created user using the **mqsiwebuseradmin** command or LDAP.
	- If basic authentication is not enabled, the username is no-auth-user.
	- If authorization is enabled, the authorized role is the role that the user is assigned through the **mqsiwebuseradmin** command or LDAP groups. If the user has multiple roles, the authorized role is the one that granted them access for the request URL and method.
	- If authorization is not enabled, the authorized role is always no-auth-role.

You can disable the admin log by setting the **enabled** property in the **AdminLog** section of the node.conf.yaml or server.conf.yaml file for the integration node or server to **false**. The changes take effect when the integration node or server is restarted. For more information about how to configure administration logging for an integration node or server, see "Configuring [administration](#page-344-0) logging" on page [333](#page-344-0).

# <span id="page-342-0"></span>**Filtering admin log entries in the web user interface**

You can filter the admin log entries that are displayed in the App Connect Enterprise web user interface.

# **Before you begin**

Read the following topics:

- "Viewing [administration](#page-341-0) activity in the admin log" on page 330
- "Configuring [administration](#page-344-0) logging" on page 333

# **About this task**

You can apply filters to control the set of events that are displayed in the web user interface, by entering a search string. You can include one or more tags in the search string, and use exact matching, wildcards, and full regular expressions.

For example, if you want to find all entries that relate to a message flow called myAsyncRequestResponseFlow, you can enter the MSGFLOW: tag followed by the name of the message flow in the search field:

MSGFLOW:myAsyncRequestResponseFlow

As a result of this search, the entries are filtered to display only the activities that were carried out against the myAsyncRequestResponseFlow message flow.

You can use the \* wildcard character to represent a tag with any value (a tag must be present but it can have any value). For example, to find out details of the BAR file in which the message flow was deployed, you can filter the entries to show all events that relate to the specified message flow and that also contain a BAR\_FILE: tag:

MSGFLOW:myAsyncRequestResponseFlow BAR\_FILE:\*

The resulting filtered list displays only events relating to the myAsyncRequestResponseFlow message flow, including details of the BAR file in which it was deployed.

You can also use regular expression syntax in the search string to set patterns for matching the entries required. For example, to display all the deploy events that have occurred as a result of the **mqsideploy** command being run, you can search for matches to the REQUEST\_ID: tags that include mqsideploy, preceded by a regular expression .\* to match the timestamp prefix, and followed by .\* to match the process ID suffix. By also including the HTTP\_METHOD tag that matches POST, only the event that occurs when the command is run is displayed, and not all the events relating to the deployment resource changes that result from the deploy:

```
REQUEST_ID:.*mqsideploy.* HTTP_METHOD:POST
```
# <span id="page-343-0"></span>**Writing admin log entries to a file**

Configure an integration node or server to write admin log entries to a file, by setting properties in the node.conf.yaml or server.conf.yaml configuration file.

#### **Before you begin**

Read the following topics:

- "Viewing [administration](#page-341-0) activity in the admin log" on page 330
- "Configuring [administration](#page-344-0) logging" on page 333

### **About this task**

In addition to displaying admin log entries in the web user interface, you can configure the integration node or integration server to write the contents of the admin log to a file.

For independent integration servers, the admin log files are created in the adminLog subdirectory of the integration server's working directory:

*workDir*/adminLog

For integration nodes and their managed integration servers, the admin log files are created in the common/adminLog directory (*workDir*/common/adminLog), with a subdirectory for each integration node and integration server:

*workDir*/common/adminLog/*integrationNodeName*/*integrationServerName*

For integration nodes that were created with a shared work path, the admin logs are created in the shared work path to ensure that they are accessible to both nodes in a multi-instance configuration.

#### **Procedure**

Configure an integration node or server to write a log of admin events to a file, by modifying the node.conf.yaml or server.conf.yaml configuration file for the integration node or server:

1. Open the appropriate node.conf.yaml or server.conf.yaml configuration file by using a YAML editor.

If you are not able to access a YAML editor, you can edit the file by using a plain text editor. However, you must ensure that you do not include any tab characters. Tab characters are not valid in YAML files and they will cause your configuration to fail. If you are using a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

- 2. Set the following properties in the **AdminLog** section of the appropriate node.conf.yaml or server.conf.yaml file:
	- a) Enable the contents of the admin log to be written to a file, by setting the **fileLog** property to true. By default, this property is set to false.
	- b) Specify the number of days for which the log files are to be stored in the file system before being deleted, by setting the **fileLogRetentionPeriod** property.
	- c) Specify the number of files that are to be stored each day, by setting the **fileLogCountDaily** property.
	- d) Specify the maximum file log size to be stored each day, by setting the **fileLogSize** property. By default, if file logging is enabled, each daily log file is stored for 30 days before it is deleted, and for each of those 30 days, up to 10 files are stored, up to a maximum of 100MB each per day. For example:

```
AdminLog:
 enabled: true # Control logging admin log messages. Set to true or false,
 default is true.
 # When enabled the maximum amount of disk space required for admin log files is
 # fileLogRetentionPeriod * fileLogCountDaily * fileLogSize
 fileLog: false # Control writing admin log messages to file. Set to true or
 false, default is false.
 fileLogRetentionPeriod: 30 # Sets the number of days to record admin log.
 # After this, old files are deleted as new ones are created.
 Default is 30 days.
 fileLogCountDaily: 10 # Maximum number of admin log files to write per day,
 default is 10 per day.
 fileLogSize: 100 # Maximum size in MB for each admin log file. Maximum size
 is 2000MB, default size is 100MB.
 consoleLog: false # Control writing admin log messages to standard out. Set to
 true or false, default is false.
 consoleLogFormat: 'idText' # Control the format of admin log messages written to
 standard out. Set to idText, text, or ibmjson. Default is idText.
```
At the end of the specified retention period, the next log file to be created causes any log files older than the retention period to be deleted. When the maximum number of daily files is exceeded, the oldest file on that day is deleted, and the remaining files are renamed.

3. Restart the integration node or integration server for the changes to take effect. Changes to the server.conf.yaml and node.conf.yaml files take effect only when the modified integration node or server is restarted.

# <span id="page-344-0"></span>**Configuring administration logging**

Configure the logging of administration activity for an integration node or server by setting properties in the node.conf.yaml or server.conf.yaml configuration file.

#### **Before you begin**

Read the topic "Viewing [administration](#page-341-0) activity in the admin log" on page 330.

# **About this task**

The admin log is enabled by default. You can view the events that are held in memory by integration nodes or servers, either in the App Connect Enterprise web user interface or by using the administration REST API.

You can also configure an integration node or server to write the admin log data to a file, as described in ["Writing](#page-343-0) admin log entries to a file" on page 332.

For independent integration servers, you can enable the admin log to write to the App Connect Enterprise console, by setting the **consoleLog** property in the **AdminLog** section of the server.conf.yaml file to true. By default, this value is set to false. You can specify the format of the admin log messages that are written to standard out by setting the **consoleLogFormat** property to ibmjson, text, or idText. If no value is set, the default format is idText. For example:

AdminLog: enabled: true # Control logging admin log messages. Set to true or false, default is true. # When enabled the maximum amount of disk space required for admin log files is # fileLogRetentionPeriod \* fileLogCountDaily \* fileLogSize fileLog: false # Control writing admin log messages to file. Set to true or false, default is false. fileLogRetentionPeriod: 30 # Sets the number of days to record admin log. # After this, old files are deleted as new ones are created. Default is 30 days. fileLogCountDaily: 10 # Maximum number of admin log files to write per day, default is 10 per day. fileLogSize: 100 # Maximum size in MB for each admin log file. Maximum size is 2000MB, default size is 100MB. consoleLog: true # Control writing admin log messages to standard out. Set to true or false, default is false. consoleLogFormat: 'ibmjson' # Control the format of admin log messages written to standard out. Set to idText, text, or ibmjson. Default is idText if unset.

You can disable the admin log by setting the *enabled* property to **false**.

The changes to the server.conf.yaml or node.conf.yaml file take effect only when the integration node or server is restarted.

# <span id="page-345-0"></span>**Managing resources by using the administration REST API**

IBM App Connect Enterprise supports the Representational State Transfer Application Programming Interface (REST API), which you can use to administer integration nodes, integration servers, and other resources.

#### **About this task**

IBM App Connect Enterprise provides support for the REST API on Linux, AIX, and Windows platforms.

The REST API classes and methods are described in the App Connect Enterprise REST API V2 specification, which you can view in a browser by specifying the address of your integration node or integration server, and the administration REST API port, followed by /apidocs. For example, to display the REST API specification for an integration node, enter a URL as shown in the following example (specifying either http or https):

https://localhost:4414/apidocs

where localhost is the address of the integration node, and 4414 is the admin REST API port specified in the node.conf.yaml file.

To display the REST API specification for an integration server, enter a URL as shown in the following example (specifying either http or https):

https://green.company.com:7600/apidocs

where green.company.com is the address of the integration server, and 7600 is the admin REST API port specified in the server.conf.yaml file.

You can also see details of the REST API here: REST API for [administering](https://github.com/ot4i/ace-admin-api) integration nodes and [integration](https://github.com/ot4i/ace-admin-api) servers where:

- openapi-appconnectenterprise.yaml details the REST API for administering integration nodes.
- openapi-appconnectenterpriseserver.yaml details the REST API for administering integration servers.

The REST API documentation is also provided with your installation of App Connect Enterprise, in the following directories:

- *install\_dir*\server\nodejs\node\_modules\@ibm-app-connect\ace-admin-api\docs \server
- *install\_dir*\server\nodejs\node\_modules\@ibm-app-connect\ace-admin-api\docs \node

where *install\_dir* is the directory in which App Connect Enterprise is installed.

For more information about how to use the administration REST API, see the following topics:

- ["Administering](#page-346-0) integration servers by using the administration REST API" on page 335
- "Using trace through the [administration](#page-356-0) REST API" on page 345
- "Monitoring by using the [administration](#page-375-0) REST API" on page 364
- ["Administering](#page-399-0) applications, REST APIs, and integration services by using the administration REST API" on [page](#page-399-0) 388
- "Using resources statistics through the [administration](#page-443-0) REST API" on page 432
- "Setting message flow user-defined properties at run time by using the [administration](#page-447-0) REST API" on [page](#page-447-0) 436
- "Updating the HTTPS Connector resource manager by using the [administration](#page-451-0) REST API" on page [440](#page-451-0)

# <span id="page-346-0"></span>**Administering integration servers by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to administer integration servers.

# **About this task**

You can use the administration REST API to perform the following functions:

- Create, display, start, stop, restart, and delete integration servers that are managed by an integration node.
- Deploy resources to, and delete resources from independent integrations servers and managed integration servers.
- Shut down independent integration servers.

The REST API classes and methods are described in the App Connect Enterprise REST API V2 specification, which you can view in a browser, on GitHub, or in the documentation that is provided as part of your App Connect Enterprise installation. For more information on how to access this information, see "Managing resources by using the [administration](#page-345-0) REST API" on page 334.

# **Displaying integration servers by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to display the properties of managed integration servers.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- ["Administering](#page-346-0) integration servers by using the administration REST API" on page 335

• Display the properties of an integration server:

```
GET http://hostname:port/apiv2/servers/integrationServerName
```
For example, to display the properties of integration server ACESERV1, run the following curl command:

curl -X GET http://hostname:port/apiv2/servers/ACESERV1

If the command is successful, an HTTP status code 200 and a response similar to the following are returned:

```
{
 "hasChildren": true,
 "name": "ACESERV1",
 "type": "integrationServer",
 "uri": "/apiv2/servers/ACESERV1",
 "properties": {
 "brokerDefaultCCSID": "5348",
 "dataSourceName": "",
 "dataSourcePassword": "********",
 "dataSourceUserId": "LocalSystem",
 "defaultConfigurationTimeout": 300,
 "defaultQueueManager": "",
 "forceServerHTTPS": false,
 "jvmDebugPort": 0,
 "jvmMaxHeapSize": 268435456,
 "jvmMinHeapSize": 33554432,
 "lilPath": "",
 "mqTrustedQueueManager": "no",
 "name": "ACESERV1",
 "stopIfDefaultQMUnavailable": false,
 "trace": "none",
 "traceNodeLevel": true,
 "traceSize": "1G",
 "type": "IntegrationServer"
 },
 "descriptiveProperties": {
 "buildLevel": "ib000-L200318.17215 (S000-L200318.16524)",
 "platformArchitecture": "AMD64",
 "platformName": "Windows 10 Enterprise",
 "platformVersion": "6.3 build 19041 ",
 "productName": "IBM App Connect Enterprise",
 "version": "11.0.0.8"
 },
 "active": {
 "defaultApplicationName": "ACESERV1_DefaultApplication",
 "exceptionLoggingOn": false,
 "isRunning": true,
 "lastMessageEpoch": 0,
 "lastMessageTime": "1970-01-01T00:00:00Z",
 "monitoring": "inactive",
 "monitoringProfile": "",
 "processId": 24096,
 "serviceTraceOn": false,
 "startupEpoch": 1604864621,
 "startupTime": "2020-11-08T19:43:41Z",
 "state": "started",
 "userTraceOn": false
 },

 "links": []
}
```
Additionally, you can use the depth query parameter in the API call to obtain information about more properties of the integration server. For example, use the following curl command:

curl -X GET http://hostname:port/apiv2/servers/ACESERV1?depth=2

• Display the properties of all managed integration servers:

GET http://hostname:port/apiv2/servers

For example, run the following curl command:

```
curl -X GET http://hostname:port/apiv2/servers
```
If the command is successful, an HTTP status code 200 and a response similar to the following are returned:

```
{
 "type": "integrationServers",
 "children": [
 {
 "name": "ACESERV1",
 "hasChildren": true,
 "uri": "/apiv2/servers/ACESERV1",
 "type": "integrationServer",
 "active": {
 "processId": 22920,
 "isRunning": true,
 "state": "started"
 }
 },
 {
 "name": "ACESERV2",
 "hasChildren": true,
 "uri": "/apiv2/servers/ACESERV2",
 "type": "integrationServer",
 "active": {
 "processId": 24536,
 "isRunning": true,
 "state": "started"
 }
 }
 ]
}
```
Additionally, you can use the depth query parameter in the API call to obtain information about more properties of the integration server. For example, use the following curl command:

curl -X GET http://hostname:port/apiv2/servers?depth=2

# **Creating an integration server by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to create an integration server that is managed by the integration node.

#### **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- ["Administering](#page-346-0) integration servers by using the administration REST API" on page 335

### **Procedure**

• Create a managed integration server:

POST http://hostname:port/apiv2/servers

For example, to create an integration server called ACESERV1, run the following curl command:

```
curl -X POST http://hostname:port/apiv2/servers --header 'content-type:application/json' --
data '{"name":"ACESERV1","type":"integrationServer"}'
```
If the command is successful, an HTTP status code 202 is returned.

# <span id="page-349-0"></span>**Starting an integration server by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to start a managed integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- ["Administering](#page-346-0) integration servers by using the administration REST API" on page 335

# **Procedure**

• Start an integration server:

POST http://hostname:port/apiv2/servers/*integrationServerName*/start

For example, to start the integration server called ACESERV1, run the following curl command:

curl -X POST http://hostname:port/apiv2/servers/ACESERV1/start

If the command is successful, an HTTP status code 202 is returned.

# <span id="page-349-1"></span>**Stopping an integration server by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to stop a managed integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- ["Administering](#page-346-0) integration servers by using the administration REST API" on page 335

# **Procedure**

• Stop an integration server:

POST http://hostname:port/apiv2/servers/*integrationServerName*/stop

For example, to stop the integration server called ACESERV1, run the following curl command:

curl -X POST http://hostname:port/apiv2/servers/ACESERV1/stop

If the command is successful, an HTTP status code 204 is returned.

# **Restarting integration servers by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to restart a specific managed integration server or all integration servers that are managed by the integration node.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- ["Administering](#page-346-0) integration servers by using the administration REST API" on page 335

• Restart an integration server:

POST http://hostname:port/apiv2/servers/*integrationServerName*/restart

For example, to restart the integration server called ACESERV1, run the following curl command:

curl -X POST http://hostname:port/apiv2/servers/ACESERV1/restart

If the command is successful, an HTTP status code 200 is returned.

• Restart all integration servers:

POST http://hostname:port/apiv2/restart-all-servers

For example, run the following curl command:

curl -X POST http://hostname:port/apiv2/restart-all-servers

If the command is successful, an HTTP status code 200 is returned.

# **Deleting an integration server by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to delete a managed integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- ["Administering](#page-346-0) integration servers by using the administration REST API" on page 335

#### **Procedure**

• Delete an integration server:

DELETE http://hostname:port/apiv2/servers/*integrationServerName*

For example, to delete the integration server called ACESERV1, run the following curl command:

curl -X DELETE http://hostname:port/apiv2/servers/ACESERV1

If the command is successful, an HTTP status code 200 is returned.

# **Deploying resources to an integration server by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to deploy resources such as BAR files to an integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- ["Administering](#page-346-0) integration servers by using the administration REST API" on page 335

This topic describes how to deploy resources to an integration server by using the administration REST API. You can use one of two operations in your administration REST API command to deploy resources:

- delete-all with one of the following values:
	- true to ensure deletion of all resources already deployed to the integration server before deploying your resource.
	- false to perform deployment of the resource without deleting any resources that are already deployed to the integration server.
- deploy-action with a value of ImpactAnalysis to perform an impact analysis of the deployment without actually deploying the resource.

You can specify delete-all or deploy-action. You cannot specify both in the same administration REST API command.

### **Procedure**

Deploy a resource.

• For an independent integration server:

POST http://hostname:port/apiv2/deploy

For example, to deploy a BAR file called httpreqreply.bar and delete all resources already deployed to the integration server, use the following curl command:

```
curl -X POST "http://hostname:port/apiv2/deploy?delete-all=true" -H 'accept:application/json'
 -H 'content-type:application/octet-stream' --data-binary @/tmp/httpreqreply.bar
```

```
{
 "type": "responseLog",
 "count": 3,
 "uri": "",
 "LogEntry": [
 {
 "type": "logEntry",
 "message": {
 "number": 9521,
 "severity": 0,
 "severityCode": "I",
 "source": "BIPmsgs",
 "inserts": 2,
 "timestamp": 1592141204,
 "threadId": 20730,
 "threadSequenceNumber": 1
 },
 "text": "BIP9521I: Application 'HttpReqReply' has been deleted. ",
 "detailedText": "The resource 'HttpReqReply' of type 'Application' has been deleted. "
 },
 {
 "type": "logEntry",
 "message": {
 "number": 9332,
 "severity": 0,
 "severityCode": "I",
 "source": "BIPmsgs",
 "inserts": 3,
 "timestamp": 1592141204,
 "threadId": 20730,
 "threadSequenceNumber": 2
 },
 "text": "BIP9332I: Application 'HttpReqReply' has been created successfully. ",
 "detailedText": "The resource 'HttpReqReply' of type 'Application' has been
 successfully created. "
 },
 {
```

```
 "type": "logEntry",
 "message": {
 "number": 9326,
 "severity": 0,
 "severityCode": "I",
 "source": "BIPmsgs",
 "inserts": 1,
 "timestamp": 1592141204,
 "threadId": 20730,
 "threadSequenceNumber": 3
 },
 "text": "BIP9326I: The source 'rest-deploy.bar' has been successfully deployed. ",
 "detailedText": ""
 }
 ]
}
```
To employ the query parameter ImpactAnalysis before deploying a BAR file called httpreqreply.bar, use the following curl command:

```
curl -X POST "http://hostname:port/apiv2/deploy?deploy-action=ImpactAnalysis" -H
 'accept:application/json' -H 'content-type:application/octet-stream' --data-binary @/tmp/
httpreqreply.bar
```

```
{
 "type": "responseLog",
 "count": 2,
 "uri": "",
 "LogEntry": [
 {
 "type": "logEntry",
 "message": {
 "number": 2795,
 "severity": 0,
 "severityCode": "I",
 "source": "BIPmsgs",
 "inserts": 2,
 "timestamp": 1592148512,
 "threadId": 31842,
 "threadSequenceNumber": 1
 },
 "text": "BIP2795I: Modified Application 'HttpReqReply' has passed validation. ",
 "detailedText": ""
 },
 {
 "type": "logEntry",
 "message": {
 "number": 2781,
 "severity": 0,
 "severityCode": "I",
 "source": "BIPmsgs",
 "inserts": 1,
 "timestamp": 1592148512,
 "threadId": 31842,
 "threadSequenceNumber": 2
 },
 "text": "BIP2781I: BAR file 'rest-deploy.bar' has successfully completed analysis. ",
 "detailedText": ""
 }
 ]
}
```
• For a managed integration server:

POST http://hostname:port/apiv2/servers/*integrationServerName*/deploy

For example, to deploy a BAR file called httpreqreply.bar to integration server ACESERV1 without deleting any resources that are deployed to the integration server, use the following curl command:

```
curl --request POST --url "http://hostname:port/apiv2/servers/ACESERV1/deploy?delete-
all=false" --header 'accept:application/json' --header 'content-type:application/octet-
stream' --data-binary @C:\Toolkit_workspace\ACET11\workspace\BARfiles\httpreqreply.bar
```
If the command is successful, an HTTP status code 200 is returned.

# **Deleting resources deployed to an integration server by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to delete resources that are deployed to an integration server. The resources to be deleted must already be deployed on the integration server.

### **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- ["Administering](#page-346-0) integration servers by using the administration REST API" on page 335

#### **About this task**

The following sections contain instructions for deleting deployed resources on an integration server:

- "Deleting a specific deployed resource on an [integration](#page-353-0) server" on page 342
- "Deleting all deployed resources on an [integration](#page-354-0) server" on page 343

#### <span id="page-353-0"></span>*Deleting a specific deployed resource on an integration server*

#### **Procedure**

Delete a resource

• For an independent integration server:

POST http://hostname:port/apiv2/delete

For example, to delete the deployed application called HTTPTestApplication, use the following curl command:

curl -X POST http://hostname:port/apiv2/delete?names=HTTPTestApplication

```
{
 "type": "responseLog",
 "count": 2,
 "uri": "/apiv2/delete",
 "LogEntry": [
 {
 "type": "logEntry",
 "message": {
 "number": 1062,
 "severity": 0,
 "severityCode": "I",
 "source": "BIPmsgs",
 "inserts": 2,
```

```
 "timestamp": 1604862778,
 "threadId": 21116,
 "threadSequenceNumber": 1
 },
 "text": "BIP1062I: Removing the following objects from integration server
 'KCTEST': HTTPTestApplication ",
 "detailedText": ""
 },
 {
 "type": "logEntry",
 "message": {
 "number": 9521,
 "severity": 0,
 "severityCode": "I",
 "source": "BIPmsgs",
 "inserts": 2,
 "timestamp": 1604862783,
 "threadId": 21116,
 "threadSequenceNumber": 2
 },
 "text": "BIP9521I: Application 'HTTPTestApplication' has been deleted. ",
 "detailedText": "The resource 'HTTPTestApplication' of type 'Application' has
 been deleted. "
 }
 ]
}
```
To delete more than one resource, specify a colon-delimited set of deployed resource names. For example, to delete the deployed applications called HTTPTestApplication and MonitoringApp, use following curl command.

curl -X POST http://hostname:port/apiv2/delete?names=HTTPTestApplication:MonitoringApp

• For a managed integration server:

POST http://hostname:port/apiv2/servers/*integrationServerName*/delete

For example, to delete the application called HTTPTestApplication, which is deployed on integration server ACESERV1, use the following curl command:

curl -X POST http://hostname:port/apiv2/servers/ACESERV1/delete?names=HTTPTestApplication

To delete more than one resource, specify a colon-delimited set of deployed resource names. For example, to delete the applications called HTTPTestApplication and MonitoringApp, which are deployed on integration server ACESERV1, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/servers/ACESERV1/delete?
names=HTTPTestApplication:MonitoringApp
```
To delete a policy project that contains non-dynamic policies, the **"restart-allapplications=true"** query parameter is required. When you specify this parameter, all applications are stopped prior to the resources being deleted, and the applications are then restarted according to the value specified in the **startMode** parameter. Errors are reported for any remaining resources that cannot be started due to missing dependencies.

For example, to delete the policy project called theJDBCPolicies, which is deployed on integration server ACESERV1, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/servers/ACESERV1/delete?
names=theJDBCPolicies&restart-all-applications=true
```
#### <span id="page-354-0"></span>*Deleting all deployed resources on an integration server*

### **Procedure**

Delete all deployed resources.

```
POST http://hostname:port/apiv2/delete-all
```
For example, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/delete-all
```
If the command is successful, an HTTP status code 200 and a response similar to the following are returned:

```
{
 "type": "responseLog",
 "count": 3,
 "uri": "/apiv2/delete-all",
 "LogEntry": [
 {
 "type": "logEntry",
 "message": {
 "number": 9521,
 "severity": 0,
 "severityCode": "I",
 "source": "BIPmsgs",
 "inserts": 2,
 "timestamp": 1604862622,
 "threadId": 19616,
 "threadSequenceNumber": 1
 },
 "text": "BIP9521I: Application 'MonitoringPayloadApp' has been deleted. ",
 "detailedText": "The resource 'MonitoringPayloadApp' of type 'Application' has
 been deleted. "
 },
 {
 "type": "logEntry",
 "message": {
 "number": 9521,
 "severity": 0,
 "severityCode": "I",
 "source": "BIPmsgs",
 "inserts": 2,
 "timestamp": 1604862622,
 "threadId": 19616,
 "threadSequenceNumber": 2
 },
 "text": "BIP9521I: Application 'MyHttpTestApp' has been deleted. ",
 "detailedText": "The resource 'MyHttpTestApp' of type 'Application' has been
 deleted. "
 },
 {
 "type": "logEntry",
 "message": {
 "number": 9521,
 "severity": 0,
 "severityCode": "I",
 "source": "BIPmsgs",
 "inserts": 2,
 "timestamp": 1604862622,
 "threadId": 19616,
 "threadSequenceNumber": 3
 },
 "text": "BIP9521I: PolicyProject 'MonitoringPolicyProject' has been deleted. ",
 "detailedText": "The resource 'MonitoringPolicyProject' of type 'PolicyProject'
 has been deleted. "
 }
 ]
}
```
• For a managed integration server:

POST http://hostname:port/apiv2/servers/*integrationServerName*/delete-all

For example, to delete all resources deployed on integration server ACESERV1, use the following curl command:

curl -X POST http://hostname:port/apiv2/servers/ACESERV1/delete-all

# **Shutting down an integration server by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to shut down an independent integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- ["Administering](#page-346-0) integration servers by using the administration REST API" on page 335

# **Procedure**

• Shut down an integration server:

POST http://hostname:port/apiv2/shutdown

For example, run the following curl command:

curl -X POST http://hostname:port/apiv2/shutdown

If the command is successful, an HTTP status code 204 is returned.

# <span id="page-356-0"></span>**Using trace through the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to administer integration nodes, integration servers, and other resources.

# **About this task**

You can set, update, and display trace properties on integration nodes, integration servers, and Trace nodes in integration flows.

The REST API classes and methods are described in the App Connect Enterprise REST API V2 specification, which you can view in a browser, on GitHub, or in the documentation that is provided as part of your App Connect Enterprise installation. For more information on how to access this information, see "Managing resources by using the [administration](#page-345-0) REST API" on page 334.

# <span id="page-356-1"></span>**Using trace on an integration node by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to set, update, and display the trace properties of an integration node.

# **Before you begin**

Read "Managing resources by using the [administration](#page-345-0) REST API" on page 334.

# **Procedure**

Use the information in the following topics to help you set, update, and display trace properties for an integration node.

- "Displaying trace properties on an integration node by using the [administration](#page-358-0) REST API" on page [347](#page-358-0)
- "Setting trace on an integration node by using the [administration](#page-357-0) REST API" on page 346
- "Updating trace properties on an integration node by using the [administration](#page-357-1) REST API" on page [346](#page-357-1)

# <span id="page-357-0"></span>*Setting trace on an integration node by using the administration REST API*

You can use the IBM App Connect Enterprise administration REST API to enable trace for an integration node dynamically, without having to restart the integration node.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration node by using the [administration](#page-356-1) REST API" on page 345

# **About this task**

You can use the following REST API method to enable trace on an integration node:

```
POST http://hostname:port/apiv2/trace/agent/service-trace
```
The changes take effect without restarting the integration node.

For example, use the following curl command to enable trace at debug level with trace size of 2048576KB (200MB):

```
curl -X POST -H 'accept:application/json' -H 'content-type:application/json' http://
hostname:port/apiv2/trace/agent/service-trace 
-d '{"properties":{"traceLevel":"debug", "traceMode":"safe", "traceSizeKb":2048576}}'
```
The POST operation updates the **Active** section of the trace object. If the command is successful, an HTTP status code 200 is returned.

### <span id="page-357-1"></span>*Updating trace properties on an integration node by using the administration REST API*

You can use the IBM App Connect Enterprise administration REST API to update the trace properties of an integration node dynamically, without having to restart the integration node.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration node by using the [administration](#page-356-1) REST API" on page 345

# **About this task**

You can use the following REST API method to update and persist the trace properties of an integration node:

```
POST http://hostname:port/apiv2/trace/agent/service-trace
```
For example, use the following curl command to enable trace at debug level with trace size of 2048576KB (200MB). These options are persisted in the node.conf.yaml configuration file in the overrides directory of the integration node.

```
curl -X PATCH -H 'accept:application/json' -H 'content-type:application/json' http://
hostname:port/apiv2/trace/agent/service-trace 
-d '{"properties":{"traceLevel":"debug", "traceMode":"safe", "traceSizeKb":2048576}}'
```
The PATCH operation updates the **properties** section of the trace object.

If the command is successful, an HTTP status code 204 is returned. You can see the updated values in the overrides directory of the integration node.

# <span id="page-358-0"></span>*Displaying trace properties on an integration node by using the administration REST API*

You can use the IBM App Connect Enterprise administration REST API to display the trace properties of an integration node.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration node by using the [administration](#page-356-1) REST API" on page 345

# **About this task**

You can use the following REST API method to query the trace properties of an integration node:

```
GET http://hostname:port/apiv2/trace/agent
GET http://hostname:port/apiv2/trace/agent/service-trace
```
For example, use the following curl command:

```
CURL -X GET http://hostname:port/apiv2/trace/agent
```
A response similar to the following is returned:

```
{
 "name": "agentTrace",
 "type": "trace",
 "children": {
 "serviceTrace": {
 "name": "serviceTrace",
 "type": "serviceTrace",
 "properties": {
 "traceLevel": "none",
 "traceMode": "safe",
 "traceSizeKb": 1048576
 },
 "active": {
 "traceLevel": "none",
 "traceMode": "safe",
 "traceSizeKb": 1048576
 }
 }
 }
}
```
The **properties** section displays the values that are persisted and the **active** section displays the values that are currently in effect.

# <span id="page-358-1"></span>**Using trace on an integration server by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to set, update, and display the trace properties of an integration server.

#### **Before you begin**

Read "Managing resources by using the [administration](#page-345-0) REST API" on page 334.

# **About this task**

You can dynamically update the trace properties of an integration server by using the PATCH verb in the administration REST API. Updates that are made by using the PATCH verb are persisted in the overrides subdirectory of the integration server's working directory, which means that the updates are not lost if the integration server is restarted.

The following topics contain information about how to use service trace, user trace, and Trace nodes on an integration server, by using the administration REST API:

# **Procedure**

- "Using service trace on an integration server by using the [administration](#page-359-0) REST API" on page 348
- "Using user trace on an integration server by using the [administration](#page-365-0) REST API" on page 354
- "Using Trace nodes on an integration server by using the [administration](#page-371-0) REST API" on page 360
- "Displaying trace properties on an integration server by using the [administration](#page-373-0) REST API" on page [362](#page-373-0)

# <span id="page-359-0"></span>*Using service trace on an integration server by using the administration REST API*

You can use the IBM App Connect Enterprise administration REST API to start, stop, and reset service trace on an integration server, and to set, update, and display service trace properties.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration server by using the [administration](#page-358-1) REST API" on page 347

# **Procedure**

The following topics contain information about how to use service trace by using the administration REST API.

- "Setting service trace on an integration server by using the [administration](#page-359-1) REST API" on page 348
- "Updating service trace properties on an integration server by using the [administration](#page-360-0) REST API" on [page](#page-360-0) 349
- "Starting service trace on an integration server by using the [administration](#page-361-0) REST API" on page 350
- "Stopping service trace on an integration server by using the [administration](#page-363-0) REST API" on page 352
- "Resetting service trace on an integration server by using the [administration](#page-363-1) REST API" on page 352
- "Displaying service trace properties for an integration server by using the [administration](#page-364-0) REST API" on [page](#page-364-0) 353

<span id="page-359-1"></span>*Setting service trace on an integration server by using the administration REST API* You can use the IBM App Connect Enterprise administration REST API to set service trace on an integration server dynamically, without having to restart the integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration server by using the [administration](#page-358-1) REST API" on page 347

# **Procedure**

You can use the following REST API methods to set service trace on an integration server.

• For an independent integration server:

POST http://hostname:port/apiv2/trace/service-trace

For example, use the following curl command:

```
curl -X POST -H 'accept:application/json' -H 'content-type:application/json' http://
hostname:port/apiv2/trace/service-trace
```

```
-d '{"properties": { "stopOn": "2060", "traceLevel": "debug", "traceMode":
 "temp","traceSizeKb": 1048576 }}'
```
• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/trace/service-trace

For example, to enable debug-level service trace for integration server ACESERV1, with a trace size of 100MB, a trace mode of temp, and automatic termination of the trace on occurrence of a BIP 2060 message, run the following command:

```
curl -X POST -H 'accept:application/json' -H 'content-type:application/json' http://
hostname:port/apiv2/servers/ACESERV1/trace/service-trace 
-d '{"properties": { "stopOn": "2060", "traceLevel": "debug", "traceMode":
 "temp","traceSizeKb": 1048576 }}'
```
In both cases, the POST operation updates the **Active** section of the trace object. If the command is successful, an HTTP status code 200 is returned.

You can control the granularity of the information captured in the service trace, by setting the **traceLevel** property to one of the following values:

- normal
- debug
- debugTree
- diagnostic
- diagnosticTree

<span id="page-360-0"></span>*Updating service trace properties on an integration server by using the administration REST API* You can use the IBM App Connect Enterprise administration REST API to update and persist the service trace properties for an integration server dynamically, without having to restart the integration server.

### **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration server by using the [administration](#page-358-1) REST API" on page 347

### **About this task**

You can dynamically update service trace properties by using the PATCH verb in the administration REST API. Updates that are made by using the PATCH verb are persisted in the overrides subdirectory of the integration server's working directory, which means that the updates are not lost if the integration server is stopped.

You can use the following REST API method to update and persist the service trace properties of an integration server:

### **Procedure**

• For an independent integration server:

PATCH http://hostname:port/apiv2/trace/service-trace

For example, to enable and persist a debug-level service trace with a trace size of 100MB, a trace mode of safe, and automatic termination of the trace on occurrence of a BIP 2060 message, run the following command:

```
curl -X PATCH -H 'accept:application/json' -H 'content-type:application/json' http://
hostname:port/apiv2/trace/service-trace
```

```
-d '{"properties": { "stopOn": "2060", "traceLevel": "debug", "traceMode":
 "safe","traceSizeKb": 1048576 }}'
```
• For an integration server that is managed by an integration node:

PATCH http://hostname:port/apiv2/servers/*integrationServerName*/trace/service-trace

For example, to enable and persist a debug-level service trace for integration server ACESERV1, with a trace size of 100MB, a trace mode of temp, and automatic termination of the trace on occurrence of a BIP 2060 message, run the following command:

```
curl -X PATCH -H 'accept:application/json' -H 'content-type:application/json' http://
hostname:port/apiv2/servers/ACESERV1/trace/service-trace 
-d '{"properties": { "stopOn": "2060", "traceLevel": "debug", "traceMode":
 "temp","traceSizeKb": 1048576 }}'
```
The PATCH operation updates the **properties** section of the trace object. If the command is successful, an HTTP status code 204 is returned. You can see the updated values in the overrides subdirectory of the integration server's working directory.

<span id="page-361-0"></span>*Starting service trace on an integration server by using the administration REST API* You can use the IBM App Connect Enterprise administration REST API to start service trace at the required level.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration server by using the [administration](#page-358-1) REST API" on page 347

# **About this task**

You can control the granularity of the information captured in the service trace, by setting the **traceLevel** property to one of the following values:

- normal
- debug
- debugTree
- diagnostic
- diagnosticTree

Use the following REST API methods to start service trace on an integration server at the specified debug level:

- For an independent integration server:
	- To enable service trace at **debug** level:

POST http://hostname:port/apiv2/start-service-trace

For example:

curl -X POST http://hostname:port/apiv2/start-service-trace

– To enable service trace at **debugTree** level:

POST http://hostname:port/apiv2/start-service-debugtree-trace

For example:

curl -X POST http://hostname:port/apiv2/start-service-debugtree-trace

– To enable service trace at **diagnostic** level:

POST http://hostname:port/apiv2/start-service-diagnostic-trace

For example:

curl -X POST http://hostname:port/apiv2/start-service-diagnostic-trace

– To enable service trace at **diagnosticTree** level:

POST http://hostname:port/apiv2/start-service-diagnostictree-trace

For example:

curl -X POST http://hostname:port/apiv2/start-service-diagnostictree-trace

– To enable service trace at **normal** level:

POST http://hostname:port/apiv2/start-service-normal-trace

For example:

curl -X POST http://hostname:port/apiv2/start-service-normal-trace

• For an integration server that is managed by an integration node:

To enable service trace at **debug** level:

POST http://hostname:port/apiv2/servers/*integrationServerName*/start-service-trace

For example, use the following curl command to enable debug-level service trace for integration server ACESERV1:

curl -X POST http://hostname:port/apiv2/servers/ACESERV1/start-service-trace

You can also start the service trace at different trace levels, as shown in the following examples:

POST http://hostname:port/apiv2/servers/*integrationServerName*/start-service-debugtree-trace

POST http://hostname:port /apiv2/servers/*integrationServerName*/start-service-diagnostic-trace

POST http://hostname:port /apiv2/servers/*integrationServerName*/start-service-diagnostictreetrace

POST http://hostname:port /apiv2/servers/*integrationServerName*/start-service-normal-trace

<span id="page-363-0"></span>*Stopping service trace on an integration server by using the administration REST API* You can use the IBM App Connect Enterprise administration REST API to stop service trace on an integration server dynamically, without having to restart the integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration server by using the [administration](#page-358-1) REST API" on page 347

# **Procedure**

You can use the following REST API method to stop service trace (for any trace level) on an integration server.

• For an independent integration server:

POST http://hostname:port/apiv2/stop-service-trace

For example, run the following curl command:

curl -X POST http://hostname:port/apiv2/stop-service-trace

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/stop-service-trace

For example, run the following curl command to stop service trace for integration server ACESERV1:

curl -X POST http://hostname:port/apiv2/servers/ACESERV1/stop-service-trace

<span id="page-363-1"></span>*Resetting service trace on an integration server by using the administration REST API* You can use the IBM App Connect Enterprise administration REST API to reset server trace properties for an integration server dynamically, without having to restart the integration server.

### **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration server by using the [administration](#page-358-1) REST API" on page 347

You can use the following REST API method to reset the service trace on an integration server and remove any previously-captured trace logs.

• For an independent integration server:

POST http://hostname:port/apiv2/reset-service-trace

For example, run the following curl command:

curl -X POST http://hostname:port/apiv2/reset-service-trace

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/reset-service-trace

For example, use the following curl command to reset service trace for integration server ACESERV1:

curl -X POST http://hostname:port/apiv2/servers/ACESERV1/reset-service-trace

<span id="page-364-0"></span>*Displaying service trace properties for an integration server by using the administration REST API* You can use the IBM App Connect Enterprise administration REST API to display service trace properties for an integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration server by using the [administration](#page-358-1) REST API" on page 347

# **Procedure**

You can use one of the following REST API methods to query the service trace properties of an integration server.

• For an independent integration server:

GET http://hostname:port/apiv2/trace/service-trace

For example, use the following curl command:

curl -X GET http://hostname:port/apiv2/trace/service-trace

A response similar to the following is returned:

```
{
 "hasChildren": false,
 "name": "service-trace",
 "type": "serviceTrace",
 "uri": "/apiv2/trace/service-trace",
 "properties": {
 "identifier": "service-trace",
 "name": "service-trace",
 "stopOn": "",
 "traceLevel": "debug",
 "traceMode": "safe",
 "traceSizeKb": 2048576,
 "type": "serviceTrace"
 },
 "descriptiveProperties": {},
 "active": {
 "stopOn": "",
```

```
 "traceLevel": "debug",
 "traceMode": "safe",
 "traceSizeKb": 2048576
 },
 "actions": {},
 "children": {},
 "links": []
```
• For an integration server that is managed by an integration node:

GET http://hostname:port/apiv2/servers/*integrationServerName*/trace/service-trace

For example, use the following curl command to get information on the current service trace settings for integration server ACESERV1:

curl -X GET http://hostname:port/apiv2/servers/ACESERV1/trace/service-trace

# <span id="page-365-0"></span>*Using user trace on an integration server by using the administration REST API*

You can use the IBM App Connect Enterprise administration REST API to start, stop, and reset user trace on an integration server, and to set, update, and display user trace properties.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration server by using the [administration](#page-358-1) REST API" on page 347

# **Procedure**

}

To configure user trace with the administration REST API, complete the following steps.

- "Setting user trace on an integration server by using the [administration](#page-365-1) REST API" on page 354
- "Updating user trace properties on an integration server by using the [administration](#page-366-0) REST API" on [page](#page-366-0) 355
- "Starting user trace on an integration server by using the [administration](#page-367-0) REST API" on page 356
- "Stopping user trace on an integration server by using the [administration](#page-368-0) REST API" on page 357
- "Resetting user trace on an integration server by using the [administration](#page-369-0) REST API" on page 358
- "Displaying user trace properties for an integration server by using the [administration](#page-369-1) REST API" on [page](#page-369-1) 358

<span id="page-365-1"></span>*Setting user trace on an integration server by using the administration REST API* You can use the IBM App Connect Enterprise administration REST API to set user trace on an integration server dynamically, without having to restart the integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration server by using the [administration](#page-358-1) REST API" on page 347

# **Procedure**

You can use the following REST API methods to set user trace on an integration server.

```
POST http://hostname:port/apiv2/trace/user-trace
```
For example, use the following curl command to enable the user trace at debug level with a trace size of 1GB:

```
curl -X POST http://hostname:port/apiv2/trace/user-trace -H 'accept:application/json' -H
 'content-type:application/json' 
-d "{"properties":{"traceLevel":"debug","traceMode":"safe","traceSizeKb":1048576}}"
```
• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/trace/user-trace

For example, use the following curl command to enable debug-level user trace for integration server ACESERV1, with a trace size of 1GB:

```
curl -X POST -H 'accept:application/json' -H 'content-type:application/json' http://
hostname:port/apiv2/servers/ACESERV1/trace/user-trace 
-d '{"properties": {"traceLevel": "debug", "traceMode": "safe","traceSizeKb": 1048576 }}'
```
You can control the granularity of the information captured in the user trace, by setting the **traceLevel** property to one of the following values:

- debug
- debugTree
- normal
- none

<span id="page-366-0"></span>*Updating user trace properties on an integration server by using the administration REST API* You can use the IBM App Connect Enterprise administration REST API to update and persist the user trace properties for an integration server dynamically, without having to restart the integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration server by using the [administration](#page-358-1) REST API" on page 347

# **About this task**

You can dynamically update user trace properties by using the PATCH verb in the administration REST API. Updates that are made by using the PATCH verb are persisted in the overrides subdirectory of the integration server's working directory, which means that the updates are not lost if the integration server is stopped.

You can use the following REST API method to update and persist the user trace properties of an integration server:

### **Procedure**

• For an independent integration server:

```
PATCH http://hostname:port/apiv2/trace/user-trace
```
For example, use the following curl command to enable a debug-level user trace with a trace size of 1GB:

```
curl -X PATCH -H 'accept:application/json' -H 'content-type:application/json' http://
hostname:port/apiv2/trace/user-trace
```

```
-d '{"properties": {"traceLevel": "debug", "traceMode": "safe","traceSizeKb": 1048576 }}'
```
• For an integration server that is managed by an integration node:

PATCH http://hostname:port/apiv2/servers/*integrationServerName*/trace/user-trace

For example, use the following curl command to enable a debug-level user trace for integration server ACESERV1, with a trace size of 1GB:

```
curl -X PATCH -H 'accept:application/json' -H 'content-type:application/json' http://
hostname:port/apiv2/servers/ACESERV1/trace/user-trace 
-d '{"properties": {"traceLevel": "debug", "traceMode": "safe","traceSizeKb": 1048576 }}'
```
The PATCH operation updates the **properties** section of the trace object. If the command is successful, an HTTP status code 204 is returned. You can see the updated values in the overrides subdirectory of the integration server's working directory.

<span id="page-367-0"></span>*Starting user trace on an integration server by using the administration REST API* You can use the IBM App Connect Enterprise administration REST API to start user trace at the required level.

### **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration server by using the [administration](#page-358-1) REST API" on page 347

# **About this task**

You can control the granularity of the information captured in the user trace, by setting the **traceLevel** property to one of the following values:

- debug
- debugTree
- normal
- none

You can use the following REST API methods to start user trace on an integration server at the specified debug level, without having to pass the body to the REST API:

- For an independent integration server:
	- To enable user trace at **debug** level:

POST http://hostname:port/apiv2/start-user-trace

For example:

curl -X POST http://hostname:port/apiv2/start-user-trace

– To enable user trace at **debugTree** level:

POST http://hostname:port/apiv2/start-user-debugtree-trace

For example:

curl -X POST http://hostname:port/apiv2/start-user-debugtree-trace

– To enable user trace at **normal** level:

POST http://hostname:port/apiv2/start-user-normal-trace

For example:

curl -X POST http://hostname:port/apiv2/start-user-normal-trace

• For an integration server that is managed by an integration node:

To enable user trace at **debug** level:

POST http://hostname:port/apiv2/servers/*integrationServerName*/start-user-trace

For example, use the following curl command to enable debug-level user trace for integration server ACESERV1:

curl -X POST http://hostname:port/apiv2/servers/ACESERV1/start-user-trace

You can also start the user trace at different trace levels, as shown in the following examples:

POST http://hostname:port/apiv2/servers/*integrationServerName*/start-user-debugtree-trace

POST http://hostname:port /apiv2/servers/*integrationServerName*/start-user-normal-trace

<span id="page-368-0"></span>*Stopping user trace on an integration server by using the administration REST API* You can use the IBM App Connect Enterprise administration REST API to stop user trace on an integration server dynamically, without having to restart the integration server.

#### **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration server by using the [administration](#page-358-1) REST API" on page 347

#### **Procedure**

You can use the following REST API method to stop user trace (for any trace level) on an integration server.

POST http://hostname:port/apiv2/stop-user-trace

For example, run the following curl command:

curl -X POST http://hostname:port/apiv2/stop-user-trace

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/stop-user-trace

For example, run the following curl command to stop user trace for integration server ACESERV1:

curl -X POST http://hostname:port/apiv2/servers/ACESERV1/stop-user-trace

<span id="page-369-0"></span>*Resetting user trace on an integration server by using the administration REST API* You can use the IBM App Connect Enterprise administration REST API to reset user trace properties for an integration server dynamically, without having to restart the integration server.

#### **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration server by using the [administration](#page-358-1) REST API" on page 347

#### **Procedure**

You can use the following REST API method to reset the user trace on an integration server and remove any previously captured trace logs.

• For an independent integration server:

POST http://hostname:port/apiv2/reset-user-trace

For example, run the following curl command:

curl -X POST http://hostname:port/apiv2/reset-user-trace

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/reset-user-trace

For example, use the following curl command to reset user trace for integration server ACESERV1:

curl -X POST http://hostname:port/apiv2/servers/ACESERV1/reset-user-trace

<span id="page-369-1"></span>*Displaying user trace properties for an integration server by using the administration REST API* You can use the IBM App Connect Enterprise administration REST API to display user trace properties for an integration server.

#### **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration server by using the [administration](#page-358-1) REST API" on page 347

#### **Procedure**

You can use one of the following REST API methods to query the user trace properties of an integration server.

GET http://hostname:port/apiv2/trace/user-trace

For example, use the following curl command:

curl -X GET http://hostname:port/apiv2/trace/user-trace

A response similar to the following is returned:

```
{
 "hasChildren": false,
 "name": "user-trace",
 "type": "userTrace",
 "uri": "/apiv2/trace/user-trace",
 "properties": {
 "name": "",
 "traceLevel": "none",
 "traceMode": "safe",
 "traceSizeKb": 1048576,
 "type": ""
 },
 "descriptiveProperties": {},
 "active": {
 "traceLevel": "none",
 "traceMode": "safe",
 "traceSizeKb": 1048576
 },
 "actions": {},
 "children": {},
 "links": []
}
```
• For an integration server that is managed by an integration node:

GET http://hostname:port/apiv2/servers/*integrationServerName*/trace/user-trace

For example, use the following curl command to get user trace details for integration server ACESERV1:

curl -X GET http://hostname:port/apiv2/servers/ACESERV1/trace/user-trace

A response similar to the following is returned:

```
{
 "hasChildren": false,
 "name": "user-trace",
 "type": "userTrace",
 "uri": "/apiv2/servers/ACESERV1/trace/user-trace",
 "properties": {
 "name": "",
 "traceLevel": "none",
 "traceMode": "safe",
 "traceSizeKb": 1048576,
 "type": ""
 },
 "descriptiveProperties": {},
 "active": {
 "traceLevel": "none",
 "traceMode": "safe",
 "traceSizeKb": 1048576
 },
 "actions": {},
 "children": {},
 "links": []
}
```
# <span id="page-371-0"></span>*Using Trace nodes on an integration server by using the administration REST API*

You can use the IBM App Connect Enterprise administration REST API to enable and disable Trace nodes and to display the Trace node properties of an integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration server by using the [administration](#page-358-1) REST API" on page 347

### **Procedure**

The following topics contain information about enabling, disabling, and displaying properties for Trace nodes.

- "Enabling and disabling Trace nodes on an integration server by using the [administration](#page-371-1) REST API" on [page](#page-371-1) 360
- "Displaying Trace node properties on an integration server by using the [administration](#page-372-0) REST API" on [page](#page-372-0) 361

<span id="page-371-1"></span>*Enabling and disabling Trace nodes on an integration server by using the administration REST API* You can use the IBM App Connect Enterprise administration REST API to enable or disable Trace nodes on an integration server, without having to restart the integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration server by using the [administration](#page-358-1) REST API" on page 347

# **Procedure**

You can use the following REST API methods to set service trace on an integration server.

• For an independent integration server:

POST http://hostname:port/apiv2/trace/trace-nodes

For example, use the following curl command to disable Trace nodes on the integration server:

```
curl -X POST -H 'accept:application/json' -H 'content-type:application/json' http://
hostname:port/apiv2/trace/trace-nodes 
-d '{ "properties": {"enabled": false } }'
```
• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/trace/trace-nodes

For example, use the following curl command to disable Trace nodes in integration server ACESERV1:

```
curl -X POST -H 'accept:application/json' -H 'content-type:application/json' http://
hostname:port/apiv2/servers/ACESERV1/trace/trace-nodes 
-d '{ "properties": {"enabled": false } }'
```
The POST operation updates the **Active** section of the traceNode object. If the command is successful, an HTTP status code 200 is returned.

You can persist the Trace node options by using the PATCH API:

PATCH http://hostname:port /apiv2/trace/trace-nodes

For example, use the following curl command to disable Trace nodes and persist the setting in the integration server's server.conf.yaml configuration file:

curl -X PATCH -H 'accept:application/json' -H 'content-type:application/json' http:// hostname:port/apiv2/trace/trace-nodes -d '{ "properties": {"enabled": false } }'

• For an integration server that is managed by an integration node:

PATCH http://hostname:port /apiv2/servers/*integrationServerName*/trace/trace-nodes

For example, use the following curl command to disable Trace nodes in integration server ACESERV1 and persist the setting in the server.conf.yaml file:

```
curl -X PATCH -H 'accept:application/json' -H 'content-type:application/json' http://
hostname:port/apiv2/servers/ACESERV1/trace/trace-nodes 
-d '{ "properties": {"enabled": false } }'
```
The PATCH operation updates the **properties** section of the traceNode object. If the command is successful, an HTTP status code 204 is returned. You can see the updated values in the overrides subdirectory of the integration server's working directory.

<span id="page-372-0"></span>*Displaying Trace node properties on an integration server by using the administration REST API* You can use the IBM App Connect Enterprise administration REST API to display the Trace node properties of an integration server.

#### **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration server by using the [administration](#page-358-1) REST API" on page 347

#### **Procedure**

You can use the following REST API method to view the Trace node properties of an integration server.

• For an independent integration server:

GET http://hostname:port/apiv2/trace/trace-nodes

For example, use the following curl command:

curl -X GET http://hostname:port/apiv2/trace/trace-nodes

A response similar to the following is returned:

```
{
 "hasChildren": false,
 "name": "trace-nodes",
 "type": "traceNodes",
 "uri": "/apiv2/trace/trace-nodes",
 "properties": {
 "enabled": true,
 "identifier": "user-trace",
 "name": "user-trace",
 "type": "userTrace"
 },
 "descriptiveProperties": {},
 "active": {
 "enabled": true
 },
 "actions": {},
 "children": {},
```

```
 "links": []
```
}

• For an integration server that is managed by an integration node:

GET http://hostname:port/apiv2/servers/*integrationServerName*/trace/trace-nodes

For example, use the following curl command to get user trace details of integration server ACESERV1:

```
curl -X GET http://hostname:port/apiv2/servers/ACESERV1/trace/trace-nodes
```
A response similar to the following is returned:

```
{
 "hasChildren": false,
 "name": "trace-nodes",
 "type": "traceNodes",
 "uri": "/apiv2/servers/ACESERV1/trace/trace-nodes",
 "properties": {
 "enabled": false,
 "identifier": "user-trace",
 "name": "user-trace",
 "type": "userTrace"
 },
 "descriptiveProperties": {},
 "active": {
 "enabled": true
 },
 "actions": {},
 "children": {},
 "links": []
}
```
# <span id="page-373-0"></span>*Displaying trace properties on an integration server by using the administration REST API*

You can use the IBM App Connect Enterprise administration REST API to display trace properties for an integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using trace on an integration server by using the [administration](#page-358-1) REST API" on page 347

# **Procedure**

Use one of the following REST API methods to query the trace properties of an integration server.

• For an independent integration server:

GET http://hostname:port/apiv2/trace

For example, use the following curl command:

curl -X GET http://hostname:port/apiv2/trace

A response similar to the following is returned:

```
{
 "hasChildren": true,
 "name": "trace",
 "type": "trace",
 "uri": "/apiv2/trace",
 "properties": {
 "name": "",
 "type": ""
 },
 "descriptiveProperties": {},
```

```
 "active": {},
 "actions": {},
 "children": {
 "userTrace": {
 "hasChildren": false,
 "name": "user-trace",
 "type": "userTrace",
 "uri": "/apiv2/trace/user-trace"
 },
 "serviceTrace": {
 "hasChildren": false,
 "name": "service-trace",
 "type": "serviceTrace",
 "uri": "/apiv2/trace/service-trace"
 },
 "traceNodes": {
 "hasChildren": false,
 "name": "trace-nodes",
 "type": "traceNodes",
 "uri": "/apiv2/trace/trace-nodes"
 }
 },
 "links": []
```
• For an integration server that is managed by an integration node:

```
GET http://hostname:port/apiv2/servers/integrationServerName/trace
```
For example, use the following curl command to query the trace properties of integration server ACESERV1:

curl -X GET http://hostname:port/apiv2/servers/ACESERV1/trace

A response similar to the following is returned:

}

```
{
 "hasChildren": true,
 "name": "trace",
 "type": "trace",
 "uri": "/apiv2/servers/ACESERV1/trace",
 "properties": {
 "name": "",
 "type": ""
 },
 "descriptiveProperties": {},
 "active": {},
 "actions": {},
 "children": {
 "userTrace": {
 "hasChildren": false,
 "name": "user-trace",
 "type": "userTrace",
 "uri": "/apiv2/servers/ACESERV1/trace/user-trace"
 },
 "serviceTrace": {
 "hasChildren": false,
 "name": "service-trace",
 "type": "serviceTrace",
 "uri": "/apiv2/servers/ACESERV1/trace/service-trace"
 },
 "traceNodes": {
 "hasChildren": false,
 "name": "trace-nodes",
 "type": "traceNodes",
 "uri": "/apiv2/servers/ACESERV1/trace/trace-nodes"
 }
 },
 "links": []
}
```
# <span id="page-375-0"></span>**Monitoring by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to administer the monitoring of applications, message flows, and integration solutions that have been developed by using the REST API or integration services.

# **About this task**

You can use the administration REST API to start and stop monitoring, and to extract, attach, and detach monitoring profiles.

The REST API classes and methods are described in the App Connect Enterprise REST API V2 specification, which you can view in a browser, on GitHub, or in the documentation that is provided as part of your App Connect Enterprise installation. For more information on how to access this information, see "Managing resources by using the [administration](#page-345-0) REST API" on page 334.

# <span id="page-375-1"></span>**Activating monitoring by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to activate the monitoring of applications, message flows, and integration solutions that have been developed by using the REST API or integration services.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Monitoring by using the [administration](#page-375-0) REST API" on page 364

# **About this task**

This topic describes:

- "Activating monitoring on an [application"](#page-376-0) on page 365
- "Activating [monitoring](#page-377-0) on a REST API integration solution" on page 366
- "Activating [monitoring](#page-378-0) on an integration services integration solution " on page 367
- "Activating [monitoring](#page-379-0) on all integration solutions" on page 368

The examples in this topic are based on the following resources:

- An application: MonitoringApp
- Message flows packaged with the application: MonitoringAppFlow1 and MonitoringAppFlow2
- A library associated with the application: Monitoring Lib
- A message flow in the library: MonitoringLibFlow

as shown in this example **Integration Explorer** pane excerpt:

- -
	-
	- -
- -

# <span id="page-376-0"></span>*Activating monitoring on an application*

# **About this task**

You can activate monitoring on an application and the message flows that are packaged in it, or you can activate monitoring on a single message flow:

# **Procedure**

• Activate monitoring on an application and its message flows:

a) For an independent integration server:

POST http://hostname:port/apiv2/applications/*applicationName*/start-monitoring

For example, to activate monitoring on the application MonitoringApp, use the following curl command:

curl -X POST http://hostname:port/apiv2/applications/MonitoringApp/start-monitoring

b) For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
applications/applicationName/start-monitoring
```
For example, to activate monitoring on the application MonitoringApp on integration server ACESERV1, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/MonitoringApp/start-
monitoring
```
If the command is successful, an HTTP status code 200 is returned.

- Activate monitoring on a single message flow:
	- a) For an independent integration server:

POST http://hostname:port/apiv2/applications/*applicationName*/messageflows/*messageflowName*/ start-monitoring

For example, to activate monitoring on the message flow MonitoringAppFlow1, use the following curl command:

curl -X POST http://hostname:port/apiv2/applications/MonitoringApp/messageflows/ MonitoringAppFlow1/start-monitoring

If the message flow is in a library:

```
POST http://hostname:port/apiv2/applications/applicationName/libraries/libraryName/
messageflows/messageflowName/start-monitoring
```
For example, to activate monitoring on the message flow MonitoringLibFlow, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/applications/MonitoringApp/libraries/
MonitoringLib/messageflows/MonitoringLibFlow/start-monitoring
```
b) For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/ applications/*applicationName*/messageflows/*messageflowName*/start-monitoring

For example, to activate monitoring on the message flow MonitoringAppFlow1 that is deployed on integration server ACESERV1, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/MonitoringApp/
messageflows/MonitoringAppFlow1/start-monitoring
```
If the message flow is in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
applications/applicationName/libraries/libraryName/messageflows/messageflowName/start-
monitoring
```
For example, to activate monitoring on the message flow MonitoringLibFlow that is deployed on integration server ACESERV1, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/MonitoringApp/
libraries/MonitoringLib/messageflows/MonitoringLibFlow/start-monitoring
```
If the command is successful, an HTTP status code 200 is returned.

#### **What to do next**

You can use the **mqsireportflowmonitoring** command to verify the monitoring status of the application and message flows.

#### <span id="page-377-0"></span>*Activating monitoring on a REST API integration solution*

#### **About this task**

You can activate monitoring on an integration solution, including the message that are packaged in it, that has been developed by using a REST API or you can activate monitoring on a single message flow in such an integration solution:

- Activate monitoring on a REST API integration solution and its message flows:
	- a) For an independent integration server:

POST http://hostname:port/apiv2/rest-apis/*rest-apiName*/start-monitoring

b) For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/rest-apis/rest-apiName/
start-monitoring
```
If the command is successful, an HTTP status code 200 is returned.

- Activate monitoring on a single message flow:
	- a) For an independent integration server:

```
POST http://hostname:port/apiv2/rest-apis/rest-apiName/messageflows/messageflowName/start-
monitoring
```
If the message flow is in a library:

POST http://hostname:port/apiv2/rest-apis/*rest-apiName*/libraries/*libraryName*/ messageflows/*messageflowName*/start-monitoring

b) For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/rest-apis/rest-apiName/
messageflows/messageflowName/start-monitoring
```
If the message flow is in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/rest-apis/rest-apiName/
libraries/libraryName/messageflows/messageflowName/start-monitoring
```
If the command is successful, an HTTP status code 200 is returned.

#### **What to do next**

You can use the **mqsireportflowmonitoring** command to verify the monitoring status of the application and message flows.

### <span id="page-378-0"></span>*Activating monitoring on an integration services integration solution*

#### **About this task**

You can activate monitoring on an integration solution, including the message that are packaged in it, that has been developed by using integration services or you can activate monitoring on a single message flow in such an integration solution:

# **Procedure**

- Activate monitoring on an integration services integration solution and its message flows:
	- a) For an independent integration server:

POST http://hostname:port/apiv2/services/*integrationServiceName*/start-monitoring

b) For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
services/integrationServiceName/start-monitoring
```
If the command is successful, an HTTP status code 200 is returned.

- Activate monitoring on a single message flow:
	- a) For an independent integration server:

```
POST http://hostname:port/apiv2/services/intergrationServiceName/
messageflows/messageflowName/start-monitoring
```
If the message flow is in a library:

```
POST http://hostname:port/apiv2/services/intergrationServiceName/libraries/libraryName/
messageflows/messageflowName/start-monitoring
```
b) For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
services/intergationServiceName/messageflows/messageflowName/start-monitoring
```
If the message flow is in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
services/intergationServiceName/libraries/libraryName/messageflows/messageflowName/start-
monitoring
```
If the command is successful, an HTTP status code 200 is returned.

#### **What to do next**

You can use the **mqsireportflowmonitoring** command to verify the monitoring status of the integration solution and message flows.

#### <span id="page-379-0"></span>*Activating monitoring on all integration solutions*

#### **About this task**

You can use a single command in the administration REST API to activate monitoring on all integration solutions and message flows that have been developed in applications, including those that have been developed by using a REST API or integrations services, and all those in libraries.

#### **Procedure**

• Activate monitoring on all integration solutions and their message flows:

a) For an independent integration server:

POST http://hostname:port/apiv2/monitoring/flow-monitoring/start-monitoring

b) For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2 servers/*integrationServerName*/monitoring/flow-monitoring/ start-monitoring

If the command is successful, an HTTP status code 200 is returned.

#### **What to do next**

You can use the **mqsireportflowmonitoring** command to verify the monitoring status of the integration solutions and message flows.

# **Deactivating monitoring by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to deactivate the monitoring of applications, message flows, and integration solutions that have been developed by using the REST API or integration services.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Monitoring by using the [administration](#page-375-0) REST API" on page 364

# **About this task**

This topic describes:

- ["Deactivating](#page-380-0) monitoring on an application" on page 369
- ["Deactivating](#page-382-0) monitoring on a REST API integration solution" on page 371
- ["Deactivating](#page-383-0) monitoring on an integration services integration solution " on page 372
- ["Deactivating](#page-384-0) monitoring on all integration solutions" on page 373

The examples in this topic are based on the following resources:

- An application: MonitoringApp
- Message flows packaged with the application: MonitoringAppFlow1 and MonitoringAppFlow2
- A library associated with the application: Monitoring Lib
- A message flow in the library: MonitoringLibFlow
- as shown in this example **Integration Explorer** pane excerpt:
	- -
		-
		-

- -

# <span id="page-380-0"></span>*Deactivating monitoring on an application*

# **About this task**

You can deactivate monitoring on an application and the message flows that are packaged in it, or you can deactivate monitoring on a single message flow:

- Deactivate monitoring on an application and its message flows:
	- a) For an independent integration server:

POST http://hostname:port/apiv2/applications/*applicationName*/stop-monitoring

For example, to deactivate monitoring on the application MonitoringApp, use the following curl command:

curl -X POST http://hostname:port/apiv2/applications/MonitoringApp/stop-monitoring

b) For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
applications/applicationName/stop-monitoring
```
For example, to deactivate monitoring on the application MonitoringApp on integration server ACESERV1 , use the following curl command:

```
curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/MonitoringApp/stop-
monitoring
```
If the command is successful, an HTTP status code 200 is returned.

- Deactivate monitoring on a single message flow:
	- a) For an independent integration server:

POST http://hostname:port/apiv2/applications/*applicationName*/messageflows/*messageflowName*/ stop-monitoring

For example, to deactivate monitoring on the message flow MonitoringAppFlow1, use the following curl command:

curl -X POST http://hostname:port/apiv2/applications/MonitoringApp/messageflows/ MonitoringAppFlow1/stop-monitoring

If the message flow is in a library:

POST http://hostname:port/apiv2/applications/*applicationName*/libraries/*libraryName*/ messageflows/*messageflowName*/stop-monitoring

For example, to deactivate monitoring on the message flow MonitoringLibFlow, use the following curl command:

curl -X POST http://hostname:port/apiv2/applications/MonitoringApp/libraries/ MonitoringLib/messageflows/MonitoringLibFlow/stop-monitoring

b) For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/ applications/*applicationName*/messageflows/*messageflowName*/stop-monitoring

For example, to deactivate monitoring on the message flow MonitoringAppFlow1 that is deployed on integration server ACESERV1, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/MonitoringApp/
messageflows/MonitoringAppFlow1/stop-monitoring
```
If the message flow is in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
applications/applicationName/libraries/libraryName/messageflows/messageflowName/stop-
monitoring
```
For example, to deactivate monitoring on a message flow called MonitoringLibFlow on integration server ACESERV1, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/MonitoringApp/
libraries/MonitoringLib/messageflows/MonitoringLibFlow/stop-monitoring
```
If the command is successful, an HTTP status code 200 is returned.

#### **What to do next**

You can use the **mqsireportflowmonitoring** command to verify the monitoring status of the application and message flows.

#### <span id="page-382-0"></span>*Deactivating monitoring on a REST API integration solution*

#### **About this task**

You can deactivate monitoring on an integration solution, including the message that are packaged in it, that has been developed by using a REST API or you can deactivate monitoring on a single message flow in such an integration solution:

- Deactivate monitoring on a REST API integration solution and its message flows:
	- a) For an independent integration server:

POST http://hostname:port/apiv2/rest-apis/*rest-apiName*/stop-monitoring

b) For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/rest-apis/rest-apiName/stop-
monitoring
```
If the command is successful, an HTTP status code 200 is returned.

- Deactivate monitoring on a single message flow:
	- a) For an independent integration server:

POST http://hostname:port/apiv2/rest-apis/*rest-apiName*/messageflows/*messageflowName*/stopmonitoring

If the message flow is in a library:

POST http://hostname:port/apiv2/rest-apis/*rest-apiName*/libraries/*libraryName*/ messageflows/*messageflowName*/stop-monitoring

b) For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/rest-apis/*rest-apiName*/ messageflows/*messageflowName*/stop-monitoring

If the message flow is in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/rest-apis/rest-apiName/
libraries/libraryName/messageflows/messageflowName/stop-monitoring
```
If the command is successful, an HTTP status code 200 is returned.

#### **What to do next**

You can use the **mqsireportflowmonitoring** command to verify the monitoring status of the application and message flows.

### <span id="page-383-0"></span>*Deactivating monitoring on an integration services integration solution*

#### **About this task**

You can use deactivate monitoring on an integration solution, including the message that are packaged in it, that has been developed by using integration services or you can deactivate monitoring on a single message flow in such an integration solution:

# **Procedure**

- Deactivate monitoring on an integration services integration solution and its message flows:
	- a) For an independent integration server:

POST http://hostname:port/apiv2/services/*integrationServiceName*/stop-monitoring

b) For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
services/integrationServiceName/stop-monitoring
```
If the command is successful, an HTTP status code 200 is returned.

- Deactivate monitoring on a single message flow:
	- a) For an independent integration server:

```
POST http://hostname:port/apiv2/services/intergrationServiceName/
messageflows/messageflowName/stop-monitoring
```
If the message flow is in a library:

```
POST http://hostname:port/apiv2/services/intergrationServiceName/libraries/libraryName/
messageflows/messageflowName/stop-monitoring
```
b) For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
services/intergationServiceName/messageflows/messageflowName/stop-monitoring
```
If the message flow is in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
services/intergationServiceName/libraries/libraryName/messageflows/messageflowName/stop-
monitoring
```
If the command is successful, an HTTP status code 200 is returned.

### **What to do next**

You can use the **mqsireportflowmonitoring** command to verify the monitoring status of the integration solution and message flows.

#### <span id="page-384-0"></span>*Deactivating monitoring on all integration solutions*

# **About this task**

You can use a single command in the administration REST API to deactivate monitoring on all integration solutions and message flows that have been developed in applications, including those that have been developed by using a REST API or integrations services, and all those in libraries.

# **Procedure**

- Deactivate monitoring on all integration solutions and their message flows:
	- a) For an independent integration server:

POST http://hostname:port/apiv2/monitoring/flow-monitoring/stop-monitoring

b) For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2 servers/*integrationServerName*/monitoring/flow-monitoring/ stop-monitoring

If the command is successful, an HTTP status code 200 is returned.

#### **What to do next**

You can use the **mqsireportflowmonitoring** command to verify the monitoring status of the integration solutions and message flows.

# <span id="page-385-1"></span>**Extracting a monitoring profile by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to extract monitoring profiles of message flows that are running in applications and in integration solutions that have been developed by using the REST API or integration services.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Monitoring by using the [administration](#page-375-0) REST API" on page 364

# **About this task**

This topic describes the following scenarios.

- "Extracting the monitoring profile of a message flow in an [application](#page-385-0) " on page 374
- ["Extracting](#page-388-0) the monitoring profile of a message flow in a REST API integration solution" on page 377
- ["Extracting](#page-388-1) the monitoring profile of a message flow in an integration services integration solution" on [page](#page-388-1) 377

The examples in this topic are based on the following resources:

- An application: MonitoringApp
- Message flows packaged with the application: MonitoringAppFlow1 and MonitoringAppFlow2
- A library associated with the application: Monitoring Lib
- A message flow in the library: MonitoringLibFlow
- as shown in this example **Integration Explorer** pane excerpt:
	- -
		-
		- -
		- -

# <span id="page-385-0"></span>*Extracting the monitoring profile of a message flow in an application*

# **Procedure**

You can extract the monitoring profile of a message flow in an application.

POST http://hostname:port/apiv2/applications/*applicationName*/messageflows/*messageflowName*/ extract-monitoring-profile

For example, to extract the monitoring profile of the message flow MonitoringAppFlow1, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/applications/MonitoringApp/messageflows/
MonitoringAppFlow1/extract-monitoring-profile
```
A response similar to the following is returned:

```
{
 "MonitoringProfile": {
 "HTTP Input.transaction.Start": {
 "bitstreamData": [
 {
 "Content": "none",
 "Encoding": "none"
 }
 ],
 "eventFilter": [
 {
 "Text": "true()",
 "isXPath": true
 }
 ],
 "eventName": [
 {
 "Text": "HTTP Input.TransactionStart",
 "isXPath": false
 }
 ],
 "eventType": "Transaction start"
 }
 }
}
```
If the message flow is in a library:

```
POST http://hostname:port/apiv2/applications/applicationName/libraries/libraryName/
messageflows/messageflowName/extract-monitoring-profile
```
For example, to extract the monitoring profile of the message flow MonitoringLibFlow, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/applications/MonitoringApp/libraries/MonitoringLib/
messageflows/MonitoringLibFlow/extract-monitoring-profile
```
A response similar to the following is returned:

```
{
 "MonitoringProfile": {
 "HTTP Input.transaction.Start": {
 "bitstreamData": [
 {
 "Content": "none",
 "Encoding": "none"
 }
 ],
 "eventFilter": [
 {
 "Text": "true()",
 "isXPath": true
 }
 ],
 "eventName": [
 {
 "Text": "HTTP Input.TransactionStart",
 "isXPath": false
 }
 ],
 "eventType": "Transaction start"
```

```
 },
 "HTTP Input.transaction.End": {
 "bitstreamData": [
 {
 "Content": "none",
 "Encoding": "none"
 }
 ],
 "eventFilter": [
 {
 "Text": "true()",
 "isXPath": true
 }
 ],
 "eventName": [
 {
 "Text": "HTTP Input.TransactionEnd",
 "isXPath": false
 }
 ],
 "eventType": "Transaction end"
 },
 "HTTP Reply.terminal.in": {
 "bitstreamData": [
 {
 "Content": "none",
 "Encoding": "none"
 }
 ],
 "eventFilter": [
 {
 "Text": "true()",
 "isXPath": true
 }
 ],
 "eventName": [
 {
 "Text": "HTTP Reply.InTerminal",
 "isXPath": false
 }
 ],
 "eventType": "In terminal"
 }
 }
```
• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/applications/*applicationName*/ messageflows/*messageflowName*/extract-monitoring-profile

For example, to extract the monitoring profile of the message flow MonitoringAppFlow1 that is deployed on integration server ACESERV1, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/MonitoringApp/
messageflows/MonitoringAppFlow1/extract-monitoring-profile
```
If the message flow is in a library:

}

POST http://hostname:port/apiv2/servers/*integrationServerName*/applications/*applicationName*/ libraries/*libraryName*/messageflows/*messageflowName*/extract-monitoring-profile

For example, to extract the monitoring profile of the message flow MonitoringLibFlow that is deployed on integration server ACESERV1, use the following curl command:

curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/MonitoringApp/ libraries/MonitoringLib/messageflows/MonitoringLibFlow/extract-monitoring-profile

If the command is successful, an HTTP status code 200 is returned.

# <span id="page-388-0"></span>*Extracting the monitoring profile of a message flow in a REST API integration solution*

### **Procedure**

You can extract the monitoring profile of a message flow in a REST API integration solution.

• For an independent integration server:

POST http://hostname:port/apiv2/rest-apis/*rest-apiName*/messageflows/*messageflowName*/extractmonitoring-profile

If the message flow is in a library:

POST http://hostname:port/apiv2/rest-apis/*rest-apiName*/libraries/*libraryName*/ messageflows/*messageflowName*/extract-monitoring-profile

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/rest-apis/*rest-apiName*/ messageflows/*messageflowName*/extract-monitoring-profile

If the message flow is in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/rest-apis/rest-apiName/
libraries/libraryName/messageflows/messageflowName/extract-monitoring-profile
```
If the command is successful, an HTTP status code 200 is returned.

# <span id="page-388-1"></span>*Extracting the monitoring profile of a message flow in an integration services integration solution*

#### **Procedure**

You can extract the monitoring profile of a message flow in an integration services integration solution.

• For an independent integration server:

```
POST http://hostname:port/apiv2/services/integrationServiceName/messageflows/messageflowName/
extract-monitoring-profile
```
If the message flow is in a library:

POST http://hostname:port/apiv2/services/*integrationServiceName*/libraries/*libraryName*/ messageflows/*messageflowName*/extract-monitoring-profile

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/ services/*integrationServiceName*/messageflows/*messageflowName*/extract-monitoring-profile

If the message flow is in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
services/integrationServiceName/libraries/libraryName/messageflows/messageflowName/extract-
monitoring-profile
```
If the command is successful, an HTTP status code 200 is returned.

# <span id="page-389-1"></span>**Attaching a monitoring profile by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to attach a monitoring profile to an application and the message flows that are packaged with it. You can also attach a monitoring profile to an individual message flow that is deployed in an application or static library.

# **Before you begin**

Read the following topics:

- ["Monitoring](#page-2783-1) basics" on page 2772
- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Monitoring by using the [administration](#page-375-0) REST API" on page 364

Follow the instructions in "Creating a [monitoring](#page-2804-0) profile" on page 2793 to learn how to create a monitoring profile.

After you have created the monitoring profile, save it in a policy project and deploy the policy project in either an independent BAR file or in the same BAR file as an associated application or message flow. Attach the monitoring profile to an application or message flow. You can then activate monitoring by using the administration REST API as described in "Activating monitoring by using the [administration](#page-375-1) REST API" on [page](#page-375-1) 364.

# **About this task**

This topic describes:

- "Attaching a monitoring profile to an [application"](#page-389-0) on page 378
- "Attaching a [monitoring](#page-392-0) profile to a REST API integration solution" on page 381
- "Attaching a [monitoring](#page-392-1) profile to an integration services integration solution " on page 381

The examples in this topic are based on the following resources:

- An application: MonitoringApp
- Message flows packaged with the application: MonitoringAppFlow1 and MonitoringAppFlow2
- A library associated with the application: Monitoring Lib
- A message flow in the library: MonitoringLibFlow
- A policy project: MonitoringPolicyProject
- A monitoring profile in the policy project: MyMonitoringProfile

as shown in this example **Integration Explorer** pane excerpt:

- -
	-
	-

- -

# <span id="page-389-0"></span>*Attaching a monitoring profile to an application*

# **About this task**

You can attach a monitoring profile to an application and it message flows, or you can attach a monitoring profile to a single message flow:

- Attach a monitoring profile to an application and its message flows:
	- a) For an independent integration server:

POST http://hostname:port/apiv2/applications/*applicationName*/attach-monitoring-profile

For example, to attach the monitoring profile MyMonitoringProfile to the application MonitoringApp, use the following curl command:

curl -X POST "http://hostname:port/apiv2/applications/MonitoringApp/attach-monitoringprofile?profile=MyMonitoringProfile&project=MonitoringPolicyProject"

b) For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/ applications/*applicationName*/attach-monitoring-profile

For example, to attach the monitoring profile MyMonitoringProfile to the application MonitoringApp on integration server ACESERV1, use the following curl command:

curl -X POST "http://hostname:port/apiv2/servers/ACESERV1/applications/MonitoringApp/ attach-monitoring-profile?profile=MyMonitoringProfile&project=MonitoringPolicyProject"

If the command is successful, an HTTP status code 200 is returned.

• Attach a monitoring profile to a single message flow:

a) For an independent integration server:

POST http://hostname:port/apiv2/applications/*applicationName*/messageflows/*messageflowName*/ attach-monitoring-profile

For example, to attach the monitoring profile MyMonitoringProfile to the message flow MonitoringAppFlow1, use the following curl command:

```
curl -X POST "http://hostname:port/apiv2/applications/MonitoringApp/
messageflows/MonitoringAppFlow1/attach-monitoring-profile?
profile=MyMonitoringProfile&project=MonitoringPolicyProject"
```
If the message flow is in a library:

```
POST http://hostname:port/apiv2/applications/applicationName/libraries/libraryName/
messageflows/messageflowName/attach-monitoring-profile
```
For example, to attach the monitoring profile MyMonitoringProfile to the message flow MonitoringLibFlow, use the following curl command:

curl -X POST "http://hostname:port/apiv2/applications/MonitoringApp/libraries/ MonitoringLib/messageflows/MonitoringLibFlow/attach-monitoring-profile? profile=MyMonitoringProfile&project=MonitoringPolicyProject"

b) For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/ applications/*applicationName*/messageflows/*messageflowName*/attach-monitoring-profile

For example, to attach the monitoring profile MyMonitoringProfile to the message flow MonitoringAppFlow1 on integration server ACESERV1, use the following curl command:

```
curl -X POST "http://hostname:port/apiv2/servers/ACESERV1/applications/
MonitoringApp/messageflows/MonitoringAppFlow1/attach-monitoring-profile?
profile=MyMonitoringProfile&project=MonitoringPolicyProject"
```
If the message flow is in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
applications/applicationName/libraries/libraryName/messageflows/messageflowName/attach-
monitoring-profile
```
For example, to attach the monitoring profile MyMonitoringProfile to the message flow MonitoringLibFlow on integration server ACESERV1, use the following curl command:

```
curl -X POST "http://hostname:port/apiv2/servers/ACESERV1/applications/
MonitoringApp/messageflows/MonitoringLibFlow/attach-monitoring-profile?
profile=MyMonitoringProfile&project=MonitoringPolicyProject"
```
If the command is successful, an HTTP status code 200 is returned.

#### **What to do next**

You can use the **mqsireportflowmonitoring** command to verify that the monitoring profile has been attached to the application or message flow.

# <span id="page-392-0"></span>*Attaching a monitoring profile to a REST API integration solution*

# **Procedure**

- Attach a monitoring profile to a REST API integration solution and its message flows:
	- a) For an independent integration server:

POST http://hostname:port/apiv2/rest-apis/*rest-apiName*/attach-monitoring-profile

b) For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/rest-apis/*rest-apiName*/ attach-monitoring-profile

If the command is successful, an HTTP status code 200 is returned.

- Attach a monitoring profile to a single message flow:
	- a) For an independent integration server:

```
POST http://hostname:port/apiv2/rest-apis/rest-apiName/messageflows/messageflowName/
attach-monitoring-profile
```
If the message flow is in a library:

POST http://hostname:port/apiv2/rest-apis/*rest-apiName*/libraries/*libraryName*/ messageflows/*messageflowName*/attach-monitoring-profile

b) For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/rest-apis/rest-apiName/
messageflows/messageflowName/attach-monitoring-profile
```
If the message flow is in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/rest-apis/rest-apiName/
libraries/libraryName/messageflows/messageflowName/attach-monitoring-profile
```
If the command is successful, an HTTP status code 200 is returned.

#### **What to do next**

You can use the **mqsireportflowmonitoring** command to verify that the monitoring profile has been attached to the application or message flow.

#### <span id="page-392-1"></span>*Attaching a monitoring profile to an integration services integration solution*

#### **Procedure**

- Attach a monitoring profile to an integration service integration solution and its message flows:
	- a) For an independent integration server:

POST http://hostname:port/apiv2/services/*integrationServiceName*/attach-monitoring-profile

b) For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/ services/*integrationServiceName*/attach-monitoring-profile

If the command is successful, an HTTP status code 200 is returned.

- Attach a monitoring profile to a single message flow:
	- a) For an independent integration server:

```
POST http://hostname:port/apiv2/services/intergrationServiceName/
messageflows/messageflowName/attach-monitoring-profile
```
If the message flow is in a library:

```
POST http://hostname:port/apiv2/services/integrationServiceName/libraries/libraryName/
messageflows/messageflowName/attach-monitoring-profile
```
b) For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
services/intergationServiceName/messageflows/messageflowName/attach-monitoring-profile
```
If the message flow is in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
services/integrationServiceName/libraries/libraryName/messageflows/messageflowName/attach-
monitoring-profile
```
If the command is successful, an HTTP status code 200 is returned.

# **What to do next**

You can use the **mqsireportflowmonitoring** command to verify that the monitoring profile has been attached to the application or message flow.

# **Detaching a monitoring profile by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to detach a monitoring profile from an application and the message flows that are packaged with it. You can also detach a monitoring profile from an individual message flow that is deployed in an application or static library.

# **Before you begin**

Read the following topics:

- ["Monitoring](#page-2783-1) basics" on page 2772
- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Monitoring by using the [administration](#page-375-0) REST API" on page 364

# **About this task**

This topic describes:

- "Detaching a monitoring profile from an [application"](#page-394-0) on page 383
- ["Detaching](#page-396-0) a monitoring profile from a REST API integration solution" on page 385
- ["Detaching](#page-396-1) a monitoring profile from an integration services integration solution " on page 385

The examples in this topic are based on the following resources:

- An application: MonitoringApp
- Message flows packaged with the application: MonitoringAppFlow1 and MonitoringAppFlow2
- A library associated with the application: Monitoring Lib
- A message flow in the library: MonitoringLibFlow

as shown in this example **Integration Explorer** pane excerpt:

- -
	-
	-
- -

# <span id="page-394-0"></span>*Detaching a monitoring profile from an application*

# **About this task**

You can detach a monitoring profile from an application or from a single message flow:

# **Procedure**

• Detach a monitoring profile from an application and its message flows:

a) For an independent integration server:

POST http://hostname:port/apiv2/applications/*applicationName*/detach-monitoring-profile

For example, to detach the monitoring profile from the application MonitoringApp, use the following curl command:

curl -X POST http://hostname:port/apiv2/applications/MonitoringApp/detach-monitoringprofile

b) For an integration server that is managed by an integration node:

POST http://hostname:port/servers/*integrationServerName*/apiv2/ applications/*applicationName*/detach-monitoring-profile

For example, to detach the monitoring profile from the application MonitoringApp on integration server ACESERV1, use the following curl command:

curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/MonitoringApp/ detach-monitoring-profile

If the command is successful, an HTTP status code 200 is returned.

- Detach a monitoring profile from a single message flow:
	- a) For an independent integration server:

```
 POST http://hostname:port/apiv2/applications/applicationName/
messageflows/messageflowName/detach-monitoring-profile
```
For example, to detach the monitoring profile from the message flow MonitoringAppFlow1, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/applications/MonitoringApp/messageflows/
MonitoringAppFlow1/detach-monitoring-profile
```
If the message flow is in a library:

```
POST http://hostname:port/apiv2/applications/applicationName/libraries/libraryName/
messageflows/messageflowName/detach-monitoring-profile
```
For example, to detach the monitoring profile from the message flow MonitoringLibFlow, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/applications/MonitoringApp/libraries/
MonitoringLib/messageflows/MonitoringLibFlow/detach-monitoring-profile
```
b) For an integration server that is managed by an integration node:

http://hostname:port/apiv2/servers/*integrationServerName*/applications/*applicationName*/ messageflows/*messageflowName*/detach-monitoring-profile

For example, to detach the monitoring profile from the message flow MonitoringAppFlow1 on integration server ACESERV1, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/MonitoringApp/
messageflows/MonitoringAppFlow1/detach-monitoring-profile
```
If the message flow is in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
applications/applicationName/libraries/libraryName/messageflows/messageflowName/detach-
monitoring-profile
```
For example, to detach the monitoring profile from the message flow MonitoringLibFlow on integration server ACESERV1, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/MonitoringApp/
libraries/MonitoringLib/messageflows/MonitoringLibFlow/detach-monitoring-profile
```
If the command is successful, an HTTP status code 200 is returned.

#### **What to do next**

You can use the **mqsireportflowmonitoring** command to verify that the monitoring profile has been detached from the application or message flow.

# <span id="page-396-0"></span>*Detaching a monitoring profile from a REST API integration solution*

# **Procedure**

- Detach a monitoring profile to a REST API integration solution and its message flows:
	- a) For an independent integration server:

POST http://hostname:port/apiv2/rest-apis/*rest-apiName*/detach-monitoring-profile

b) For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/rest-apis/*rest-apiName*/ detach-monitoring-profile

If the command is successful, an HTTP status code 200 is returned.

- Detach a monitoring profile from a single message flow:
	- a) For an independent integration server:

POST http://hostname:port/apiv2/rest-apis/*rest-apiName*/messageflows/*messageflowName*/ detach-monitoring-profile

If the message flow is in a library:

POST http://hostname:port/apiv2/rest-apis/*rest-apiName*/libraries/*libraryName*/ messageflows/*messageflowName*/detach-monitoring-profile

b) For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/rest-apis/rest-apiName/
messageflows/messageflowName/detach-monitoring-profile
```
If the message flow is in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/rest-apis/rest-apiName/
libraries/libraryName/messageflows/messageflowName/detach-monitoring-profile
```
If the command is successful, an HTTP status code 200 is returned.

#### **What to do next**

You can use the **mqsireportflowmonitoring** command to verify that the monitoring profile has been detached from the application or message flow.

#### <span id="page-396-1"></span>*Detaching a monitoring profile from an integration services integration solution*

### **Procedure**

- Detach a monitoring profile from an integration service integration solution and its message flows:
	- a) For an independent integration server:

POST http://hostname:port /apiv2/services/*integrationServiceName*/detach-monitoring-profile

b) For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/ services/*integrationServiceName*/detach-monitoring-profile

If the command is successful, an HTTP status code 200 is returned.

- Detach a monitoring profile from a single message flow:
	- a) For an independent integration server:

```
POST http://hostname:port/apiv2/services/intergrationServiceName/
messageflows/messageflowName/detach-monitoring-profile
```
If the message flow is in a library:

```
POST http://hostname:port/apiv2/services/intergrationServiceName/libraries/libraryName/
messageflows/messageflowName/detach-monitoring-profile
```
b) For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
services/intergationServiceName/messageflows/messageflowName/detach-monitoring-profile
```
If the message flow is in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
services/intergrationServiceName/libraries/libraryName/messageflows/messageflowName/
detach-monitoring-profile
```
If the command is successful, an HTTP status code 200 is returned.

### **What to do next**

You can use the **mqsireportflowmonitoring** command to verify that the monitoring profile has been detached from the application or message flow.

# **Displaying monitoring status by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to display the monitoring status for an integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Monitoring by using the [administration](#page-375-0) REST API" on page 364

#### **Procedure**

• For an independent integration server:

GET http://hostname:port/apiv2/monitoring/flow-monitoring

For example, run the following curl command:

curl -X GET http://localhost:port/apiv2/monitoring/flow-monitoring

```
{
 "hasChildren": false,
 "name": "flow-monitoring",
 "type": "flowMonitoring",
 "uri": "/apiv2/monitoring/flow-monitoring",
 "properties": {
 "eventFormat": "MonitoringEventV2",
 "name": "MessageFlow",
 "publicationOn": "active",
 "type": "MessageFlow",
 "useParserNameInPayload": false
 },
```

```
 "descriptiveProperties": {},
 "active": {
 "publicationOn": "active"
 },
 "actions": {
 "unavailable": {
 "start-monitoring": "/apiv2/monitoring/flow-monitoring/start-monitoring"
 },
 "available": {
 "stop-monitoring": "/apiv2/monitoring/flow-monitoring/stop-monitoring"
 }
 },
 "children": {},
 "links": []
}
```
• For an integration server that is managed by an integration node:

GET http://hostname:port/apiv2/servers/*integrationServerName*/monitoring/flow-monitoring

For example, to display the monitoring status for integration server ACESERV1, run the following command:

curl -X GET http://hostname:port/apiv2/servers/ACESERV1/monitoring/flow-monitoring

If the command is successful, an HTTP status code 200 and a response similar to the following are returned:

```
{
 "hasChildren": false,
 "name": "flow-monitoring",
 "type": "flowMonitoring",
 "uri": "/apiv2/servers/ACESERV1/monitoring/flow-monitoring",
 "properties": {
 "eventFormat": "MonitoringEventV2",
 "name": "MessageFlow",
 "publicationOn": "active",
 "type": "MessageFlow",
 "useParserNameInPayload": false
 },
 "descriptiveProperties": {},
 "active": {
 "publicationOn": "active"
 },
 "actions": {
 "unavailable": {
 "start-monitoring": "/apiv2/servers/ACESERV1/monitoring/flow-monitoring/start-
monitoring"
 },
 "available": {
 "stop-monitoring": "/apiv2/servers/ACESERV1/monitoring/flow-monitoring/stop-
monitoring"
 }
 },
 "children": {},
 "links": []
}
```
# **Updating monitoring status by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to update and persist the monitoring status for an integration server dynamically, without having to restart the integration server.

#### **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Monitoring by using the [administration](#page-375-0) REST API" on page 364

You can dynamically update monitoring status by using the PATCH verb in the administration REST API. Updates that are made by using the PATCH verb are persisted in the overrides subdirectory of the integration server's working directory, which means that the updates are not lost if the integration server is stopped.

You can use the following REST API method to update and persist the monitoring status of an integration server:

# **Procedure**

• For an independent integration server:

PATCH http://hostname:port/apiv2/monitoring/flow-monitoring

For example, to set monitoring status to inactive and persist this status, run the curl following command:

curl -X PATCH http://hostname:port/apiv2/monitoring/flow-monitoring -d {"properties": { "publicationOn": "active" }}

• For an integration server that is managed by an integration node:

PATCH http://hostname:port/apiv2/servers/*integrationServerName*/monitoring/flow-monitoring

For example, to set monitoring status to inactive and persist this status on integration server ACESERV1, run the following curl command:

```
curl -X PATCH http://hostname:port/apiv2/servers/ACESERV1/monitoring/flow-monitoring -d
 {"properties": { "publicationOn": "active" }}
```
The PATCH operation updates the **publicationOn** setting in the Monitoring object. If the command is successful, an HTTP status code 204 is returned. You can see the updated values in the overrides subdirectory of the integration server's working directory.

# <span id="page-399-0"></span>**Administering applications, REST APIs, and integration services by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to administer applications, REST APIS, and integration services that have been deployed to an integration server.

# **About this task**

Use the administration REST API to perform the following tasks:

- Display the applications, REST APIs, and integration services that are deployed in an integration server.
- Start applications, REST APIs, and integration services.
- Stop applications, REST APIs, and integration services.
- Tear down applications, REST APIs, and integration services.
- Delete applications, REST APIs, and integration services.

The REST API classes and methods are described in the App Connect Enterprise REST API V2 specification, which you can view in a browser, on GitHub, or in the documentation that is provided as part of your App Connect Enterprise installation. For more information on how to access this information, see "Managing resources by using the [administration](#page-345-0) REST API" on page 334.

# <span id="page-400-1"></span>**Displaying applications, REST APIs, and integration services by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to display the applications, REST APIs, and integration services that are deployed in an integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- ["Administering](#page-399-0) applications, REST APIs, and integration services by using the administration REST API" on [page](#page-399-0) 388

# **About this task**

This topic describes:

- "Displaying [applications](#page-400-0) in an integration server" on page 389
- ["Displaying](#page-402-0) REST APIs in an integration server" on page 391
- ["Displaying](#page-402-1) integration services in an integration server " on page 391

# <span id="page-400-0"></span>*Displaying applications in an integration server*

# **Procedure**

Display the applications.

• For an independent integration server:

GET http://hostname:port/apiv2/applications

For example, use the following curl command:

```
curl -X GET http://hostname:port/apiv2/applications
```
If the command is successful and there are applications deployed in the integration server, an HTTP status code 200 and a response similar to the following are returned. In this example, there are 2 applications deployed in the integration server: HTTPInputApplication and Transformation\_Map:

```
{
 "hasChildren": true,
 "name": "applications",
 "type": "applications",
 "uri": "/apiv2/ applications",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {},
 "children": [
 {
 "hasChildren": true,
 "name": "HTTPInputApplication",
 "type": "application",
 "uri": "/apiv2/applications/HTTPInputApplication"
 },
 {
 "hasChildren": true,
 "name": "Transformation_Map",
 "type": "application",
 "uri": "/apiv2/ applications/Transformation_Map"
 }
 ],
 "links": []
```
}

If the command is successful but there are no applications deployed in the integration server, an HTTP status code 200 and a response similar to the following are returned:

```
{
 "hasChildren": false,
 "name": "applications",
 "type": "applications",
 "uri": "/apiv2/applications",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {},
 "children": [],
 "links": []
}
```
Additionally, you can use the depth query parameter in the API call to obtain more information about the applications. For example, use the following curl command:

curl -X GET http://hostname:port/apiv2/applications?depth=2

For an example of the response that is returned for such an API call, see ["Display applications on an](#page-413-0) [independent](#page-413-0) integration server" on page 402.

• For an integration server that is managed by an integration node:

GET http://hostname:port/apiv2/servers/*integrationServerName*/applications

For example, to display the applications that are deployed on integration server ACESERV1, which is managed by an integration node, use the following curl command:

```
curl -X GET http://hostname:port/apiv2/servers/ACESERV1/applications
```
If the command is successful and there are applications deployed in the integration server, an HTTP status code 200 and a response similar to the following are returned. In this example, there are 2 applications deployed in the integration server: HTTPInputApplication and Transformation\_Map:

```
{
 "hasChildren": true,
 "name": "applications",
 "type": "applications",
 "uri": "/apiv2/servers/ACESERV1/applications",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {},
 "children": [
 {
 "hasChildren": true,
 "name": "HTTPInputApplication",
 "type": "application",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication"
 },
 {
 "hasChildren": true,
 "name": "Transformation_Map",
 "type": "application",
 "uri": "/apiv2/servers/ACESERV1/applications/Transformation_Map"
 }
 ],
 "links": []
}
```
If the command is successful but there are no applications deployed in the integration server, an HTTP status code 200 and a response similar to the following are returned:

{ "hasChildren": false, "name": "applications",

```
 "type": "applications",
 "uri": "/apiv2/servers/ACESERV1/applications",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {},
 "children": [],
 "links": []
}
```
Additionally, you can use the depth query parameter in the API call to obtain more information about the applications. For example, use the following curl command:

curl -X GET http://hostname:port/apiv2/servers/*integrationServerName*/applications?depth=2

For an example of the response that is returned for such an API call, see ["Display applications on an](#page-415-0) [integration](#page-415-0) server that is managed by an integration node" on page 404.

# <span id="page-402-0"></span>*Displaying REST APIs in an integration server*

### **Procedure**

Display the REST APIs.

• For an independent integration server:

```
GET http://hostname:port/apiv2/rest-apis
```
If the command is successful, an HTTP status code 200 and information about the REST APIS that are deployed, if any, in the integration server are returned.

• For an integration server that is managed by an integration node:

GET http://hostname:port/apiv2/servers/*integrationServerName*/rest-apis

If the command is successful, an HTTP status code 200 and information about the REST APIS that are deployed, if any, in the integration server are returned.

### <span id="page-402-1"></span>*Displaying integration services in an integration server*

### **Procedure**

Display the integration services.

• For an independent integration server:

GET http://hostname:port/apiv2/services

If the command is successful, an HTTP status code 200 and information about the integration services that are deployed, if any, in the integration server are returned.

• For an integration server that is managed by an integration node:

GET http://hostname:port/apiv2/servers/*integrationServerName*/services

If the command is successful, an HTTP status code 200 and information about the integration services that are deployed, if any, in the integration server are returned.

# **Starting applications, REST APIs, and integration services by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to start named applications, REST APIs, and integration services that are deployed on an integration server. The application, REST API, or integration service to be started must already be deployed in the integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- ["Administering](#page-399-0) applications, REST APIs, and integration services by using the administration REST API" on [page](#page-399-0) 388

# **About this task**

This topic describes:

- "Starting an [application](#page-403-0) on an integration server" on page 392
- "Starting a REST API on an [integration](#page-404-0) server" on page 393
- "Starting an [integration](#page-404-1) service on an integration server " on page 393

# <span id="page-403-0"></span>*Starting an application on an integration server*

### **Procedure**

Start an application.

• For an independent integration server:

POST http://hostname:port/apiv2/applications/*applicationName*/start

For example, to start the application that is called HTTPInputApplication, use the following curl command:

curl -X POST http://hostname:port/apiv2/applications/HTTPInputApplication/start

If the command is successful, an HTTP status code 200 is returned. No response message is returned.

To verify that the application has started, use the GET API call as described in "Displaying [applications,](#page-400-1) REST APIs, and integration services by using the [administration](#page-400-1) REST API" on page 389. Specify a value of 2 on the depth query parameter in the API call to obtain the detailed information that shows whether the application has started. For example, use the following curl command:

curl -X GET http://hostname:port/apiv2/applications?depth=2

For an example of the response that is returned for such an API call, see "Check that an [application](#page-418-0) has started on an [independent](#page-418-0) integration server" on page 407.

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/applications/*applicationName*/ start

For example, to start the application that is called HTTPInputApplication and deployed on integration server ACESERV1, which is managed by an integration node, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/HTTPInputApplication/
start
```
If the command is successful, an HTTP status code 200 is returned. No response message is returned.

To verify that the application has started, use the GET API call as described in "Displaying [applications,](#page-400-1) REST APIs, and integration services by using the [administration](#page-400-1) REST API" on page 389. Specify a value of 2 on the depth query parameter in the API call to obtain the detailed information that shows whether the application has started. For example, to display detailed information about applications on integration server ACESERV1, use the following curl command:

curl -X GET http://hostname:port/apiv2/servers/ACESERV1/applications?depth=2

For an example of the response that is returned for such an API call, see "Check that an [application](#page-420-0) has started on an [integration](#page-420-0) server that is managed by an integration node" on page 409.

#### <span id="page-404-0"></span>*Starting a REST API on an integration server*

#### **Procedure**

Start a REST API.

• For an independent integration server:

```
POST http://hostname:port/apiv2/rest-apis/rest-apiName/start
```
If the command is successful, an HTTP status code 200 is returned. No response message is returned.

To verify that the REST API has started, use the GET API call as described in "Displaying [applications,](#page-400-1) REST APIs, and integration services by using the [administration](#page-400-1) REST API" on page 389. Specify a value of 2 on the depth query parameter in the API call to obtain the detailed information that shows whether the REST API has started.

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/rest-apis/*rest-apiName*/start

If the command is successful, an HTTP status code 200 is returned. No response message is returned.

To verify that the REST API has started, use the GET API call as described in "Displaying [applications,](#page-400-1) REST APIs, and integration services by using the [administration](#page-400-1) REST API" on page 389. Specify a value of 2 on the depth query parameter in the API call to obtain the detailed information that shows whether the REST API has started.

### <span id="page-404-1"></span>*Starting an integration service on an integration server*

#### **Procedure**

Start an integration service.

POST http://hostname:port/apiv2/services/*integrationServiceName*/start

If the command is successful, an HTTP status code 200 is returned. No response message is returned.

To verify that the integration service has started, use the GET API call as described in ["Displaying](#page-400-1) applications, REST APIs, and integration services by using the [administration](#page-400-1) REST API" on page [389](#page-400-1). Specify a value of 2 on the depth query parameter in the API call to obtain the detailed information that shows whether the integration service has started.

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/ services/*integrationServiceName*/start

If the command is successful, an HTTP status code 200 is returned. No response message is returned.

To verify that the integration service has started, use the GET API call as described in ["Displaying](#page-400-1) applications, REST APIs, and integration services by using the [administration](#page-400-1) REST API" on page [389](#page-400-1). Specify a value of 2 on the depth query parameter in the API call to obtain the detailed information that shows whether the integration service has started.

# **Stopping applications, REST APIs, and integration services by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to stop named applications, REST APIs, and integration services that are deployed on an integration server. The application, REST API, or integration service to be stopped must already be deployed on the integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- ["Administering](#page-399-0) applications, REST APIs, and integration services by using the administration REST API" on [page](#page-399-0) 388

# **About this task**

This topic describes:

- "Stopping an [application](#page-405-0) on an integration server" on page 394
- "Stopping a REST API on an [integration](#page-406-0) server" on page 395
- "Stopping an [integration](#page-407-0) service on an integration server " on page 396

# <span id="page-405-0"></span>*Stopping an application on an integration server*

#### **Procedure**

Stop an application.

POST http://hostname:port/apiv2/applications/*applicationName*/stop

For example, to stop the application that is called HTTPInputApplication, use the following curl command:

curl -X POST http://hostname:port/apiv2/applications/HTTPInputApplication/stop

If the command is successful, an HTTP status code 200 is returned. No response message is returned.

To verify that the application has stopped, use the GET API call as described in ["Displaying](#page-400-1) applications, REST APIs, and integration services by using the [administration](#page-400-1) REST API" on page [389](#page-400-1). Specify a value of 2 on the depth query parameter in the API call to obtain the detailed information that shows whether the application has stopped. For example, use the following curl command:

curl -X GET http://hostname:port/apiv2/applications?depth=2

For an example of the response that is returned for such an API call, see "Check that an [application](#page-421-0) has stopped on an [independent](#page-421-0) integration server" on page 410.

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/applications/*applicationName*/ stop

For example, to stop the application that is called HTTPInputApplication deployed on integration server ACESERV1, which is managed by an integration node, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/HTTPInputApplication/
stop
```
If the command is successful, an HTTP status code 200 is returned. No response message is returned.

To verify that the application has stopped, use the GET API call as described in ["Displaying](#page-400-1) applications, REST APIs, and integration services by using the [administration](#page-400-1) REST API" on page [389](#page-400-1). Specify a value of 2 on the depth query parameter in the API call to obtain the detailed information that shows whether the application has stopped. For example, to display the information about applications on integration server ACESERV1, use the following curl command:

curl -X GET http://hostname:port/apiv2/servers/ACESERV1/applications?depth=2

For an example of the response that is returned for such an API call, see "Check that an [application](#page-423-0) has stopped on an integration server that is managed by an [integration](#page-423-0) node" on page 412.

### <span id="page-406-0"></span>*Stopping a REST API on an integration server*

#### **Procedure**

Stop a REST API.

• For an independent integration server:

POST http://hostname:port/apiv2/rest-apis/*rest-apiName*/stop

If the command is successful, an HTTP status code 200 is returned. No response message is returned.

To verify that the REST API has stopped, use the GET API call as described in "Displaying [applications,](#page-400-1) REST APIs, and integration services by using the [administration](#page-400-1) REST API" on page 389. Specify a value of 2 on the depth query parameter in the API call to obtain the detailed information that shows whether the REST API has stopped.

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/rest-apis/*rest-apiName*/stop

If the command is successful, an HTTP status code 200 is returned. No response message is returned.

To verify that the REST API has stopped, use the GET API call as described in "Displaying [applications,](#page-400-1) REST APIs, and integration services by using the [administration](#page-400-1) REST API" on page 389. Specify a value of 2 on the depth query parameter in the API call to obtain the detailed information that shows whether the REST API has stopped.

# <span id="page-407-0"></span>*Stopping an integration service on an integration server*

# **Procedure**

Stop an integration service.

• For an independent integration server:

POST http://hostname:port/apiv2/services/*integrationServiceName*/stop

If the command is successful, an HTTP status code 200 is returned. No response message is returned.

To verify that the integration service has stopped, use the GET API call as described in ["Displaying](#page-400-1) applications, REST APIs, and integration services by using the [administration](#page-400-1) REST API" on page [389](#page-400-1). Specify a value of 2 on the depth query parameter in the API call to obtain the detailed information that shows whether the integration service has stopped.

• For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
services/integrationServiceName/stop
```
If the command is successful, an HTTP status code 200 is returned. No response message is returned.

To verify that the integration service has stopped, use the GET API call as described in ["Displaying](#page-400-1) applications, REST APIs, and integration services by using the [administration](#page-400-1) REST API" on page [389](#page-400-1). Specify a value of 2 on the depth query parameter in the API call to obtain the detailed information that shows whether the integration service has stopped.

# **Tearing down applications, REST APIs, and integration services by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to tear down named applications, REST APIs, and integration services that are deployed on an integration server. The application, REST API, or integration service to be torn down must already be deployed on the integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- ["Administering](#page-399-0) applications, REST APIs, and integration services by using the administration REST API" on [page](#page-399-0) 388

# **About this task**

The action of tearing down terminates all connections and threads that are associated with the application, REST API, or integration service. The application, REST API, or integration service remains in the runtime image of the integration server and can be restarted by using a start action without the need to redeploy. There is no need to stop and restart the integration server to restart the application, REST API, or integration service.

This topic describes:

- "Tearing down an [application](#page-408-0) on an integration server" on page 397
- "Tearing down a REST API on an [integration](#page-409-0) server" on page 398
- "Tearing down an [integration](#page-409-1) service on an integration server " on page 398

#### <span id="page-408-0"></span>*Tearing down an application on an integration server*

#### **Procedure**

Tear down an application.

• For an independent integration server:

POST http://hostname:port/apiv2/applications/*applicationName*/teardown

For example, to tear down the application that is called HTTPInputApplication, use the following curl command:

curl -X POST http://hostname:port/apiv2/applications/HTTPInputApplication/teardown

If the command is successful, an HTTP status code 200 is returned. No response message is returned.

To verify that the tear down request has been successful, use the GET API call as described in "Displaying applications, REST APIs, and integration services by using the [administration](#page-400-1) REST API" on [page](#page-400-1) 389. Specify a value of 2 on the depth query parameter in the API call to obtain the information that shows whether the request was successful. For example, use the following curl command:

curl -X GET http://hostname:port/apiv2/applications?depth=2

For an example of the response that is returned for such an API call, see "Check that a [teardown](#page-425-0) action has completed on an [independent](#page-425-0) integration server" on page 414.

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/applications/*applicationName*/ teardown

For example, to tear down the application that is called HTTPInputApplication deployed on integration server ACESERV1, which is managed by an integration node, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/HTTPInputApplication/
teardown
```
If the command is successful, an HTTP status code 200 is returned. No response message is returned.

To verify that the tear down request has been successful, use the GET API call as described in "Displaying applications, REST APIs, and integration services by using the [administration](#page-400-1) REST API" on [page](#page-400-1) 389. Specify a value of 2 on the depth query parameter in the API call to obtain the information that shows whether the request was successful. For example, use the following curl command:

curl -X GET http://hostname:port/apiv2servers/ACESERV1/applications?depth=2

For an example of the response that is returned for such an API call, see "Check that a [teardown](#page-426-0) action has completed on an [integration](#page-426-0) server that is managed by an integration node" on page 415.

# <span id="page-409-0"></span>*Tearing down a REST API on an integration server*

# **Procedure**

Tear down a REST API.

• For an independent integration server:

POST http://hostname:port/apiv2/rest-apis/*rest-apiName*/teardown

If the command is successful, an HTTP status code 200 is returned. No response message is returned.

To verify that the tear down request has been successful, use the GET API call as described in "Displaying applications, REST APIs, and integration services by using the [administration](#page-400-1) REST API" on [page](#page-400-1) 389. Specify a value of 2 on the depth query parameter in the API call to obtain the information that shows whether the request was successful.

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/rest-apis/*rest-apiName*/teardown

If the command is successful, an HTTP status code 200 is returned. No response message is returned.

To verify that the tear down request has been successful, use the GET API call as described in "Displaying applications, REST APIs, and integration services by using the [administration](#page-400-1) REST API" on [page](#page-400-1) 389. Specify a value of 2 on the depth query parameter in the API call to obtain the information that shows whether the request was successful.

# <span id="page-409-1"></span>*Tearing down an integration service on an integration server*

# **Procedure**

Tear down an integration service.

• For an independent integration server:

POST http://hostname:port/apiv2/services/*integrationServiceName*/teardown

If the command is successful, an HTTP status code 200 is returned. No response message is returned.

To verify that the tear down request has been successful, use the GET API call as described in "Displaying applications, REST APIs, and integration services by using the [administration](#page-400-1) REST API" on [page](#page-400-1) 389. Specify a value of 2 on the depth query parameter in the API call to obtain the information that shows whether the request was successful.

• For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
services/integrationServiceName/teardown
```
If the command is successful, an HTTP status code 200 is returned. No response message is returned.

To verify that the tear down request has been successful, use the GET API call as described in "Displaying applications, REST APIs, and integration services by using the [administration](#page-400-1) REST API" on [page](#page-400-1) 389. Specify a value of 2 on the depth query parameter in the API call to obtain the information that shows whether the request was successful.

curl -X GET http://hostname:port/apiv2/servers/*integrationServerName*/services?depth=2

# **Deleting applications, REST APIs, and integration services by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to delete named applications, REST APIs, and integration services that are deployed on an integration server. The application, REST API, or integration service to be deleted must already be deployed on the integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- ["Administering](#page-399-0) applications, REST APIs, and integration services by using the administration REST API" on [page](#page-399-0) 388

# **About this task**

The action of deleting an application, REST API, or integration service includes issuing a tear down request followed by the deletion. The teardown operation is part of the deletion operation: you do not have to issue a teardown request. The application, REST API, or integration service is deleted from the integration server and from the configuration on disk; the application, REST API, or integration service is undeployed.

This topic describes:

- "Deleting an [application](#page-410-0) on an integration server" on page 399
- "Deleting a REST API on an [integration](#page-412-0) server" on page 401
- "Deleting an integration service on an [integration](#page-412-1) server " on page 401

### <span id="page-410-0"></span>*Deleting an application on an integration server*

### **Procedure**

Delete an application.

• For an independent integration server:

```
DELETE http://hostname:port/apiv2/applications/applicationName
```
For example, to delete the application that is called HTTPInputApplication, use the following curl command:

curl -X DELETE http://hostname:port/apiv2/applications/HTTPInputApplication

```
{
 "type": "responseLog",
 "count": 1,
 "uri": "",
 "LogEntry": [
 {
 "type": "logEntry",
 "message": {
 "number": 9521,
 "severity": 0,
 "severityCode": "I",
 "source": "BIPmsgs",
 "inserts": 2,
 "timestamp": 1592387071,
 "threadId": 4460,
 "threadSequenceNumber": 1
 },
 "text": "BIP9521I: Application 'HTTPInputApplication' has been deleted. ",
```

```
 "detailedText": "The resource 'HTTPInputApplication' of type 'Application' has been
 deleted. "
 }
 ]
}
```
Additionally, to verify that the application has been deleted, use the GET API call as described in "Displaying applications, REST APIs, and integration services by using the [administration](#page-400-1) REST API" on [page](#page-400-1) 389. Specify a value of 2 on the depth query parameter in the API call to obtain the information that shows whether the application has been deleted. For example, use the following curl command:

curl -X GET http://hostname:port/apiv2/applications?depth=2

For an example of the response that is returned for such an API call, see "Check that an [application](#page-427-0) has been deleted from an [independent](#page-427-0) integration server" on page 416.

• For an integration server that is managed by an integration node:

DELETE http://hostname:port/apiv2/servers/*integrationServerName*/applications/*applicationName*

For example, to delete the application that is called HTTPInputApplication deployed on integration server ACESERV1, which is managed by an integration node, use the following curl command:

curl -X DELETE http://hostname:port/apiv2/servers/ACESERV1/applications/HTTPInputApplication

If the command is successful, an HTTP status code 200 and a response similar to the following are returned:

```
{
 "type": "responseLog",
 "count": 1,
 "uri": "",
 "LogEntry": [
 {
 "type": "logEntry",
 "message": {
 "number": 9521,
 "severity": 0,
 "severityCode": "I",
 "source": "BIPmsgs",
 "inserts": 2,
 "timestamp": 1591203977,
 "threadId": 4460,
 "threadSequenceNumber": 1
 },
 "text": "BIP9521I: Application 'HTTPInputApplication' has been deleted. ",
 "detailedText": "The resource 'HTTPInputApplication' of type 'Application' has been
 deleted. "
 }
 ]
}
```
Additionally, to verify that the application has been deleted, use the GET API call as described in "Displaying applications, REST APIs, and integration services by using the [administration](#page-400-1) REST API" on [page](#page-400-1) 389. Specify a value of 2 on the depth query parameter in the API call to obtain the information that shows whether the application has been deleted. For example, to display the information about applications on integration server ACESERV1, use the following curl command:

curl -X GET http://hostname:port/apiv2/servers/ACESERV1/applications?depth=2

For an example of the response that is returned for such an API call, see "Check that an [application](#page-428-1) has been deleted from an [integration](#page-428-1) server that is managed by an integration node" on page 417.

# <span id="page-412-0"></span>*Deleting a REST API on an integration server*

# **Procedure**

Delete a REST API.

• For an independent integration server:

DELETE http://hostname:port/apiv2/rest-apis/*rest-apiName*

If the command is successful, an HTTP status code 200 is returned.

To verify that the REST API has been deleted, use the GET API call as described in ["Displaying](#page-400-1) applications, REST APIs, and integration services by using the [administration](#page-400-1) REST API" on page [389](#page-400-1). Specify a value of 2 on the depth query parameter in the API call to obtain the information that shows whether the REST API has been deleted.

• For an integration server that is managed by an integration node:

DELETE http://hostname:port/apiv2/servers/*integrationServerName*/rest-apis/*rest-apiName*

If the command is successful, an HTTP status code 200 is returned.

To verify that the REST API has been deleted, use the GET API call as described in ["Displaying](#page-400-1) applications, REST APIs, and integration services by using the [administration](#page-400-1) REST API" on page [389](#page-400-1). Specify a value of 2 on the depth query parameter in the API call to obtain the information that shows whether the REST API has been deleted.

# <span id="page-412-1"></span>*Deleting an integration service on an integration server*

# **Procedure**

Delete an integration service.

• For an independent integration server:

DELETE http://hostname:port/apiv2/services/*integrationServiceName*

If the command is successful, an HTTP status code 200 is returned.

To verify that the integration service has been deleted, use the GET API call as described in ["Displaying](#page-400-1) applications, REST APIs, and integration services by using the [administration](#page-400-1) REST API" on page [389](#page-400-1). Specify a value of 2 on the depth query parameter in the API call to obtain the information that shows whether the integration service has been deleted.

• For an integration server that is managed by an integration node:

```
DELETE http://hostname:port/apiv2/servers/integrationServerName/
services/integrationServiceName
```
If the command is successful, an HTTP status code 200 is returned.

To verify that the integration service has been deleted, use the GET API call as described in ["Displaying](#page-400-1) applications, REST APIs, and integration services by using the [administration](#page-400-1) REST API" on page [389](#page-400-1). Specify a value of 2 on the depth query parameter in the API call to obtain the information that shows whether the integration service has been deleted.

# **Example responses to the GET API administration REST API call with a value of 2 on the depth query parameter**

Using a GET API administration REST API call with a value of 2 on the depth query parameter, you can display useful information about the status of your applications.

This topic provides example responses to a GET API administration REST API call with a value of 2 on the depth query parameter.

For example, use the following curl command to display information about applications on an independent integration server:

curl -X GET http://hostname:port/apiv2/applications?depth=2

To display the information about applications on integration server ACESERV1, which is managed by an integration node, use the following curl command:

curl -X GET http://hostname:port/apiv2/servers/ACESERV1/applications?depth=2

The following sections show example responses.

- "Display [applications"](#page-413-1) on page 402
- "Check that an [application](#page-418-1) has started" on page 407
- "Check that an [application](#page-421-1) has stopped" on page 410
- "Check that a teardown action has [completed"](#page-425-1) on page 414
- "Check that an [application](#page-427-1) has been deleted" on page 416

#### <span id="page-413-1"></span><span id="page-413-0"></span>*Display applications*

#### **Display applications on an independent integration server**

In this case, two applications named HTTPInputApplication and Transformation\_Map are deployed.

```
{
 "hasChildren": true,
 "name": "applications",
 "type": "applications",
 "uri": "/apiv2/servers/ACESERV1/applications",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {},
 "children": [
 {
 "hasChildren": true,
 "name": "HTTPInputApplication",
 "type": "application",
 "uri": "/apiv2/applications/HTTPInputApplication",
 "properties": {
 "identifier": "HTTPInputApplication",
 "javaIsolation": true,
 "monitoring": "inherit",
 "monitoringProfile": "",
 "name": "HTTPInputApplication",
 "startMode": "Maintained",
 "type": "Application"
 },
 "descriptiveProperties": {
 "lastModified": "2015-03-10 14:22:34",
 "locationOnDisk": "HTTPInputApplication",
 "longDesc": "",
 "shortDesc": ""
 },
 "active": {
 "isDefaultApplication": false,
 "isRunning": true,
 "javaIsolation": true,
 "monitoring": "inactive",
```

```
 "monitoringProfile": "",
 "resourceState": "stateStarted",
 "startupEpoch": 1591027127,
 "startupTime": "2020-06-01T15:58:47Z",
 "state": "started"
 },
 "actions": {
 "unavailable": {
 "detach-monitoring-profile": "/apiv2/applications/HTTPInputApplication/detach-
monitoring-profile",
 "setup": "/apiv2/applications/HTTPInputApplication/setup",
 "start": "/apiv2/ applications/HTTPInputApplication/start",
 "stop-monitoring": "/apiv2/applications/HTTPInputApplication/stop-monitoring",
 "validate": "/apiv2/applications/HTTPInputApplication/validate"
 },
 "available": {
 "attach-monitoring-profile": "/apiv2/applications/HTTPInputApplication/attach-
monitoring-profile",
 "invalidate-security-cache": "/apiv2/applications/HTTPInputApplication/invalidate-
security-cache",
 "start-monitoring": "/apiv2/applications/HTTPInputApplication/start-monitoring",
 "stop": "/apiv2/applications/HTTPInputApplication/stop",
 "teardown": "/apiv2/applications/HTTPInputApplication/teardown"
 }
 },
 "children": {
 "subFlows": {
 "hasChildren": false,
 "name": "subflows",
 "type": "subFlows",
 "uri": "/apiv2/applications/HTTPInputApplication/subflows"
 },
 "resources": {
 "hasChildren": true,
 "name": "resources",
 "type": "resources",
 "uri": "/apiv2/applications/HTTPInputApplication/resources"
 },
 "libraries": {
 "hasChildren": false,
 "name": "libraries",
 "type": "libraries",
 "uri": "/apiv2/applications/HTTPInputApplication/libraries"
 },
 "messageFlows": {
 "hasChildren": true,
 "name": "messageflows",
 "type": "messageFlows",
 "uri": "/apiv2/applications/HTTPInputApplication/messageflows"
 },
 "statistics": {
 "hasChildren": true,
 "name": "statistics",
 "type": "statistics",
 "uri": "/apiv2/applications/HTTPInputApplication/statistics"
 }
 },
 "links": []
 },
 {
 "hasChildren": true,
 "name": "Transformation_Map",
 "type": "application",
 "uri": "/apiv2/applications/Transformation_Map",
 "properties": {
 "identifier": "Transformation_Map",
 "javaIsolation": true,
 "monitoring": "inherit",
 "monitoringProfile": "",
 "name": "Transformation_Map",
 "startMode": "Maintained",
 "type": "Application"
 },
 "descriptiveProperties": {
 "lastModified": "2018-03-27 21:46:32",
 "locationOnDisk": "Transformation_Map",
 "longDesc": "",
 "shortDesc": ""
 },
 "active": {
 "isDefaultApplication": false,
 "isRunning": true,
```

```
 "javaIsolation": true,
 "monitoring": "inactive",
 "monitoringProfile": "",
 "resourceState": "stateStarted",
 "startupEpoch": 1591027192,
 "startupTime": "2020-06-01T15:59:52Z",
 "state": "started"
 },
 "actions": {
 "unavailable": {
 "detach-monitoring-profile": "/apiv2/applications/Transformation_Map/detach-
monitoring-profile",
 "setup": "/apiv2/applications/Transformation_Map/setup",
 "start": "/apiv2/applications/Transformation_Map/start",
 "stop-monitoring": "/apiv2/applications/Transformation_Map/stop-monitoring",
 "validate": "/apiv2/applications/Transformation_Map/validate"
 },
 "available": {
 "attach-monitoring-profile": "/apiv2/applications/Transformation_Map/attach-
monitoring-profile",
 "invalidate-security-cache": "/apiv2/applications/Transformation_Map/invalidate-
security-cache",
 "start-monitoring": "/apiv2/applications/Transformation_Map/start-monitoring",
 "stop": "/apiv2/applications/Transformation_Map/stop",
 "teardown": "/apiv2/applications/Transformation_Map/teardown"
 }
 },
 "children": {
 "subFlows": {
 "hasChildren": false,
 "name": "subflows",
 "type": "subFlows",
 "uri": "/apiv2/applications/Transformation_Map/subflows"
 },
 "resources": {
 "hasChildren": true,
 "name": "resources",
 "type": "resources",
 "uri": "/apiv2/applications/Transformation_Map/resources"
 },
 "libraries": {
 "hasChildren": false,
 "name": "libraries",
 "type": "libraries",
 "uri": "/apiv2/applications/Transformation_Map/libraries"
 },
 "messageFlows": {
 "hasChildren": true,
 "name": "messageflows",
 "type": "messageFlows",
 "uri": "/apiv2/applications/Transformation_Map/messageflows"
 },
 "statistics": {
 "hasChildren": true,
 "name": "statistics",
 "type": "statistics",
 "uri": "/apiv2/applications/Transformation_Map/statistics"
 }
 },
 "links": []
 }
 ],
 "links": []
}
```
#### <span id="page-415-0"></span>**Display applications on an integration server that is managed by an integration node**

In this case, two applications named HTTPInputApplication and Transformation\_Map are deployed on integration server ACESERV1, which is managed by an integration node.

```
{
 "hasChildren": true,
 "name": "applications",
 "type": "applications",
 "uri": "/apiv2/servers/ACESERV1/applications",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
```

```
 "actions": {},
 "children": [
 {
 "hasChildren": true,
 "name": "HTTPInputApplication",
 "type": "application",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication",
 "properties": {
 "identifier": "HTTPInputApplication",
 "javaIsolation": true,
 "monitoring": "inherit",
 "monitoringProfile": "",
 "name": "HTTPInputApplication",
 "startMode": "Maintained",
 "type": "Application"
 },
 "descriptiveProperties": {
 "lastModified": "2015-03-10 14:22:34",
 "locationOnDisk": "HTTPInputApplication",
 "longDesc": "",
 "shortDesc": ""
 },
 "active": {
 "isDefaultApplication": false,
 "isRunning": true,
 "javaIsolation": true,
 "monitoring": "inactive",
 "monitoringProfile": "",
 "resourceState": "stateStarted",
 "startupEpoch": 1591027127,
 "startupTime": "2020-06-01T15:58:47Z",
 "state": "started"
 },
 "actions": {
 "unavailable": {
 "detach-monitoring-profile": "/apiv2/servers/ACESERV1/applications/
HTTPInputApplication/detach-monitoring-profile",
 "setup": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/setup",
 "start": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/start",
 "stop-monitoring": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/stop-
monitoring",
 "validate": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/validate"
 },
 "available": {
 "attach-monitoring-profile": "/apiv2/servers/ACESERV1/applications/
HTTPInputApplication/attach-monitoring-profile",
 "invalidate-security-cache": "/apiv2/servers/ACESERV1/applications/
HTTPInputApplication/invalidate-security-cache",
 "start-monitoring": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/start-
monitoring",
 "stop": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/stop",
 "teardown": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/teardown"
 }
 },
 "children": {
 "subFlows": {
 "hasChildren": false,
 "name": "subflows",
 "type": "subFlows",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/subflows"
 },
 "resources": {
 "hasChildren": true,
 "name": "resources",
 "type": "resources",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/resources"
 },
 "libraries": {
 "hasChildren": false,
 "name": "libraries",
 "type": "libraries",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/libraries"
 },
 "messageFlows": {
 "hasChildren": true,
 "name": "messageflows",
 "type": "messageFlows",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/messageflows"
 },
 "statistics": {
 "hasChildren": true,
 "name": "statistics",
```

```
 "type": "statistics",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/statistics"
 }
 },
 "links": []
 },
 {
 "hasChildren": true,
 "name": "Transformation_Map",
 "type": "application",
 "uri": "/apiv2/servers/ACESERV1/applications/Transformation_Map",
 "properties": {
 "identifier": "Transformation_Map",
 "javaIsolation": true,
 "monitoring": "inherit",
 "monitoringProfile": "",
 "name": "Transformation_Map",
 "startMode": "Maintained",
 "type": "Application"
 },
 "descriptiveProperties": {
 "lastModified": "2018-03-27 21:46:32",
 "locationOnDisk": "Transformation_Map",
 "longDesc": "",
 "shortDesc": ""
 },
 "active": {
 "isDefaultApplication": false,
 "isRunning": true,
 "javaIsolation": true,
 "monitoring": "inactive",
 "monitoringProfile": "",
 "resourceState": "stateStarted",
 "startupEpoch": 1591027192,
 "startupTime": "2020-06-01T15:59:52Z",
 "state": "started"
 },
 "actions": {
 "unavailable": {
 "detach-monitoring-profile": "/apiv2/servers/ACESERV1/applications/Transformation_Map/
detach-monitoring-profile",
 "setup": "/apiv2/servers/ACESERV1/applications/Transformation_Map/setup",
 "start": "/apiv2/servers/ACESERV1/applications/Transformation_Map/start",
 "stop-monitoring": "/apiv2/servers/ACESERV1/applications/Transformation_Map/stop-
monitoring",
 "validate": "/apiv2/servers/ACESERV1/applications/Transformation_Map/validate"
 },
 "available": {
 "attach-monitoring-profile": "/apiv2/servers/ACESERV1/applications/Transformation_Map/
attach-monitoring-profile",
 "invalidate-security-cache": "/apiv2/servers/ACESERV1/applications/Transformation_Map/
invalidate-security-cache",
 "start-monitoring": "/apiv2/servers/ACESERV1/applications/Transformation_Map/start-
monitoring",
 "stop": "/apiv2/servers/ACESERV1/applications/Transformation_Map/stop",
 "teardown": "/apiv2/servers/ACESERV1/applications/Transformation_Map/teardown"
 }
 },
 "children": {
 "subFlows": {
 "hasChildren": false,
 "name": "subflows",
 "type": "subFlows",
 "uri": "/apiv2/servers/ACESERV1/applications/Transformation_Map/subflows"
 },
 "resources": {
 "hasChildren": true,
 "name": "resources",
 "type": "resources",
 "uri": "/apiv2/servers/ACESERV1/applications/Transformation_Map/resources"
 },
 "libraries": {
 "hasChildren": false,
 "name": "libraries",
 "type": "libraries",
 "uri": "/apiv2/servers/ACESERV1/applications/Transformation_Map/libraries"
 },
 "messageFlows": {
 "hasChildren": true,
 "name": "messageflows",
 "type": "messageFlows",
 "uri": "/apiv2/servers/ACESERV1/applications/Transformation_Map/messageflows"
```

```
 },
 "statistics": {
 "hasChildren": true,
 "name": "statistics",
 "type": "statistics",
 "uri": "/apiv2/servers/ACESERV1/applications/Transformation_Map/statistics"
 }
 },
 "links": []
 }
 ],
 "links": []
}
```
# <span id="page-418-1"></span><span id="page-418-0"></span>*Check that an application has started*

# **Check that an application has started on an independent integration server**

The application for which information is to be returned is HTTPInputApplication. Note the "started" state of the application that is indicated in the "active" section in the JSON response.

```
{
 "hasChildren": true,
 "name": "HTTPInputApplication",
 "type": "application",
 "uri": "/apiv2/applications/HTTPInputApplication",
 "properties": {
 "identifier": "HTTPInputApplication",
 "javaIsolation": true,
 "monitoring": "inherit",
 "monitoringProfile": "",
 "name": "HTTPInputApplication",
 "startMode": "Maintained",
 "type": "Application"
 },
 "descriptiveProperties": {
 "lastModified": "2015-03-10 14:22:34",
 "locationOnDisk": "HTTPInputApplication",
 "longDesc": "",
 "shortDesc": ""
 },
 "active": {
 "isDefaultApplication": false,
 "isRunning": true,
 "javaIsolation": true,
 "monitoring": "inactive",
 "monitoringProfile": "",
 "resourceState": "stateStarted",
 "startupEpoch": 1591719945,
 "startupTime": "2020-06-09T16:25:45Z",
 "state": "started"
 },
 "actions": {
 "unavailable": {
 "detach-monitoring-profile": "/apiv2/applications/HTTPInputApplication/detach-monitoring-
profile",
 "setup": "/apiv2/applications/HTTPInputApplication/setup",
 "start": "/apiv2/applications/HTTPInputApplication/start",
 "stop-monitoring": "/apiv2/applications/HTTPInputApplication/stop-monitoring",
 "validate": "/apiv2/applications/HTTPInputApplication/validate"
 },
 "available": {
 "attach-monitoring-profile": "/apiv2/applications/HTTPInputApplication/attach-monitoring-
profile",
 "invalidate-security-cache": "/apiv2/applications/HTTPInputApplication/invalidate-
security-cache",
 "start-monitoring": "/apiv2/applications/HTTPInputApplication/start-monitoring",
 "stop": "/apiv2/applications/HTTPInputApplication/stop",
 "teardown": "/apiv2/applications/HTTPInputApplication/teardown"
 }
 },
 "children": {
 "subFlows": {
 "hasChildren": false,
 "name": "subflows",
 "type": "subFlows",
 "uri": "/apiv2/applications/HTTPInputApplication/subflows",
 "properties": {},
```

```
 "descriptiveProperties": {},
 "active": {},
 "actions": {},
 "children": [],
 "links": []
 },
 "resources": {
 "hasChildren": true,
 "name": "resources",
 "type": "resources",
 "uri": "/apiv2/applications/HTTPInputApplication/resources",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {},
 "children": [
 {
 "hasChildren": false,
 "name": "HTTPInputMessageFlow_inputMessage.xml",
 "type": "resource",
 "uri": "/apiv2/applications/HTTPInputApplication/resources/
HTTPInputMessageFlow_inputMessage.xml"
 },
 {
 "hasChildren": false,
 "name": "HTTPInputMessageFlow_Mapping.map",
 "type": "resource",
 "uri": "/apiv2/applications/HTTPInputApplication/resources/
HTTPInputMessageFlow_Mapping.map"
 }
 ],
 "links": []
 },
 "libraries": {
 "hasChildren": false,
 "name": "libraries",
 "type": "libraries",
 "uri": "/apiv2/applications/HTTPInputApplication/libraries",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {},
 "children": [],
 "links": []
 },
 "messageFlows": {
 "hasChildren": true,
 "name": "messageflows",
 "type": "messageFlows",
 "uri": "/apiv2/applications/HTTPInputApplication/messageflows",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {
 "available": {
 "start": "/apiv2/applications/HTTPInputApplication/messageflows/start",
 "stop": "/apiv2/applications/HTTPInputApplication/messageflows/stop"
 }
 },
 "children": [
 {
 "hasChildren": true,
 "name": "HTTPInputMessageFlow",
 "type": "messageFlow",
 "uri": "/apiv2/applications/HTTPInputApplication/messageflows/HTTPInputMessageFlow"
 }
 ],
 "links": []
 },
 "statistics": {
 "hasChildren": true,
 "name": "statistics",
 "type": "statistics",
 "uri": "/apiv2/applications/HTTPInputApplication/statistics",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {},
 "children": {
 "snapshot": {
 "hasChildren": false,
 "name": "snapshot",
```

```
 "type": "snapshot",
 "uri": "/apiv2/applications/HTTPInputApplication/statistics/snapshot"
 },
 "archive": {
 "hasChildren": false,
 "name": "archive",
 "type": "archive",
 "uri": "/apiv2/applications/HTTPInputApplication/statistics/archive"
 }
 },
 "links": []
 }
 },
 "links": []
}
```
# <span id="page-420-0"></span>**Check that an application has started on an integration server that is managed by an integration node**

The application for which information is to be returned is HTTPInputApplication on integration server ACESERV1, which is managed by an integration node. Note the "started" state of the application that is indicated in the "active" section in the JSON response.

```
{
 "hasChildren": true,
 "name": "applications",
 "type": "applications",
 "uri": "/apiv2/servers/ACESERV1/applications",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {},
 "children": [
 {
 "hasChildren": true,
 "name": "HTTPInputApplication",
 "type": "application",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication",
 "properties": {
 "identifier": "HTTPInputApplication",
 "javaIsolation": true,
 "monitoring": "inherit",
 "monitoringProfile": "",
 "name": "HTTPInputApplication",
 "startMode": "Maintained",
 "type": "Application"
 },
 "descriptiveProperties": {
 "lastModified": "2015-03-10 14:22:34",
 "locationOnDisk": "HTTPInputApplication",
 "longDesc": "",
 "shortDesc": ""
 },
 "active": {
 "isDefaultApplication": false,
 "isRunning": true,
 "javaIsolation": true,
 "monitoring": "inactive",
 "monitoringProfile": "",
 "resourceState": "stateStarted",
 "startupEpoch": 1591028554,
 "startupTime": "2020-06-01T16:22:34Z",
 "state": "started"
 },
 "actions": {
 "unavailable": {
 "detach-monitoring-profile": "/apiv2/servers/ACESERV1/applications/
HTTPInputApplication/detach-monitoring-profile",
 "setup": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/setup",
 "start": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/start",
 "stop-monitoring": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/stop-
monitoring",
 "validate": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/validate"
 },
 "available": {
 "attach-monitoring-profile": "/apiv2/servers/ACESERV1/applications/
HTTPInputApplication/attach-monitoring-profile",
```

```
 "invalidate-security-cache": "/apiv2/servers/ACESERV1/applications/
HTTPInputApplication/invalidate-security-cache",
 "start-monitoring": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/start-
monitoring",
 "stop": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/stop",
 "teardown": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/teardown"
 }
 },
 "children": {
 "subFlows": {
 "hasChildren": false,
 "name": "subflows",
 "type": "subFlows",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/subflows"
 },
 "resources": {
 "hasChildren": true,
 "name": "resources",
 "type": "resources",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/resources"
 },
 "libraries": {
 "hasChildren": false,
 "name": "libraries",
 "type": "libraries",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/libraries"
 },
 "messageFlows": {
 "hasChildren": true,
 "name": "messageflows",
 "type": "messageFlows",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/messageflows"
 },
 "statistics": {
 "hasChildren": true,
 "name": "statistics",
 "type": "statistics",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/statistics"
 }
 },
 "links": []
 }
 ],
 "links": []
}
```
# <span id="page-421-1"></span><span id="page-421-0"></span>*Check that an application has stopped*

# **Check that an application has stopped on an independent integration server**

The application for which information is to be returned is HTTPInputApplication. Note the "stopped" state of the application that is indicated in the "active" section in the JSON response.

```
{
 "hasChildren": true,
 "name": "HTTPInputApplication",
 "type": "application",
 "uri": "/apiv2/applications/HTTPInputApplication",
 "properties": {
 "identifier": "HTTPInputApplication",
 "javaIsolation": true,
 "monitoring": "inherit",
 "monitoringProfile": "",
 "name": "HTTPInputApplication",
 "startMode": "Maintained",
 "type": "Application"
 },
 "descriptiveProperties": {
 "lastModified": "2015-03-10 14:22:34",
 "locationOnDisk": "HTTPInputApplication",
 "longDesc": "",
 "shortDesc": ""
 },
 "active": {
 "isDefaultApplication": false,
 "isRunning": false,
 "javaIsolation": true,
 "monitoring": "inactive",
```

```
 "monitoringProfile": "",
 "resourceState": "stateSetup",
 "startupEpoch": 1591719945,
 "startupTime": "2020-06-09T16:25:45Z",
 "state": "stopped"
 },
 "actions": {
 "unavailable": {
 "detach-monitoring-profile": "/apiv2/applications/HTTPInputApplication/detach-monitoring-
profile",
 "setup": "/apiv2/applications/HTTPInputApplication/setup",
 "stop": "/apiv2/applications/HTTPInputApplication/stop",
 "stop-monitoring": "/apiv2/applications/HTTPInputApplication/stop-monitoring",
 "validate": "/apiv2/applications/HTTPInputApplication/validate"
 },
 "available": {
 "attach-monitoring-profile": "/apiv2/applications/HTTPInputApplication/attach-monitoring-
profile",
 "invalidate-security-cache": "/apiv2/applications/HTTPInputApplication/invalidate-
security-cache",
 "start": "/apiv2/applications/HTTPInputApplication/start",
 "start-monitoring": "/apiv2/applications/HTTPInputApplication/start-monitoring",
 "teardown": "/apiv2/applications/HTTPInputApplication/teardown"
 }
 },
 "children": {
 "subFlows": {
 "hasChildren": false,
 "name": "subflows",
 "type": "subFlows",
 "uri": "/apiv2/applications/HTTPInputApplication/subflows",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {},
 "children": [],
 "links": []
 },
 "resources": {
 "hasChildren": true,
 "name": "resources",
 "type": "resources",
 "uri": "/apiv2/applications/HTTPInputApplication/resources",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {},
 "children": [
 {
 "hasChildren": false,
 "name": "HTTPInputMessageFlow_inputMessage.xml",
 "type": "resource",
 "uri": "/apiv2/applications/HTTPInputApplication/resources/
HTTPInputMessageFlow_inputMessage.xml"
 },
 {
 "hasChildren": false,
 "name": "HTTPInputMessageFlow_Mapping.map",
 "type": "resource",
 "uri": "/apiv2/applications/HTTPInputApplication/resources/
HTTPInputMessageFlow_Mapping.map"
 }
 ],
 "links": []
 },
 "libraries": {
 "hasChildren": false,
 "name": "libraries",
 "type": "libraries",
 "uri": "/apiv2/applications/HTTPInputApplication/libraries",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {},
 "children": [],
 "links": []
 },
 "messageFlows": {
 "hasChildren": true,
 "name": "messageflows",
 "type": "messageFlows",
 "uri": "/apiv2/applications/HTTPInputApplication/messageflows",
```

```
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {
 "available": {
 "start": "/apiv2/applications/HTTPInputApplication/messageflows/start",
 "stop": "/apiv2/applications/HTTPInputApplication/messageflows/stop"
 }
 },
 "children": [
 {
 "hasChildren": true,
 "name": "HTTPInputMessageFlow",
 "type": "messageFlow",
 "uri": "/apiv2/applications/HTTPInputApplication/messageflows/HTTPInputMessageFlow"
 }
 ],
 "links": []
 },
 "statistics": {
 "hasChildren": true,
 "name": "statistics",
 "type": "statistics",
 "uri": "/apiv2/applications/HTTPInputApplication/statistics",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {},
 "children": {
 "snapshot": {
 "hasChildren": false,
 "name": "snapshot",
 "type": "snapshot",
 "uri": "/apiv2/applications/HTTPInputApplication/statistics/snapshot"
 },
 "archive": {
 "hasChildren": false,
 "name": "archive",
 "type": "archive",
 "uri": "/apiv2/applications/HTTPInputApplication/statistics/archive"
 }
 },
 "links": []
 }
 },
 "links": []
```
# <span id="page-423-0"></span>**Check that an application has stopped on an integration server that is managed by an integration node**

The application for which information is to be returned is HTTPInputApplication on integration server ACESERV1, which is managed by an integration node. Note the "stopped" state of the application that is indicated in the "active" section in the JSON response.

```
{
 "hasChildren": true,
 "name": "applications",
 "type": "applications",
 "uri": "/apiv2/servers/ACESERV1/applications",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {},
 "children": [
 {
 "hasChildren": true,
 "name": "HTTPInputApplication",
 "type": "application",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication",
 "properties": {
 "identifier": "HTTPInputApplication",
 "javaIsolation": true,
 "monitoring": "inherit",
 "monitoringProfile": "",
 "name": "HTTPInputApplication",
 "startMode": "Maintained",
```
}

```
 "type": "Application"
 },
 "descriptiveProperties": {
 "lastModified": "2015-03-10 14:22:34",
 "locationOnDisk": "HTTPInputApplication",
 "longDesc": "",
 "shortDesc": ""
 },
 "active": {
 "isDefaultApplication": false,
 "isRunning": false,
 "javaIsolation": true,
 "monitoring": "inactive",
 "monitoringProfile": "",
 "resourceState": "stateSetup",
 "startupEpoch": 1591200777,
 "startupTime": "2020-06-03T16:12:57Z",
 "state": "stopped"
 },
 "actions": {
 "unavailable": {
 "detach-monitoring-profile": "/apiv2/servers/ACESERV1/applications/
HTTPInputApplication/detach-monitoring-profile",
 "setup": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/setup",
 "stop": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/stop",
 "stop-monitoring": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/stop-
monitoring",
 "validate": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/validate"
 },
 "available": {
 "attach-monitoring-profile": "/apiv2/servers/ACESERV1/applications/
HTTPInputApplication/attach-monitoring-profile",
 "invalidate-security-cache": "/apiv2/servers/ACESERV1/applications/
HTTPInputApplication/invalidate-security-cache",
 "start": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/start",
 "start-monitoring": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/start-
monitoring",
 "teardown": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/teardown"
 }
 },
 "children": {
 "subFlows": {
 "hasChildren": false,
 "name": "subflows",
 "type": "subFlows",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/subflows"
 },
 "resources": {
 "hasChildren": true,
 "name": "resources",
 "type": "resources",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/resources"
 },
 "libraries": {
 "hasChildren": false,
 "name": "libraries",
 "type": "libraries",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/libraries"
 },
 "messageFlows": {
 "hasChildren": true,
 "name": "messageflows",
 "type": "messageFlows",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/messageflows"
 },
 "statistics": {
 "hasChildren": true,
 "name": "statistics",
 "type": "statistics",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/statistics"
 }
 },
 "links": []
 }
 ],
 "links": []
}
```
# <span id="page-425-1"></span><span id="page-425-0"></span>*Check that a teardown action has completed*

### **Check that a teardown action has completed on an independent integration server**

A teardown request was issued for the application named HTTPInputApplication. Note the "stopped" value in "state" and the "stateInitialized" value in "resourceState" that are indicated in the "active" section in the JSON response.

```
{
 "hasChildren": true,
 "name": "applications",
 "type": "applications",
 "uri": "/apiv2/servers/ACESERV1/applications",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {},
 "children": [
 {
 "hasChildren": true,
 "name": "HTTPInputApplication",
 "type": "application",
 "uri": "/apiv2/applications/HTTPInputApplication",
 "properties": {
 "identifier": "HTTPInputApplication",
 "javaIsolation": true,
 "monitoring": "inherit",
 "monitoringProfile": "",
 "name": "HTTPInputApplication",
 "startMode": "Maintained",
 "type": "Application"
 },
 "descriptiveProperties": {
 "lastModified": "2015-03-10 14:22:34",
 "locationOnDisk": "HTTPInputApplication",
 "longDesc": "",
 "shortDesc": ""
 },
 "active": {
 "isDefaultApplication": false,
 "isRunning": false,
 "javaIsolation": true,
 "monitoring": "inactive",
 "monitoringProfile": "",
 "resourceState": "stateInitialized",
 "startupEpoch": 1591203215,
 "startupTime": "2020-06-03T17:53:35Z",
 "state": "stopped"
 },
 "actions": {
 "available": {
 "attach-monitoring-profile": "/apiv2/applications/HTTPInputApplication/attach-
monitoring-profile",
 "invalidate-security-cache": "/apiv2/applications/HTTPInputApplication/invalidate-
security-cache",
 "setup": "/apiv2/applications/HTTPInputApplication/setup",
 "start": "/apiv2/applications/HTTPInputApplication/start",
 "start-monitoring": "/apiv2/applications/HTTPInputApplication/start-monitoring",
 "validate": "/apiv2/applications/HTTPInputApplication/validate"
 },
 "unavailable": {
 "detach-monitoring-profile": "/apiv2/applications/HTTPInputApplication/detach-
monitoring-profile",
 "stop": "/apiv2/applications/HTTPInputApplication/stop",
 "stop-monitoring": "/apiv2/applications/HTTPInputApplication/stop-monitoring",
 "teardown": "/apiv2/applications/HTTPInputApplication/teardown"
 }
 },
 "children": {
 "subFlows": {
 "hasChildren": false,
 "name": "subflows",
 "type": "subFlows",
 "uri": "/apiv2/applications/HTTPInputApplication/subflows"
 },
 "resources": {
 "hasChildren": true,
 "name": "resources",
```

```
 "type": "resources",
 "uri": "/apiv2/applications/HTTPInputApplication/resources"
 },
 "libraries": {
 "hasChildren": false,
 "name": "libraries",
 "type": "libraries",
 "uri": "/apiv2/applications/HTTPInputApplication/libraries"
 },
 "messageFlows": {
 "hasChildren": true,
 "name": "messageflows",
 "type": "messageFlows",
 "uri": "/apiv2/applications/HTTPInputApplication/messageflows"
 },
 "statistics": {
 "hasChildren": true,
 "name": "statistics",
 "type": "statistics",
 "uri": "/apiv2/applications/HTTPInputApplication/statistics"
 }
 },
 "links": []
 }
 ],
 "links": []
}
```
# <span id="page-426-0"></span>**Check that a teardown action has completed on an integration server that is managed by an integration node**

A teardown request was issued for the application named HTTPInputApplication on integration server ACESERV1, which is managed by an integration node. Note the "stopped" value in "state" and the "stateInitialized" value in "resourceState" that are indicated in the "active" section in the JSON response.

```
{
 "hasChildren": true,
 "name": "applications",
 "type": "applications",
 "uri": "/apiv2/servers/ACESERV1/applications",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {},
 "children": [
 {
 "hasChildren": true,
 "name": "HTTPInputApplication",
 "type": "application",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication",
 "properties": {
 "identifier": "HTTPInputApplication",
 "javaIsolation": true,
 "monitoring": "inherit",
 "monitoringProfile": "",
 "name": "HTTPInputApplication",
 "startMode": "Maintained",
 "type": "Application"
 },
 "descriptiveProperties": {
 "lastModified": "2015-03-10 14:22:34",
 "locationOnDisk": "HTTPInputApplication",
 "longDesc": "",
 "shortDesc": ""
 },
 "active": {
 "isDefaultApplication": false,
 "isRunning": false,
 "javaIsolation": true,
 "monitoring": "inactive",
 "monitoringProfile": "",
 "resourceState": "stateInitialized",
 "startupEpoch": 1591203215,
 "startupTime": "2020-06-03T16:53:35Z",
 "state": "stopped"
 },
```

```
 "actions": {
 "available": {
 "attach-monitoring-profile": "/apiv2/servers/ACESERV1/applications/
HTTPInputApplication/attach-monitoring-profile",
 "invalidate-security-cache": "/apiv2/servers/ACESERV1/applications/
HTTPInputApplication/invalidate-security-cache",
 "setup": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/setup",
 "start": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/start",
 "start-monitoring": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/start-
monitoring",
 "validate": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/validate"
 },
 "unavailable": {
 "detach-monitoring-profile": "/apiv2/servers/ACESERV1/applications/
HTTPInputApplication/detach-monitoring-profile",
 "stop": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/stop",
 "stop-monitoring": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/stop-
monitoring",
 "teardown": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/teardown"
 }
 },
 "children": {
 "subFlows": {
 "hasChildren": false,
 "name": "subflows",
 "type": "subFlows",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/subflows"
 },
 "resources": {
 "hasChildren": true,
 "name": "resources",
 "type": "resources",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/resources"
 },
 "libraries": {
 "hasChildren": false,
 "name": "libraries",
 "type": "libraries",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/libraries"
 },
 "messageFlows": {
 "hasChildren": true,
 "name": "messageflows",
 "type": "messageFlows",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/messageflows"
 },
 "statistics": {
 "hasChildren": true,
 "name": "statistics",
 "type": "statistics",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/statistics"
 }
 },
 "links": []
 }
 ],
 "links": []
}
```
# <span id="page-427-1"></span><span id="page-427-0"></span>*Check that an application has been deleted*

# **Check that an application has been deleted from an independent integration server**

If the application that was deleted was the only application to be deployed in the integration server, the response from running the command is similar to the following example. If other applications had also been deployed at the time of the command, they are listed in the response.

```
{
 "hasChildren": false,
 "name": "applications",
 "type": "applications",
 "uri": "/apiv2/applications",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {},
 "children": [],
```

```
 "links": []
}
```
# <span id="page-428-1"></span>**Check that an application has been deleted from an integration server that is managed by an integration node**

If the application that was deleted was the only application to be deployed in the integration server, ACESERV1, which is managed by an integration node, the response from running the command is similar to the following example. If other applications had also been deployed at the time of the command, they are listed in the response.

```
{
 "hasChildren": false,
 "name": "applications",
 "type": "applications",
 "uri": "/apiv2/servers/ACESERV1/applications",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {},
 "children": [],
 "links": []
}
```
# <span id="page-428-0"></span>**Administering message flows by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to administer message flows that are deployed to an integration server in applications, REST API projects, and integration service projects.

# **About this task**

Use the administration REST API to perform the following tasks:

- Display message flows that are deployed to an integration server.
- Start message flows.
- Stop message flows.
- Tear down message flows.

The REST API classes and methods are described in the App Connect Enterprise REST API V2 specification, which you can view in a browser, on GitHub, or in the documentation that is provided as part of your App Connect Enterprise installation. For more information on how to access this information, see "Managing resources by using the [administration](#page-345-0) REST API" on page 334.

# **Displaying message flows by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to display the message flows that are deployed to an integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- ["Administering](#page-428-0) message flows by using the administration REST API" on page 417

# **About this task**

This topic describes:

- "Displaying message flows in an [application"](#page-429-0) on page 418
- ["Displaying](#page-430-0) message flows in a REST API project" on page 419
- ["Displaying](#page-431-0) message flows in an integration service project " on page 420

# <span id="page-429-0"></span>*Displaying message flows in an application*

# **About this task**

You can display the message flows that are deployed to an integration server in an application.

# **Procedure**

Display the message flows.

• For an independent integration server:

GET http://hostname:port/apiv2/applications/*applicationName*/messageflows

For example, to display the message flows in application HTTPInputApplication, use the following curl command:

curl -X GET http://hostname:port/apiv2/applications/HTTPInputApplication/messageflows

If the command is successful and there are message flows deployed to the integration server in application HTTPInputApplication, an HTTP status code 200 and a response similar to the following are returned:

```
{
 "hasChildren": true,
 "name": "messageflows",
 "type": "messageFlows",
 "uri": "/apiv2/applications/HTTPInputApplication/messageflows",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {
 "available": {
 "start": "/apiv2/applications/HTTPInputApplication/messageflows/start",
 "stop": "/apiv2/applications/HTTPInputApplication/messageflows/stop"
 }
 },
 "children": [
 {
 "hasChildren": true,
 "name": "RequestService",
 "type": "messageFlow",
 "uri": "/apiv2/applications/HTTPInputApplication/messageflows/RequestService"
 },
 {
 "hasChildren": true,
 "name": "ResponseService",
 "type": "messageFlow",
 "uri": "/apiv2/applications/HTTPInputApplication/messageflows/ResponseService"
 }
 ],
 "links": []
}
```
Additionally, you can use the depth query parameter in the API call to obtain more information about the message flows. For example, use the following curl command:

curl -X GET http://hostname:port/apiv2/applications/*applicationName*/messageflows?depth=2

• For an integration server that is managed by an integration node:

GET http://hostname:port/apiv2/servers/*integrationServerName*/applications/*applicationName*/ messageflows

For example, to display the message flows that are deployed in application HTTPInputApplication to integration server ACESERV1, which is managed by an integration node, use the following curl command:

```
curl -X GET http://hostname:port/apiv2/servers/ACESERV1/applications/HTTPInputApplication/
messageflows
```
If the command is successful and there are message flows deployed to the integration server, an HTTP status code 200 and a response similar to the following are returned:

```
{
 "hasChildren": true,
 "name": "messageflows",
 "type": "messageFlows",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/messageflows",
 "properties": {},
 "descriptiveProperties": {},
 "active": {},
 "actions": {
 "available": {
 "start": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/messageflows/
start",
 "stop": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/messageflows/
stop"
 }
 },
 "children": [
 {
 "hasChildren": true,
 "name": "RequestService",
 "type": "messageFlow",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/messageflows/
RequestService"
 },
 {
 "hasChildren": true,
 "name": "ResponseService",
 "type": "messageFlow",
 "uri": "/apiv2/servers/ACESERV1/applications/HTTPInputApplication/messageflows/
ResponseService"
 }
 ],
 "links": []
}
```
Additionally, you can use the depth query parameter in the API call to obtain more information about the message flows. For example, use the following curl command:

curl -X GET http://hostname:port/apiv2/servers/*integrationServerName*/ applications/*applicationName*/messageflows?depth=2

# <span id="page-430-0"></span>*Displaying message flows in a REST API project*

#### **About this task**

You can display the message flows that are deployed to an integration server in a REST API project.

#### **Procedure**

Display the message flows.

GET http://hostname:port/apiv2/rest-apis/*rest-apiName*/messageflows

If the command is successful, an HTTP status code 200 and information about the message flows that are deployed in the REST API project, if any, are returned.

• For an integration server that is managed by an integration node:

```
GET http://hostname:port/apiv2/server/integrationServerName/rest-apis/rest-apiName/
messageflows
```
If the command is successful, an HTTP status code 200 and information about the message flows that are deployed in the REST API project, if any, are returned.

### <span id="page-431-0"></span>*Displaying message flows in an integration service project*

### **About this task**

You can display the message flows that are deployed to an integration server in an integration service project.

#### **Procedure**

Display the message flows.

• For an independent integration server:

GET http://hostname:port/apiv2/services/*integrationServiceName*/messageflows

If the command is successful, an HTTP status code 200 and information about the message flows that are deployed in the integration service project, if any, are returned.

• For an integration server that is managed by an integration node:

GET http://hostname:port/apiv2/servers/*integrationServerName*/services/*integrationServiceName*/ messageflows

If the command is successful, an HTTP status code 200 and information about the message flows that are deployed in the integration service project, if any, are returned.

# **Starting message flows by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to start message flows that are deployed to an integration server.

### **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- ["Administering](#page-428-0) message flows by using the administration REST API" on page 417

# **About this task**

This topic describes:

- "Starting all message flows in an [application"](#page-432-0) on page 421
- "Starting a specific message flow in an [application"](#page-433-0) on page 422
- "Starting all [message](#page-434-0) flows in a REST API project" on page 423
- "Starting a specific [message](#page-434-1) flow in a REST API project" on page 423
- "Starting all message flows in an [integration](#page-435-0) service project" on page 424

• "Starting a specific message flow in an [integration](#page-435-1) service project" on page 424

# <span id="page-432-0"></span>*Starting all message flows in an application*

# **About this task**

You can start all the message flows that are deployed to an integration server in an application.

# **Procedure**

Start the message flows.

• For an independent integration server:

POST http://hostname:port/apiv2/applications/*applicationName*/messageflows/start

For example, to start the message flows in application HTTPInputApplication, use the following curl command:

curl -X POST http://hostname:port/apiv2/applications/HTTPInputApplication/messageflows/start

If the command is successful, an HTTP status code 204 is returned. No response message is returned.

If the message flows are in a library:

POST http://hostname:port/apiv2/applications/*applicationName*/libraries/*libraryName*/ messageflows/start

For example, to start the message flows that are in the library called HTTPStaticLib that is associated with an application called HTTPInputApplication, use the following curl command:

curl -X POST http://hostname:port/apiv2/applications/HTTPInputApplication/libraries/ HTTPStaticLib/messageflows/start

If the command is successful, an HTTP status code 200 and response message OK are returned.

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/applications/*applicationName*/ messageflows/start

For example, to start the message flows in application HTTPInputApplication that is deployed on integration server ACESERV1, which is managed by an integration node, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/HTTPInputApplication/
messageflows/start
```
If the command is successful, an HTTP status code 204 is returned. No response message is returned.

If the message flows are in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/applications/applicationName/
libraries/libraryName/messageflows/start
```
For example, to start the message flows that are in the library called HTTPStaticLib associated with an application called HTTPInputApplication that is deployed on integration server ACESERV1, which is managed by an integration node, use the following curl command:

curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/HTTPInputApplication/ libraries/HTTPStaticLib/messageflows/start

# <span id="page-433-0"></span>*Starting a specific message flow in an application*

# **About this task**

You can start a specific message flow that is deployed to an integration server in an application.

# **Procedure**

Start a message flow.

• For an independent integration server:

```
POST http://hostname:port/apiv2/applications/applicationName/messageflows/messageFlowName/
start
```
For example, to start a message flow called RequestServiceFlow in an application called HTTPInputApplication, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/applications/HTTPInputApplication/messageflows/
RequestServiceFlow/start
```
If the command is successful, an HTTP status code 200 and response message OK are returned.

If the message flow is in a library:

POST http://hostname:port/apiv2/applications/*applicationName*/libraries/*libraryName*/ messageflows/*messageFlowName*/start

For example, to start a message flow called RequestServiceFlow that is in a library called HTTPStaticLib that is associated with an application called HTTPInputApplication, use the following curl command:

curl -X POST http://hostname:port/apiv2/applications/HTTPInputApplication/libraries/ HTTPStaticLib/messageflows/RequestServiceFlow/start

If the command is successful, an HTTP status code 200 and response message OK are returned.

• For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/applications/applicationName/
messageflows/messageFlowName/start
```
For example, to start a message flow called RequestServiceFlow in application HTTPInputApplication that is deployed on integration server ACESERV1, use the following curl command:

curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/HTTPInputApplication/ messageflows/RequestServiceFlow/start

If the command is successful, an HTTP status code 200 and response message OK are returned.

If the message flow is in a library:

POST http://hostname:port/apiv2/servers/*integrationServerName*/applications/*applicationName*/ libraries/*libraryName*/messageflows/*messageFlowName*/start

For example, to start a message flow called RequestServiceFlow that is in a library called HTTPStaticLib associated with an application called HTTPInputApplication that is deployed on integration server ACESERV1, use the following curl command:

curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/HTTPInputApplication/ libraries/HTTPStaticLib/messageflows/RequestServiceFlow/start

# <span id="page-434-0"></span>*Starting all message flows in a REST API project*

# **About this task**

You can start all the message flows that are deployed to an integration server in a REST API project.

# **Procedure**

Start the message flows.

• For an independent integration server:

POST http://hostname:port/apiv2/rest-apis/*rest-apiName*/messageflows/start

If the command is successful, an HTTP status code 204 is returned. No response message is returned.

If the message flows are in a library:

```
POST http://hostname:port/apiv2//rest-apis/rest-apiName/libraries/libraryName/messageflows/
start
```
If the command is successful, an HTTP status code 200 and response message OK are returned.

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/rest-apis/*rest-apiName*/ messageflows/start

If the command is successful, an HTTP status code 204 is returned. No response message is returned.

If the message flows are in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/rest-apis/rest-apiName/
libraries/libraryName/messageflows/start
```
If the command is successful, an HTTP status code 200 and response message OK are returned.

# <span id="page-434-1"></span>*Starting a specific message flow in a REST API project*

### **About this task**

You can start a specific message flow that is deployed to an integration server in a REST API project.

# **Procedure**

Start a message flow.

• For an independent integration server:

```
POST http://hostname:port/apiv2/rest-apis/rest-apiName/messageflows/messageFlowName/start
```
If the command is successful, an HTTP status code 200 and response message OK are returned.

If the message flow is in a library:

```
POST http://hostname:port/apiv2/rest-apis/rest-apiName/libraries/libraryName/
messageflows/messageFlowName/start
```
• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/rest-apis/*rest-apiName*/ messageflows/*messageFlowName*/start

If the command is successful, an HTTP status code 200 and response message OK are returned.

If the message flow is in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/rest-apis/rest-apiName/
libraries/libraryName/messageflows/messageFlowName/start
```
If the command is successful, an HTTP status code 200 and response message OK are returned.

#### <span id="page-435-0"></span>*Starting all message flows in an integration service project*

#### **About this task**

You can start all the message flows that are deployed to an integration server in an integration service project.

# **Procedure**

Start the message flows.

• For an independent integration server:

POST http://hostname:port/apiv2/services/*integrationServiceName*/messageflows/start

If the command is successful, an HTTP status code 204 is returned. No response message is returned.

If the message flows are in a library:

```
POST http://hostname:port/apiv2/services/integrationServiceName/libraries/libraryName/
messageflows/start
```
If the command is successful, an HTTP status code 200 and response message OK are returned.

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/ services/*integrationServiceName*/messageflows/start

If the command is successful, an HTTP status code 204 is returned. No response message is returned.

If the message flows are in a library:

POST http://hostname:port/apiv2/servers/*integrationServerName*/ services/*integrationServiceName*/libraries/*libraryName*/messageflows/start

If the command is successful, an HTTP status code 200 and response message OK are returned.

#### <span id="page-435-1"></span>*Starting a specific message flow in an integration service project*

#### **About this task**

You can start a specific message flow that is deployed to an integration server in an integration service project.

#### **Procedure**

Start the message flow.

POST http://hostname:port/apiv2/services/*integrationServiceName*/messageflows/*messageFlowName*/ start

If the command is successful, an HTTP status code 204 is returned. No response message is returned.

If the message flow is in a library:

POST http://hostname:port/apiv2/services/*integrationServiceName*/libraries/*libraryName*/ messageflows/*messageFlowName*/start

If the command is successful, an HTTP status code 200 and response message OK are returned.

• For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
services/integrationServiceName/messageflows/messageFlowName/start
```
If the command is successful, an HTTP status code 204 is returned. No response message is returned.

If the message flow is in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
services/integrationServiceName/libraries/libraryName/messageflows/messageFlowName/start
```
If the command is successful, an HTTP status code 200 and response message OK are returned.

# **Stopping message flows by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to stop message flows that are deployed to an integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- ["Administering](#page-428-0) message flows by using the administration REST API" on page 417

### **About this task**

This topic describes:

- "Stopping all message flows in an [application"](#page-436-0) on page 425
- "Stopping a specific message flow in an [application"](#page-437-0) on page 426
- ["Stopping](#page-438-0) all message flows in a REST API project" on page 427
- ["Stopping](#page-439-0) a specific message flow in a REST API project" on page 428
- "Stopping all message flows in an [integration](#page-440-0) service project" on page 429
- "Stopping a specific message flow in an [integration](#page-440-1) service project" on page 429

#### <span id="page-436-0"></span>*Stopping all message flows in an application*

#### **About this task**

You can stop all the message flows that are deployed to an integration server in an application.

### **Procedure**

Stop the message flows.

POST http://hostname:port/apiv2/applications/*applicationName*/messageflows/stop

For example, to stop the message flows in application HTTPInputApplication, use the following curl command:

curl -X POST http://hostname:port/apiv2/applications/HTTPInputApplication/messageflows/stop

If the command is successful, an HTTP status code 204 is returned. No response message is returned.

If the message flows are in a library:

POST http://hostname:port/apiv2/applications/*applicationName*/libraries/*libraryName*/ messageflows/stop

For example, to stop the message flows that are in the library called HTTPStaticLib that is associated with an application called HTTPInputApplication, use the following curl command:

curl -X POST http://hostname:port/apiv2/applications/HTTPInputApplication/libraries/ HTTPStaticLib/messageflows/stop

If the command is successful, an HTTP status code 200 and response message OK are returned.

• For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/applications/applicationName/
messageflows/stop
```
For example, to stop the message flows in application HTTPInputApplication that is deployed on integration server ACESERV1, which is managed by an integration node, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/HTTPInputApplication/
messageflows/stop
```
If the command is successful, an HTTP status code 204 is returned. No response message is returned.

If the message flows are in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/applications/applicationName/
libraries/libraryName/messageflows/stop
```
For example, to stop the message flows that are in the library called HTTPStaticLib associated with an application called HTTPInputApplication that is deployed on integration server ACESERV1, which is managed by an integration node, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/HTTPInputApplication/
libraries/HTTPStaticLib/messageflows/stop
```
If the command is successful, an HTTP status code 200 and response message OK are returned.

#### <span id="page-437-0"></span>*Stopping a specific message flow in an application*

#### **About this task**

You can stop a specific message flow that is deployed to an integration server in an application.

#### **Procedure**

Stop a message flow.

POST http://hostname:port/apiv2/applications/*applicationName*/messageflows/*messageFlowName*/ stop

For example, to stop a message flow called RequestServiceFlow in an application called HTTPInputApplication, use the following curl command:

curl -X POST http://hostname:port/apiv2/applications/HTTPInputApplication/messageflows/ RequestServiceFlow/stop

If the command is successful, an HTTP status code 200 and response message OK are returned.

If the message flow is in a library:

POST http://hostname:port/apiv2/applications/*applicationName*/libraries/*libraryName*/ messageflows/*messageFlowName*/stop

For example, to stop a message flow called RequestServiceFlow that is in a library called HTTPStaticLib that is associated with an application called HTTPInputApplication, use the following curl command:

curl -X POST http://hostname:port/apiv2/applications/HTTPInputApplication/libraries/ HTTPStaticLib/messageflows/RequestServiceFlow/stop

If the command is successful, an HTTP status code 200 and response message OK are returned.

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/applications/*applicationName*/ messageflows/*messageFlowName*/stop

For example, to stop a message flow called RequestServiceFlow in application HTTPInputApplication that is deployed on integration server ACESERV1, use the following curl command:

curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/HTTPInputApplication/ messageflows/RequestServiceFlow/stop

If the command is successful, an HTTP status code 200 and response message OK are returned.

If the message flow is in a library:

POST http://hostname:port/apiv2/servers/*integrationServerName*/applications/*applicationName*/ libraries/*libraryName*/messageflows/*messageFlowName*/stop

For example, to stop a message flow called RequestServiceFlow that is in a library called HTTPStaticLib associated with an application called HTTPInputApplication that is deployed on integration server ACESERV1, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/HTTPInputApplication/
libraries/HTTPStaticLib/messageflows/RequestServiceFlow/stop
```
If the command is successful, an HTTP status code 200 and response message OK are returned.

# <span id="page-438-0"></span>*Stopping all message flows in a REST API project*

#### **About this task**

You can stop all the message flows that are deployed to an integration server in a REST API project.

#### **Procedure**

Stop the message flows.

POST http://hostname:port/apiv2/rest-apis/*rest-apiName*/messageflows/stop

If the command is successful, an HTTP status code 204 is returned. No response message is returned. If the message flows are in a library:

```
POST http://hostname:port/apiv2//rest-apis/rest-apiName/libraries/libraryName/messageflows/
stop
```
If the command is successful, an HTTP status code 200 and response message OK are returned.

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/rest-apis/*rest-apiName*/ messageflows/stop

If the command is successful, an HTTP status code 204 is returned. No response message is returned.

If the message flows are in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/rest-apis/rest-apiName/
libraries/libraryName/messageflows/stop
```
If the command is successful, an HTTP status code 200 and response message OK are returned.

### <span id="page-439-0"></span>*Stopping a specific message flow in a REST API project*

### **About this task**

You can stop a specific message flow that is deployed to an integration server in a REST API project.

# **Procedure**

Stop a message flow.

• For an independent integration server:

POST http://hostname:port/apiv2/rest-apis/*rest-apiName*/messageflows/*messageFlowName*/stop

If the command is successful, an HTTP status code 204 is returned. No response message is returned.

If the message flow is in a library:

```
POST http://hostname:port/apiv2/rest-apis/rest-apiName/libraries/libraryName/
messageflows/messageFlowName/stop
```
If the command is successful, an HTTP status code 200 and response message OK are returned.

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/rest-apis/*rest-apiName*/ messageflows/*messageFlowName*/stop

If the command is successful, an HTTP status code 204 is returned. No response message is returned.

If the message flow is in a library:

POST http://hostname:port/apiv2/servers/*integrationServerName*/rest-apis/*rest-apiName*/ libraries/*libraryName*/messageflows/*messageFlowName*/stop

# <span id="page-440-0"></span>*Stopping all message flows in an integration service project*

# **About this task**

You can stop all the message flows that are deployed to an integration server in an integration service project.

# **Procedure**

Stop the message flows.

• For an independent integration server:

POST http://hostname:port/apiv2/services/*integrationServiceName*/messageflows/stop

If the command is successful, an HTTP status code 204 is returned. No response message is returned.

If the message flows are in a library:

POST http://hostname:port/apiv2/services/*integrationServiceName*/libraries/*libraryName*/ messageflows/stop

If the command is successful, an HTTP status code 200 and response message OK are returned.

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/ services/*integrationServiceName*/messageflows/stop

If the command is successful, an HTTP status code 204 is returned. No response message is returned.

If the message flows are in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
services/integrationServiceName/libraries/libraryName/messageflows/stop
```
If the command is successful, an HTTP status code 200 and response message OK are returned.

# <span id="page-440-1"></span>*Stopping a specific message flow in an integration service project*

### **About this task**

You can stop a specific message flow that is deployed to an integration server in an integration service project.

# **Procedure**

Stop the message flow.

• For an independent integration server:

```
POST http://hostname:port/apiv2/services/integrationServiceName/messageflows/messageFlowName/
stop
```
If the command is successful, an HTTP status code 204 is returned. No response message is returned.

If the message flow is in a library:

```
POST http://hostname:port/apiv2/services/integrationServiceName/libraries/libraryName/
messageflows/messageFlowName/stop
```
• For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
services/integrationServiceName/messageflows/messageFlowName/stop
```
If the command is successful, an HTTP status code 204 is returned. No response message is returned.

If the message flow is in a library:

```
POST http://hostname:port/apiv2/servers/integrationServerName/
services/integrationServiceName/libraries/libraryName/messageflows/messageFlowName/stop
```
If the command is successful, an HTTP status code 200 and response message OK are returned.

# **Tearing down a message flow by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to tear down named message flows that are deployed to an integration server. The message flow to tear down must already be deployed on the integration server.

# **Before you begin**

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- ["Administering](#page-428-0) message flows by using the administration REST API" on page 417

# **About this task**

The action of tearing down terminates all connections and threads that are associated with the message flow. The message flow remains in the runtime image of the integration server and can be restarted by using a start action without the need to redeploy. There is no need to stop and restart the integration server to restart the message flow.

This topic describes:

- "Tearing down a message flow in an [application"](#page-441-0) on page 430
- "Tearing down a [message](#page-442-0) flow in a REST API project" on page 431
- "Tearing down a message flow in an [integration](#page-442-1) service project " on page 431

# <span id="page-441-0"></span>*Tearing down a message flow in an application*

# **About this task**

You can tear down a message flow that is deployed to an integration server in an application.

# **Procedure**

Tear down a message flow.

• For an independent integration server:

```
POST http://hostname:port/apiv2/applications/applicationName/messageflows/messageFlowName/
teardown
```
For example, to tear down the message flow called RequestServiceFlow in application HTTPInputApplication, use the following curl command:

curl -X POST http://hostname:port/apiv2/applications/HTTPInputApplication/messageflows/ RequestServiceFlow/teardown

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/applications/*applicationName*/ messageflows/*messageFlowName*/teardown

For example, to tear down the message flow called RequestServiceFlow in application HTTPInputApplication deployed to integration server ACESERV1, which is managed by an integration node, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/servers/ACESERV1/applications/HTTPInputApplication/
messageflows/RequestServiceFlow/teardown
```
If the command is successful, an HTTP status code 200 and response message OK are returned.

# <span id="page-442-0"></span>*Tearing down a message flow in a REST API project*

# **About this task**

You can tear down a message flow that is deployed to an integration server in a REST API project.

# **Procedure**

Tear down a message flow.

• For an independent integration server:

POST http://hostname:port/apiv2/rest-apis/*rest-apiName*/messageflows/*messageFlowName*/teardown

If the command is successful, an HTTP status code 200 and response message OK are returned.

• For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/rest-apis/rest-apiName/
messageflows/messageFlowName/teardown
```
If the command is successful, an HTTP status code 200 and response message OK are returned.

# <span id="page-442-1"></span>*Tearing down a message flow in an integration service project*

### **About this task**

You can tear down a message flow that is deployed to an integration server in an integration service project.

# **Procedure**

Tear down a message flow.

• For an independent integration server:

```
POST http://hostname:port/apiv2/services/integrationServiceName/messageflows/messageFlowName/
teardown
```
If the command is successful, an HTTP status code 200 and response message OK are returned.

• For an integration server that is managed by an integration node:

```
POST /apiv2/servers/integrationServerName/services/integrationServiceName/
messageflows/messageFlowName/teardown
```
# <span id="page-443-0"></span>**Using resources statistics through the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to administer the collection of resource statistics on an integration server.

# **About this task**

Use the administration REST API to perform the following tasks:

- Display the properties that relate to the collection of resource statistics.
- Update the properties that relate to the collection of resource statistics.
- Start collecting resource statistics.
- Stop collecting resource statistics.

The REST API classes and methods are described in the App Connect Enterprise REST API V2 specification, which you can view in a browser, on GitHub, or in the documentation that is provided as part of your App Connect Enterprise installation. For more information on how to access this information, see "Managing resources by using the [administration](#page-345-0) REST API" on page 334.

# <span id="page-443-1"></span>**Displaying the properties that relate to resource statistics collection by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to display the properties that relate to resource statistics collection on an integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using resources statistics through the [administration](#page-443-0) REST API" on page 432

# **Procedure**

Use one of the following REST API methods to query the resource statistics properties of an integration server.

• For an independent integration server:

GET http://hostname:port/apiv2/statistics/resource-stats

For example, use the following curl command:

curl -X GET http://hostname:port/apiv2/statistics/resource-stats

```
{
 "hasChildren": false,
 "name": "resource-stats",
 "type": "resourceStats",
 "uri": "/apiv2/statistics/resource-stats",
 "properties": {
 "name": "Resource",
 "outputFormat": "inherit",
 "reportingOn": true,
 "type": "Resource"
 },
 "descriptiveProperties": {},
 "active": {
 "reportingOn": true
 },
 "actions": {
 "unavailable": {
```

```
 "start-collection": "/apiv2/statistics/resource-stats/start-collection"
 },
 "available": {
 "stop-collection": "/apiv2/statistics/resource-stats/stop-collection"
 }
 },
 "children": {},
 "links": []
}
```
• For an integration server that is managed by an integration node:

GET http://hostname:port/apiv2/servers/*integrationServerName*/statistics/resource-stats

For example, to display the resource statistics properties on integration server ACESERV1, which is managed by an integration node, use the following curl command:

curl -X GET http://hostname:port/apiv2/servers/ACESERV1/statistics/resource-stats

If the command is successful, an HTTP status code 200 and a response similar to the following are returned.:

```
{
 "hasChildren": false,
 "name": "resource-stats",
 "type": "resourceStats",
 "uri": "/apiv2/servers/ACESERV1/statistics/resource-stats",
 "properties": {
 "name": "Resource",
 "outputFormat": "inherit",
 "reportingOn": true,
 "type": "Resource"
 },
 "descriptiveProperties": {},
 "active": {
 "reportingOn": true
 },
 "actions": {
 "unavailable": {
 "start-collection": "/apiv2/servers/ACESERV1/statistics/resource-stats/start-
collection"
 },
 "available": {
 "stop-collection": "/apiv2/servers/ACESERV1/statistics/resource-stats/stop-collection"
 }
 },
 "children": {},
 "links": []
}
```
# **Updating properties that relate to resource statistics collection by using the administation REST API**

You can use the IBM App Connect Enterprise administration REST API to update and persist the resource statistics properties for an integration server dynamically, without having to restart the integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using resources statistics through the [administration](#page-443-0) REST API" on page 432

### **About this task**

You can dynamically update the properties that relate to resource statistics collection by using the PATCH verb in the administration REST API. Updates that are made by using the PATCH verb are persisted in the overrides subdirectory of the integration server's working directory, which means that the updates are not lost if the integration server is stopped.

Use one of the following REST API methods to update the resource statistics properties of an integration server.

• For an independent integration server:

PATCH http://hostname:port/apiv2/statistics/resource-stats

For example, use the following curl command:

curl -X PATCH http://hostname:port/apiv2/statistics/resource-stats

The following example shows how to enable and persist a value of false on the **reportingOn** property. Setting **reportingOn** to false turns resource statistics off.

```
curl -X PATCH -H 'accept:application/json' -H 'content-type:application/json' http://
localhost:port/apiv2/statistics/resource-stats -d '{ "properties": { "reportingOn": "false"
 }}'
```
If the command is successful, an HTTP status code 204 is returned.

You can verify the successful setting of the property by issuing a GET API call as described in "Displaying the properties that relate to resource statistics collection by using the [administration](#page-443-1) REST API" on [page](#page-443-1) 432, or by looking in the server.conf.yaml file in the overrides subdirectory of the integration server's working directory to see that the modified value is persisted.

• For an integration server that is managed by an integration node:

PATCH http://hostname:port/apiv2/servers/*integrationServerName*/statistics/resource-stats

For example, to enable and persist a value of false on the **reportingOn** property on integration server ACESERV1, which is managed by an integration node:

```
curl -X PATCH -H 'accept:application/json' -H 'content-type:application/json' http://
hostname:port/apiv2/servers/ACESERV1/statistics/resource-stats -d '{ "properties":
 { "reportingOn": "false" }}'
```
If the command is successful, an HTTP status code 204 is returned.

You can verify the successful setting of the property by issuing a GET API call as described in "Displaying the properties that relate to resource statistics collection by using the [administration](#page-443-1) REST API" on [page](#page-443-1) 432 , or by looking in the server.conf.yaml file in the overrides subdirectory to see that the modified value is persisted.

# **Starting resource statistics collection by using the administation REST API**

You can use the IBM App Connect Enterprise administration REST API to start the collection of resource statistics for an integration server.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using resources statistics through the [administration](#page-443-0) REST API" on page 432

### **Procedure**

Use one of the following REST API methods to start resource statistics collection on an integration server.

POST http://hostname:port/apiv2/statistics/resource-stats/start-collection

For example, use the following curl command:

curl -X POST http://hostname:port/apiv2/statistics/resource-stats/start-collection

If the command is successful, an HTTP status code 200 is returned.

You can verify that resource statistics collection has started by issuing a GET API call as described in "Displaying the properties that relate to resource statistics collection by using the [administration](#page-443-1) [REST](#page-443-1) API" on page 432; the value of the **reportingOn** property is true when resource statistics collection is started.

• For an integration server that is managed by an integration node:

```
POST http://hostname:port/apiv2/servers/integrationServerName/statistics/resource-stats/
start-collection
```
For example, to start resource statistics collection on integration server ACESERV1, which is managed by an integration node:

```
curl -X POST http://hostname:port/apiv2/servers/ACESERV1/statistics/resource-stats/start-
collection
```
If the command is successful, an HTTP status code 200 is returned.

You can verify that resource statistics collection has started by issuing a GET API call as described in "Displaying the properties that relate to resource statistics collection by using the [administration](#page-443-1) [REST](#page-443-1) API" on page 432; the value of the **reportingOn** property is true when resource statistics collection is started.

# **Stopping resource statistics collection by using the administation REST API**

You can use the IBM App Connect Enterprise administration REST API to stop the collection of resource statistics for an integration server.

#### **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- "Using resources statistics through the [administration](#page-443-0) REST API" on page 432

#### **Procedure**

Use one of the following REST API methods to stop resource statistics collection on an integration server.

• For an independent integration server:

POST http://hostname:port/apiv2/statistics/resource-stats/stop-collection

For example, use the following curl command:

curl -X POST http://hostname:port/apiv2/statistics/resource-stats/stop-collection

If the command is successful, an HTTP status code 200 is returned.

You can verify that resource statistics collection has stopped by issuing a GET API call as described in "Displaying the properties that relate to resource statistics collection by using the [administration](#page-443-1) [REST](#page-443-1) API" on page 432; the value of the **reportingOn** property is false when resource statistics collection is stopped.

• For an integration server that is managed by an integration node:

POST http://hostname:port/apiv2/servers/*integrationServerName*/statistics/resource-stats/stopcollection

For example, to stop resource statistics collection on integration server ACESERV1, which is managed by an integration node:

curl -X POST http://hostname:port/apiv2/servers/ACESERV1/statistics/resource-stats/stopcollection

If the command is successful, an HTTP status code 200 is returned.

You can verify that resource statistics collection has stopped by issuing a GET API call as described in "Displaying the properties that relate to resource statistics collection by using the [administration](#page-443-1) [REST](#page-443-1) API" on page 432; the value of the **reportingOn** property is false when resource statistics collection is stopped.

# <span id="page-447-0"></span>**Setting message flow user-defined properties at run time by using the administration REST API**

You can change the behavior of a message flow at run time by using the IBM App Connect Enterprise administration REST API to modify the values of user-defined properties on the message flow.

# **Before you begin**

Read the following topics:

- "Managing resources by using the [administration](#page-345-0) REST API" on page 334
- ["User-defined](#page-580-0) properties" on page 569

# **About this task**

When a message flow node references a user-defined property, it searches these levels of the message flow:

- If the message flow has the user-defined property named as a dynamic UDP override, this takes precedence over any other definitions.
- If the message flow node is in a subflow, and the subflow has the named user-defined property, this is used.
- If the message flow has the named user-defined property, this is used.
- If the integration server has the named user-defined property, this is used.

You can use the administration REST API to apply and remove user-defined property overrides. These overrides are not persistent, which means that they must be reapplied after the integration server is restarted.

The following REST API methods are provided for applying and removing user-defined property overrides:

- HTTP POST to /apiv2/servers/{server}/applications/{application}/messageflows/ {messageflow}/apply-global-udp-override?name=NAME&value=VALUE&type=TYPE
- HTTP POST to /apiv2/servers/{server}/applications/{application}/messageflows/ {messageflow}/remove-global-udp-override?name=NAME

The REST API classes and methods are described in the App Connect Enterprise REST API V2 specification, which you can view in a browser by specifying the address of your integration node or server, followed by the administration REST API port, and then /apidocs. For example, to display the REST API specification for an integration server, enter a URL as shown in the following example (specifying either http or https):

https://green.company.com:7600/apidocs

where green.company.com is the address of the integration server, and 7600 is the admin REST API port specified in the server.conf.yaml file.

The REST API specification is also provided with your installation of App Connect Enterprise, in the following directories:

- *install\_dir*\server\nodejs\node\_modules\@ibm-app-connect\ace-admin-server \node\_modules\@ibm-app-connect\ace-admin-api\docs\server
- *install\_dir*\server\nodejs\node\_modules\@ibm-app-connect\ace-admin-server \node\_modules\@ibm-app-connect\ace-admin-api\docs\node

where *install\_dir* is the directory in which App Connect Enterprise is installed.

See the following topics for more information about setting user-defined property overrides:

- "Applying a [user-defined](#page-448-0) property override" on page 437
- "Removing a [user-defined](#page-449-0) property override" on page 438
- "Example: setting [user-defined](#page-450-0) property overrides" on page 439

# <span id="page-448-0"></span>**Applying a user-defined property override**

You can apply a user-defined property override by using the IBM App Connect Enterprise administration REST API.

# **Before you begin**

Read the following topics:

- ["User-defined](#page-580-0) properties" on page 569
- "Setting message flow user-defined properties at run time by using the [administration](#page-447-0) REST API" on [page](#page-447-0) 436

# **About this task**

You can use the apply-global-udp-override method to create an override value for a named userdefined property. When an override value is created, the value is seen anywhere that the user-defined property is referenced in the message flow, both in the main flow and in subflows, including:

- ESQL: DECLARE myVar EXTERNAL datatype defaultValue
- Java: MbNode.getUserDefinedAttribute()
- .NET: NBNode::GetUserDefinedProperty
- Mapping node access to user defined properties

User-defined property overrides are not persistent, which means that they must be reapplied after the integration node or server is restarted.

The apply-global-udp-override action takes the following query parameters:

| Parameter | Description                                                                                                                                                  |
|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| name*     | The<br>name<br>of<br>the<br>user-defined<br>property<br>for<br>which<br>an<br>override<br>is<br>to<br>be<br>applied.<br>This<br>parameter<br>is<br>required. |

| Parameter | Description                                                                                                                                                                                                                                                                             |
|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| value     | The<br>value<br>of<br>the<br>user-defined<br>property<br>override.                                                                                                                                                                                                                      |
|           | If<br>the<br>value<br>includes<br>characters<br>that<br>are<br>not<br>supported<br>in<br>REST<br>URIs,<br>these<br>characters<br>must<br>be<br>URI<br>encoded.<br>For<br>example,<br>a<br>space<br>in<br>a<br>value<br>must<br>be<br>encoded<br>as<br>%20.                              |
|           | This<br>parameter<br>is<br>optional;<br>if<br>it<br>is<br>not<br>supplied,<br>the<br>default<br>for<br>the<br>datatype<br>is<br>used.                                                                                                                                                   |
| type      | The<br>datatype<br>of<br>the<br>user-defined<br>property<br>override<br>(matching<br>ESQL<br>datatypes).                                                                                                                                                                                |
|           | This<br>parameter<br>is<br>optional;<br>if<br>it<br>is<br>omitted,<br>the<br>datatype<br>of<br>the<br>existing<br>override<br>is<br>used.<br>If<br>this<br>parameter<br>is<br>omitted<br>and<br>there<br>is<br>no<br>existing<br>override,<br>CHARACTER<br>is<br>used<br>by<br>default. |

The following examples show how to use the apply-global-udp-override method:

apiv2/applications/UDPAPP/messageflows/FLOWWITHUDP/apply-global-udp-override? name=myCharUDP&value=NewValue&type=CHARACTER

apiv2/applications/UDPAPP/messageflows/FLOWWITHUDP/apply-global-udp-override? name=myBoolUDP&value=TRUE&type=BOOLEAN

apiv2/applications/UDPAPP/messageflows/FLOWWITHUDP/apply-global-udp-override? name=myIntUDP&value=350&type=INTEGER

apiv2/applications/UDPAPP/messageflows/FLOWWITHUDP/apply-global-udp-override? name=myCharUDP&value=NewValue

```
apiv2/applications/UDPAPP/messageflows/FLOWWITHUDP/apply-global-udp-override?
name=myCharUDP&value=New%20Value%20with%20spaces
```
For more information about how to set user-defined property overrides, see ["Example:](#page-450-0) setting userdefined property [overrides"](#page-450-0) on page 439.

You can also remove a user-defined property override by using the IBM App Connect Enterprise administration REST API, as described in "Removing a [user-defined](#page-449-0) property override" on page 438.

# <span id="page-449-0"></span>**Removing a user-defined property override**

You can remove a user-defined property override by using the IBM App Connect Enterprise administration REST API.

# **Before you begin**

Read the following topics:

- ["User-defined](#page-580-0) properties" on page 569
- "Setting message flow user-defined properties at run time by using the [administration](#page-447-0) REST API" on [page](#page-447-0) 436

# **About this task**

You can use the remove-global-udp-override method to remove an override value for a named user-defined property.

The remove-global-udp-override action takes the following query parameters:

| Parameter | Description                                                                                                                                                                                                                                        |
|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| name*     | The<br>name<br>of<br>the<br>user-defined<br>property<br>for<br>which<br>an<br>override<br>is<br>to<br>be<br>removed.<br>This<br>parameter<br>is<br>required.                                                                                       |
|           | This<br>parameter<br>must<br>match<br>the<br>name<br>of<br>the<br>override<br>that<br>was<br>used<br>on<br>the<br>apply-global<br>udp-override<br>method<br>when<br>the<br>override<br>was<br>created.                                             |
|           | When<br>an<br>override<br>has<br>been<br>removed,<br>the<br>message<br>flow<br>reverts<br>to<br>the<br>value<br>that<br>was<br>defined<br>in<br>the<br>deployed<br>message<br>flow<br>definitions,<br>before<br>any<br>override<br>was<br>applied. |

You can also use the administration REST API to apply a user-defined property override, as described in "Applying a [user-defined](#page-448-0) property override" on page 437.

For more information about how to set user-defined property overrides, see ["Example:](#page-450-0) setting userdefined property [overrides"](#page-450-0) on page 439.

# <span id="page-450-0"></span>**Example: setting user-defined property overrides**

You can change the behavior of a message flow at run time by using the IBM App Connect Enterprise administration REST API to modify the values of user-defined properties on the message flow.

# **Before you begin**

Read the following topics:

- "Setting message flow user-defined properties at run time by using the [administration](#page-447-0) REST API" on [page](#page-447-0) 436
- ["User-defined](#page-580-0) properties" on page 569

# **About this task**

In this example, the User Defined Properties tab in the IBM App Connect Enterprise Toolkit shows the default value of a user-defined property called MyUserDefinedProperty1, which is Default:

| ▤ Example_UDPs.msgflow 採<br>User Defined Properties            |                                                                       |   |  |  |
|----------------------------------------------------------------|-----------------------------------------------------------------------|---|--|--|
| User Property Hierarchy<br>ि<br>11<br>X                        | Details<br>View and edit the item selected in the property hierarchy. |   |  |  |
| 圈 Example_UDPs<br>V<br>TE Basic<br>V<br>MyUserDefinedProperty1 | String<br>Type<br>  Default<br>Default Value<br>Mandatory             | > |  |  |
| Graph   User Defined Properties                                |                                                                       |   |  |  |

The value assigned to the property before deploying the message flow is then set to Ben:

| ▦ Example_UDPs.msgflow 〖                                    |  |  |  |   |
|-------------------------------------------------------------|--|--|--|---|
| ூ<br>ு<br>Flow Exerciser: ■ 编 11<br>Palette<br><            |  |  |  | A |
| 2 100<br>A                                                  |  |  |  |   |
| Favorites<br>- 22 2-<br>DITER                               |  |  |  |   |
| II  B<br>GIBM MQ                                            |  |  |  |   |
| Compute<br>HTTP Reply<br>HTTP Input<br>C MOTT<br>>          |  |  |  |   |
| Graph User Defined Properties                               |  |  |  |   |
| Properties                                                  |  |  |  |   |
| ® Default Values for Message Flow Properties - Example_UDPs |  |  |  |   |
| Description                                                 |  |  |  |   |
| Basic<br>MyUserDefinedProperty1<br>Ben                      |  |  |  |   |
| Monitoring                                                  |  |  |  |   |

This message flow uses a simple ESQL instruction to assign the current value of the user-defined property to an output JSON message, which is sent as an HTTP reply from the message flow:

When this message has been deployed, you can query the current value of the user-defined property and apply a new value to it, by using a simple HTTP client program such as Curl:

![](_page_451_Picture_4.jpeg)

For information about applying and removing user-defined property overrides, see ["Applying](#page-448-0) a userdefined property [override"](#page-448-0) on page 437 and "Removing a [user-defined](#page-449-0) property override" on page 438.

For more information about using the administration REST API, see ["Managing](#page-345-0) resources by using the [administration](#page-345-0) REST API" on page 334.

# <span id="page-451-0"></span>**Updating the HTTPS Connector resource manager by using the administration REST API**

You can use the IBM App Connect Enterprise administration REST API to query and update resource managers that are available to the integration server. This topic describes how to use the administration REST API to update the HTTPS Connector integration server resource manager with particular focus on reloading the inbound security certificate.

# **Before you begin**

Read the following topic:

• "Managing resources by using the [administration](#page-345-0) REST API" on page 334

# **About this task**

When receiving secured inbound connections over HTTPS, integration servers use the HTTPS Connector resource manager. You can query and update the HTTPS Connector resource manager by using the App Connect Enterprise administration REST API. You do not have to restart the integration server for such updates to take effect.

There are a number of situations that might require updates to the properties of the HTTPS Connector resource manager in an integration server. You can dynamically update the properties in question by using the PATCH verb in the administration REST API. Updates that are made by using the PATCH verb are persisted in the overrides sub-directory of the integration server working directory meaning that, if the integration server is restarted, the updates are not lost.

This topic describes:

- "Querying the available resource managers of an [integration](#page-452-0) server " on page 441
- "Querying the properties of the HTTPS [Connector](#page-452-1) resource manager " on page 441
- ["Dynamically](#page-453-0) updating the properties of the HTTPS Connector resource manager " on page 442
- ["Dynamically](#page-454-0) loading a new server certificate by reusing the same keystore file " on page 443

# <span id="page-452-0"></span>**Querying the available resource managers of an integration server**

# **Procedure**

Use one of the following REST API methods to query the available resource managers of an integration server.

• For an independent integration server:

GET http://hostname:port/apiv2/resource-managers

• For a managed integration server:

```
GET http://hostname:port/apiv2/servers/{server}/resource-managers
```
# <span id="page-452-1"></span>**Querying the properties of the HTTPS Connector resource manager**

# **Procedure**

Use one of the following REST API methods to query the properties of the HTTPS Connector resource manager.

```
GET http://hostname:port/apiv2/resource-managers/https-connector
```
For example, use the curl command:

curl -X GET http://hostname:port/apiv2/resource-managers/https-connector

A response similar to the following is returned:

```
{"hasChildren":false,"name":"https-connector","type":"resourceManager","uri":"/apiv2/
resource-managers/https-connector",
"properties":
{"AutoRespondToHTTPHEADRequests":false,"CORSAllowCredentials":false,"CORSAllowHeaders":"Accept,Accept-
Language,
Content-Language,Content-
Type","CORSAllowMethods":"GET,HEAD,POST,PUT,PATCH,DELETE,OPTIONS","CORSAllowOrigins":"*",
"CORSEnabled":false,"CORSExposeHeaders":"Content-Type","CORSMaxAge":-1,"CipherSpec":"!
RC4+RSA:HIGH:+MEDIUM:+LOW",
"ConnBacklog":100,"EnableLookups":true,"EnableTLSTrace":false,"IWATimeout":300,"IntegratedWindowsAuthentication":"",
"KeyAlias":"","KeyPassword":"********","KeystoreFile":"","KeystorePassword":"********","KeystoreType":"JKS",
"ListenerAddress":"0.0.0.0","ListenerPort":7843,"ListenerThreads":-1,"MaxConnections":-1,"MaxKeepAliveRequests":-1,
"MaxPostSize":-1,"QueueCapacity":1000,"ReqClientAuth":false,"ServerName":"","TLSCertVerifyDepth":100,"TLSContextTimeout":300,
"TLSProtocols":"","TimeoutSweepInterval":20,"TruststoreFile":"","TruststorePassword":"********","TruststoreType":"JKS",
"name":"HTTPSConnector","type":"Policy"},"descriptiveProperties":
{"className":"HTTPSConnector","isDynamic":"true",
"policyType":"HTTPSConnector"},"active":
{"ListenerPort":-1,"serverRestartRequired":false},"actions":{"available":{"refresh-tls-
config":
"/apiv2/resource-managers/https-connector/refresh-tls-config"}},"children":{},"links":[]}
```
• For a managed integration server:

GET http://hostname:port/apiv2/servers/{server}/resource-managers/https-connector

For example, use the curl command:

curl -X GET http://hostname:port/apiv2/servers/{server}/resource-managers/https-connector

# <span id="page-453-0"></span>**Dynamically updating the properties of the HTTPS Connector resource manager**

#### **Procedure**

Use one of the following REST API methods to dynamically update the properties of the HTTPS Connector resource manager.

Being able to dynamically update these properties, in particular **KeystoreFile** is useful in the situation where you are using certificate authorities that refresh their certificates on a frequent basis but you do not want to restart the integration server whenever the refresh occurs.

Updates take effect on the first inbound connection following the update; preexisting connections retain the original configuration. You do not have to restart the integration server for the changes to take effect.

You can update the following HTTPS Connector resource manager properties:

- **KeyAlias**
- **KeystoreFile** you can specify the path to an updated inbound server certificate without the need to restart the integration server for the certificate to be applied on subsequent inbound connections.
- **KeystorePassword**
- **KeystoreType**
- **TruststoreFile**
- **TruststorePassword**
- **TruststoreType**

For more information about these parameters, see Integration server HTTP listener parameters (SOAP and HTTP nodes).

• For example, to update the **KeyAlias**, **KeystoreFile**, **KeystorePassword**, and **KeystoreType** properties for the HTTPS Connector resource manager for an independent integration server, use the following curl command with the PATCH verb:

```
curl -X PATCH -H "Content-Type: application/json" http://hostname:port/apiv2/resource-
managers/https-connector 
-d "{\"properties\": {\"KeyAlias\":\"server1cert\",\"KeystoreFile\": \"C:\\temp\
\myserver_keystore.p12\",\
"KeystorePassword\": \"server::keystorePass\",\"KeystoreType\": \"p12\"}}"
```
• For a managed integration server, to update the same properties for the HTTPS Connector resource manager for a managed integration server, use the following curl command with the PATCH verb:

```
curl -X PATCH -H "Content-Type: application/json" http://hostname:port/apiv2/servers/
{server}/resource-managers/https-connector 
-d "{\"properties\": {\"KeyAlias\":\"server1cert\",\"KeystoreFile\": \"C:\\temp\
\myserver_keystore.p12\",\"KeystorePassword\": \
"server::keystorePass\",\"KeystoreType\": \"p12\"}}"
```
If the command is successful, an HTTP status code 204 is returned. You can see the updated values in theoverrides sub-directory of the integration server working directory.

# <span id="page-454-0"></span>**Dynamically loading a new server certificate by reusing the same keystore file**

# **About this task**

You can reuse the same keystore file but with a different value for the server security certificate to refresh the server certificate to be used by the integration server without having to restart the integration server. Instead of updating the server certificate by using the PATCH verb in the REST API, as described in ["Dynamically](#page-453-0) updating the properties of the HTTPS Connector resource manager " on page 442, you must use the POST method to load a new server certificate that you have defined in a certificate file with the same name as one that you have previously used.

# **Procedure**

Use the following commands to refresh the integration server TLS configuration, including the updated server certificate value in the reused certificate file.

Updates take effect on the first inbound connection following the update. You do not have to restart the integration server for the changes to take effect.

• For example, to ensure the use of an updated server certificate specified in a reused certificate file for an independent integration server, use the following curl command:

```
curl -X POST http://hostname:port/apiv2/resource-managers/https-connector/refresh-tls-config
```
• For a managed integration server:

```
curl -X POST http://hostname:port/apiv2/servers/{server}/resource-managers/https-connector/
refresh-tls-config
```
If the command is successful, an HTTP status code 200 is returned.

# <span id="page-455-0"></span>**Managing resources by using the IBM Integration API**

Develop Java applications that use the IBM Integration API to manage integration nodes, integration servers, and their associated resources.

# **Before you begin**

Understand how you can use the IBM Integration API to manage the resources associated with your integration nodes and servers. For more information, see #unique\_95.

Samples are provided to demonstrate typical IBM Integration API scenarios. Run and explore the samples to learn about what you can do with the IBM Integration API; for more information, see ["The](#page-478-0) IBM [Integration](#page-478-0) API samples" on page 467.

# **About this task**

You can use the IBM Integration API to develop administrative applications or to develop message flows.

To develop administrative applications that run tasks in your integration nodes and servers, see the following information:

- Configuring the [environment](#page-455-1)
- ["Connecting](#page-458-0) to an integration node from a custom integration application" on page 447
- Navigating [integration](#page-460-0) node and integration node resources
- [Deploying](#page-463-0) resources
- "Managing integration nodes by using [JavaCompute](#page-465-0) nodes" on page 454

# **Results**

When you have created your applications, test their operation in your test environment. Check the results of the operations that the programs have performed by using the Deployment Log view.

# **What to do next**

When you have written and tested your applications, distribute them to the computers from which you want your administrators to perform the tasks that you have developed.

# <span id="page-455-1"></span>**Configuring an environment for developing and running custom integration applications**

Prepare the environment in which you want to run your custom integration applications.

# **Before you begin**

To develop and run Java applications that use the IBM Integration API, you must install the following prerequisite software in your local computer environment:

• An IBM Java Development Kit (JDK) at a supported Java level. Java support is defined in the IBM App Connect Enterprise system requirements; see IBM App Connect Enterprise system [requirements](https://www.ibm.com/support/pages/node/6456781).

IBM App Connect Enterprise does not supply a JDK; you must acquire and install a suitable product yourself.

You must use an IBM JDK to develop custom integration applications and an IBM Java Runtime Environment (JRE) to run these applications.

# **About this task**

Follow the instructions for the appropriate environment:

• "Configuring the [command-line](#page-456-0) environment to run custom integration applications" on page 445

• "Configuring the Eclipse environment to run custom integration [applications"](#page-457-0) on page 446

You can also run custom integration applications, and therefore control one or more integration node components, from computers on which you have not installed IBM App Connect Enterprise. For more information, see "Configuring [environments](#page-457-1) without IBM App Connect Enterprise installed" on page [446](#page-457-1).

# <span id="page-456-0"></span>**Configuring the command-line environment to run custom integration applications**

Use the command line on your computers to configure the environment to run your custom integration applications.

# **About this task**

To run your custom integration applications with your chosen operating system, you must update the CLASSPATH environment variable:

# **Procedure**

1. Add the IBM Integration API JAR files to your CLASSPATH. To add the JAR files to your CLASSPATH:

• On Linux and UNIX:

```
export CLASSPATH = $CLASSPATH%;$install_dir/server/classes/IntegrationAPI.jar:
$install_dir/common/jackson/lib/jackson-annotations-2.9.8.jar:
$install_dir/common/jackson/lib/jackson-core-2.9.8.jar:
$install_dir/common/jackson/lib/jackson-databind-2.9.8.jar:
$install_dir/common/jackson/lib/jackson-dataformat-yaml-2.9.8.jar:
$install_dir/common/jackson/lib/snakeyaml-1.23.jar:
$install_dir/common/jetty/lib/jetty-io.jar:
$install_dir/common/jetty/lib/jetty-util.jar:
$install_dir/common/jetty/lib/websocket-api.jar:
$install_dir/common/jetty/lib/websocket-client.jar:
$install_dir/common/jetty/lib/websocket-common.jar:
$install_dir/common/jetty/lib/jetty-client.jar:
$install_dir/common/jetty/lib/jetty-http.jar:
```
• For local connections on Linux and UNIX, also add:

```
$install_dir/common/jnr/lib/jnr-a64asm-1.0.0.jar:
$install_dir/common/jnr/lib/jnr-constants-0.9.12.jar:
$install_dir/common/jnr/lib/jnr-enxio-0.21.jar:
$install_dir/common/jnr/lib/jnr-ffi-2.19.jar:
$install_dir/common/jnr/lib/jnr-posix-3.0.50.jar:
$install_dir/common/jnr/lib/jnr-unixsocket-0.23.jar:
$install_dir/common/jnr/lib/jnr-x86asm-1.0.2.jar:
$install_dir/common/jnr/lib/asm-7.0.jar:
```

```
• On Windows:
```

```
set CLASSPATH = %CLASSPATH%;%install_dir%\server\classes\IntegrationAPI.jar
%install_dir\common\jackson\lib\jackson-annotations-2.9.8.jar;
%install_dir\common\jackson\lib\jackson-core-2.9.8.jar;
%install_dir\common\jackson\lib\jackson-databind-2.9.8.jar;
%install_dir\common\jackson\lib\jackson-dataformat-yaml-2.9.8.jar;
%install_dir\common\jackson\lib\snakeyaml-1.23.jar;
%install_dir\common\jetty\lib\jetty-io.jar;
%install_dir\common\jetty\lib\jetty-util.jar;
%install_dir\common\jetty\lib\websocket-api.jar;
%install_dir\common\jetty\lib\websocket-client.jar;
%install_dir\common\jetty\lib\websocket-common.jar;
%install_dir\common\jetty\lib\jetty-client.jar;
%install_dir\common\jetty\lib\jetty-http.jar;
```
2. Add your Java development directory to the CLASSPATH in the same way.

# **What to do next**

Use the tools that are provided by your JDK to build and run your custom integration applications.

# <span id="page-457-0"></span>**Configuring the Eclipse environment to run custom integration applications**

Use Eclipse facilities to configure the environment to run your custom integration applications.

# **About this task**

To run your custom integration applications by using Eclipse, you must update the CLASSPATH environment variable:

# **Procedure**

1. In your Eclipse environment, select **File** > **New** > **Project**.

The **New Project** wizard opens.

2. Select **Java Project** from the options displayed.

Click **Next**. The **New Java Project** window opens.

3. Enter a name for your new project.

Click **Next**.

- 4. Select the **Libraries** tab, and click **Add External Jars**.
- 5. To set up the build environment, navigate to the *install\_dir*/common/classes subdirectory. For example, for Version 12.0 on Windows operating systems, navigate to the directory C:\Program Files\IBM\ACE\12.0.*n*.0\common\classes.

Select the file IntegrationAPI.jar, and click **Open**. The file is added to the list in the window for the **Libraries** tab.

6. When you have added the file IntegrationAPI.jar to the build path, set up the runtime environment.

Click **Add External Jars** again, and navigate to the *install\_dir*/common/jackson/lib subdirectory.

Select each of the JAR files in that directory, and click **Open**. These files are also added to the list.

- 7. For local connections, also add *install\_dir*/common/jnr/lib.
- 8. Click **Finish**.

# **What to do next**

Use the Eclipse development tools to build and run your custom integration applications.

# <span id="page-457-1"></span>**Configuring environments without IBM App Connect Enterprise installed**

Install and run custom integration applications and other utilities on computers, when you are using a local ID only, on which you have not installed IBM App Connect Enterprise.

# **About this task**

You can run Java applications that use the IBM Integration API even where you have not installed IBM App Connect Enterprise. These applications include your own custom integration applications, and some of the command utilities.

To install Java applications that use the IBM Integration API in an environment that does not have IBM App Connect Enterprise installed, complete the following steps:

1. Ensure that the target computer has a compatible Java Runtime Environment (JRE).

Because you are not installing IBM App Connect Enterprise, which includes a JRE, you must use an alternative option.

Note, that you must also set MQSI\_JREPATH to the installation path of your JRE.

Java support is defined in the IBM App Connect Enterprise system requirements; see [IBM App](https://www.ibm.com/support/pages/node/6456781) Connect Enterprise system [requirements.](https://www.ibm.com/support/pages/node/6456781)

- 2. Copy the following set of files from a computer that has IBM App Connect Enterprise installed to the target computer:
	- a. The IntegrationAPI.jar file from the install\_dir/common/classes directory.
	- b. All the .jar files from the install\_dir/common/jackson/lib directory.
	- c. All the .jar files from the install\_dir/common/jnr/lib directory.
	- d. Your custom integration applications and all configuration files, for example .broker files.
- 3. On the target computer, use system facilities to update the CLASSPATH environment variable to include the following files:
	- The JAR file that contains the definitions of the IBM Integration API classes: IntegrationAPI.jar.
	- The JAR files that you copied from the install\_dir/common/jackson/lib directory and the install\_dir/common/jnr/lib directory.
	- Your applications that import the IBM Integration API classes.
	- The JAR files that contain the definitions of the IntegrationNodeConnectionParameters classes.
	- Any other required JAR files and directories. For example, if you require any of the available command utilities on the target computer, include brokerutil.jar; if you require the integration node (BIP) messages to be displayed in locales other than US English, include a directory that contains BIPmsgs\*.properties.
- 4. Ensure that the user ID that the target computer uses has the following authorities:
	- Authority to manipulate integration node objects.

# **What to do next**

You can run your custom integration applications, and the supported command utilities, on the target computer.

# <span id="page-458-0"></span>**Connecting to an integration node from a custom integration application**

Connect an application that uses the IBM Integration API to an integration node, to send requests about its status and its resources.

# **Before you begin**

You must complete the steps in "Configuring an [environment](#page-455-1) for developing and running custom integration [applications"](#page-455-1) on page 444.

# **About this task**

Review the following example application, IntegrationNodeStateChecker.java, which demonstrates how to use the IBM Integration API classes:

```
import com.ibm.integration.admin.proxy.*;
public class IntegrationNodeStateChecker {
```

```
 public static void main(String[] args) { 
 // The IP address of where the integration node is running
 // and the web administration port number of the integration node.
 displayNodeRunState("localhost", 4414); 
 } 
 public static void displayNodeRunState(String hostname, int port) { 
 IntegrationNodeProxy node = new IntegrationNodeProxy(hostname,port,"","",false);
 try { 
 String nodeName = node.getName(); 
 System.out.println("Integration node '"+nodeName+ 
 "' is available!"); 
 } catch (IntegrationAdminException ex) { 
 System.out.println("Integration node is NOT available"+ 
 " because "+ex); 
 } 
 }
}
```
This example application connects to a remote integration node.

Review each part of the application that uses the IBM Integration API to understand what is required to connect to an integration node. Use the following steps to assist you in creating your own custom integration applications.

### **Procedure**

1. Import the com.ibm.integration.admin.proxy package, which contains the IBM Integration API Java classes.

This action is in the first line of the application:

import com.ibm.integration.admin.proxy.\*;

The first line of code inside the try block of the displayNodeRunState() method instantiates an IntegrationNodeProxy object. IntegrationNodeProxy is an interface that states that implementing classes are able to provide the parameters to connect to an integration node.

The IntegrationNodeConnectionParameters class implements this interface by defining a set of HTTP connection parameters. The constructor that is used in the program has two required parameters:

- a. The host name of the computer that the integration node is running on.
- b. The web administration port (the default is 4414). For more information about port numbers for an integration node, see ["Configuring](#page-98-0) the IBM App Connect Enterprise web user interface" on page 87.

If you have administration security enabled, use constructors for the user name and password. For example:

```
IntegrationNodeConnectionParameters node =
 new IntegrationNodeConnectionParameters(hostname,port,"userid","password",false);
```
2. The getName() method, and other methods that request information from the integration node, cause a block until the information is supplied, or a timeout occurs. Therefore, if the integration node is not running, the application hangs for a period. You can control the timeout period by using the BrokerProxy.setRetryCharacteristics() method. Typically, blocking occurs only when a resource is accessed for the first time within an application.

#### **Results**

You can create a custom integration application that can connect to an integration node.

# <span id="page-460-0"></span>**Navigating integration node and integration node resources in a custom integration application**

Explore the status and attributes of the integration node that your custom integration application is connected to, and discover information about its resources.

# **Before you begin**

You must have completed ["Connecting](#page-458-0) to an integration node from a custom integration application" on [page](#page-458-0) 447.

# **About this task**

Each resource that the integration node can control is represented as a single object in the IBM Integration API. A custom integration application can request status and other information about the following objects:

- Integration nodes
- Integration servers
- Deployed message flows

The IBM Integration API also handles deployed message sets; these resources are handled as attributes of deployed integration servers.

Collectively known as *administered objects*, these objects provide most of the interface to the integration node, and are therefore fundamental to an understanding of the IBM Integration API.

| Each<br>administered<br>object      | is<br>an<br>instance<br>of<br>a<br>Java | class<br>that<br>describes | the<br>underlying<br>type | of<br>object<br>in<br>the |
|-------------------------------------|-----------------------------------------|----------------------------|---------------------------|---------------------------|
| integration<br>node.<br>The<br>main | Java<br>classes<br>are<br>shown         | in<br>the<br>following     | table.                    |                           |
|                                     |                                         |                            |                           |                           |

| Java<br>class          | Class<br>function                                                                                                                                                                                                                                                                                                                                              |  |
|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| ApplicationProxy       | Describes<br>applications<br>that<br>have<br>been<br>deployed<br>to<br>integration<br>servers.                                                                                                                                                                                                                                                                 |  |
| IntegrationNodeProxy   | Describes<br>integration<br>nodes.                                                                                                                                                                                                                                                                                                                             |  |
| IntegrationServerProxy | Describes integration<br>servers.                                                                                                                                                                                                                                                                                                                              |  |
| MessageFlowProxy       | Describes message<br>flows<br>that<br>have<br>already<br>been<br>deployed<br>to<br>integration<br>servers<br>through<br>an<br>application,<br>REST<br>API,<br>or<br>integration<br>service;<br>it<br>does<br>not<br>describe message<br>flows in the Integration<br>Development<br>perspective<br>of<br>the<br>IBM<br>App<br>Connect<br>Enterprise<br>Toolkit. |  |
| RestApiProxy           | Describes<br>the<br>REST<br>API<br>application<br>details<br>that<br>have<br>been<br>deployed<br>to<br>an<br>integration<br>server.                                                                                                                                                                                                                            |  |
| ServiceProxy           | Describes<br>the<br>integration<br>service<br>details<br>that<br>have<br>been<br>deployed<br>to<br>an<br>integration<br>server.                                                                                                                                                                                                                                |  |
| SharedLibraryProxy     | Describes<br>the<br>shared<br>library<br>details<br>that<br>have<br>been<br>deployed<br>to<br>an<br>integration<br>server.                                                                                                                                                                                                                                     |  |
| StaticLibraryProxy     | Describes<br>the<br>static<br>library<br>details<br>that<br>have<br>been<br>deployed<br>to<br>an<br>integration<br>server<br>through<br>an<br>application,<br>REST<br>API,<br>or<br>integration<br>service.                                                                                                                                                    |  |
| SubFlowProxy           | Describes<br>subflows<br>that<br>have<br>already<br>been<br>deployed<br>to<br>integration<br>servers<br>through<br>an<br>application,<br>REST<br>API,<br>or<br>integration<br>service.                                                                                                                                                                         |  |

Each administered object describes a single object that can be controlled by the integration node. For example, every integration server within an integration node has one IntegrationServerProxy instance that represents it within the application.

A set of public methods is available for each administered object, which applications can use to inquire and manipulate properties of the underlying integration node to which the instance refers. To access an administered object through its API, your application must first request a handle to that object from the object that logically owns it.

For example, because integration nodes logically own integration servers, to gain a handle to integration server EG1 running on integration node B1, the application must ask the IntegrationNodeProxy object represented by B1 for a handle to the IntegrationServerProxy object represented by EG1.

On a IntegrationNodeProxy object that refers to integration node B1, the application can call methods that cause the integration node to reveal its run-state, or cause it to start all its message flows. You can write applications to track the changes that are made to the integration node objects by reading the messages maintained as LogEntry objects.

In the following example, a handle is requested to the IntegrationNodeProxy object. The IntegrationNodeProxy is logically the root of the administered object tree, therefore your application can access all other objects in the integration node directly, or indirectly.

The integration node directly owns the integration servers, therefore applications can call a method on the IntegrationNodeProxy object to gain a handle to the IntegrationServerProxy objects. Similarly, the integration server logically contains the set of all message flows, therefore the application can call methods on the IntegrationServerProxy object to access the MessageFlowProxy objects.

Each object with an asterisk after its name inherits from the DeployedObjectGroupProxy class, and therefore has further child objects.

The following application traverses the administered object hierarchy to discover the run-state of a deployed message flow. The application assumes that message flow MF1 is deployed to EG1 on integration node B1; you can substitute these values in the code for other values that are valid in the integration node.

```
import com.ibm.integration.admin.proxy.*;
public class GetMessageFlowRunState {
 public static void main(String[] args) {

 IntegrationNodeProxy node = new IntegrationNodeProxy("localhost",4414,"","",false);
 System.out.println("Getting message flow status of MF1 in the default application");
 displayMessageFlowRunState(node, "Server1", "MF1");
 }

 private static void displayMessageFlowRunState(
 IntegrationNodeProxy node,
 String serverName,
 String flowName) {
 try {
 IntegrationServerProxy server =
 node.getIntegrationServerByName(serverName);
 if (server != null) {
 MessageFlowProxy mf = 
 server.getDefaultApplication(true).getMessageFlowByName(flowName,"",false);
 /* locate the message flow from the default application. boolean flag indicates */
 /* if we need to fresh the model or use the cache one from proxy. */ 
 if (mf != null) {
 boolean isRunning = mf.getMessageFlowModel(false).getActive().isRunning();
 System.out.print("Flow "+flowName+" on " + 
 serverName+" on "+server.getName()+" is ");
 if (isRunning) {
 System.out.println("running");
 } else {
 System.out.println("stopped");
 }
 } else {
 System.err.println("No such flow "+flowName);
 }
 } else {
 System.err.println("No such integration server "+serverName+"!");
 }
```

```
 
 } catch(IntegrationAdminException ex) {
 System.err.println("Comms problem! "+ex);
 }
 }
}
```
The method displayMessageFlowRunState() does most of the work. This method takes the valid IntegrationNodeProxy handle gained previously, and discovers the run-state of the message flow in the following way:

- 1. The IntegrationNodeProxy instance is used to gain a handle to the IntegrationServerProxy object with the name described by the string serverName
- 2. If a valid integration server is returned, the IntegrationServerProxy instance is used to gain a handle to the MessageFlowProxy object with the name described by the string flowName.
- 3. If a valid message flow is returned, the run-state of the MessageFlowProxy object is queried, and the result is displayed.

The application does not have to know the names of objects that it can manipulate. Each administered object contains methods to return sets of objects that it logically owns. The following example demonstrates this technique by looking up the names of all integration servers within the integration node.

```
import java.util.List;
import com.ibm.integration.admin.proxy.IntegrationAdminException;
import com.ibm.integration.admin.proxy.IntegrationNodeProxy;
import com.ibm.integration.admin.proxy.IntegrationServerProxy;
public class DisplayIntegrationServerNames {
 public static void main(String[] args) {

 IntegrationNodeProxy node = new IntegrationNodeProxy("localhost",4414,"","",false);
 System.out.println("Get the Integration Server Names");
 displayIntegrationServerNames(node); 
 }
private static void displayIntegrationServerNames(IntegrationNodeProxy node)
 {
 try {
 List<IntegrationServerProxy> serverNames = node.getAllIntegrationServers();
 if (serverNames != null)
 {
 for(IntegrationServerProxy name: serverNames)
 { 
 System.out.println("Found : "+name.getName());
 } 
 }
 else
 { // no servers found or a Rest call returned a bad response
 // check the status of the last http response 
 int status = node.getLastHttpResponse().getStatusCode(); 
 if (node.getLastHttpResponse().getStatusCode() == 200)
 {
 System.out.println("No servers Found");
 }
 else
 {
 System.out.println("Http response from Integration Node is "+status);
 System.out.println("Http response reason: "+node.getLastHttpResponse().getReason());
 }
 }
 } catch(IntegrationAdminException ex) {
 System.err.println("Comms problem! "+ex); 
 }
 }
}
```
The properties of any proxy are obtained by calling a getxxxxModel method call, where xxx is the current proxy object being used. The model class is a representation of the JSON response message returned from the REST calls. The following example shows how to obtain the process identifier of an integration node and an integration server:

```
import com.ibm.integration.admin.model.IntegrationNodeModel;
import com.ibm.integration.admin.model.IntegrationServerModel;
import com.ibm.integration.admin.proxy.*;
public class GetProperties {
 public static void main(String[] args) {
 IntegrationNodeProxy node = new IntegrationNodeProxy("localhost",4414,"","",false);
 try {
 IntegrationNodeModel nodeModel = node.getIntegrationNodeModel(true);
 System.out.println("Node Process ID: "+nodeModel.getActive().getProcessId());
 IntegrationServerProxy server = node.getIntegrationServerByName("Server1");
 IntegrationServerModel serverModel = server.getIntegrationServerModel(true);
 System.out.println("Server Process ID: "+serverModel.getActive().getProcessId());
 } catch (IntegrationAdminException e) {
 System.out.println("Error connecting: "+e);
 }
 }
}
```
Each proxy class caches the last model that was obtained from the REST call. Subsequent calls return the cached value from the proxy. If you want the model to be updated, set the refresh flag on the call to true, which causes the proxy to discard the cached version and obtain the latest properties.

# <span id="page-463-0"></span>**Deploying resources to an integration node by using a custom integration application**

Deploy BAR files to the integration nodes in your integration node network by using a custom integration application.

# **About this task**

You can also check the result of a [deployment](#page-464-0) by using the IBM Integration API.

To use the IBM Integration API to deploy files and check the results:

# **Procedure**

1. Connect to the integration node by clicking **File** > **Connect to Local Integration node** or **File** > **Connect to Remote Integration node**.

This action opens the Connect to Integration node dialog.

2. Enter the relevant connection parameters in the dialog.

A hierarchical representation of the integration node and its resources is displayed.

- 3. Complete one or more of the following operations:
	- Click an object in the tree to display the attributes of that object.
	- Right-click an object in the tree to call IBM Integration API methods that manipulate that object. For example, right-clicking an integration node opens a menu that includes the items **Start user trace**.
	- Use the log pane to view useful information that relates to the operation in progress.

#### **Example**

The following example custom integration application connects to an integration node that is running on the local computer. The integration node is listening for RestAdminListener requests on the web administration port (the default is 4414). The code deploys a BAR file that is called MyBAR.bar to an integration server called default that is running on the integration node, and displays the result.

import com.ibm.integration.admin.model.common.LogEntry;

```
import com.ibm.integration.admin.model.server.DeployResult;
import com.ibm.integration.admin.proxy.IntegrationAdminException;
import com.ibm.integration.admin.proxy.IntegrationNodeProxy;
import com.ibm.integration.admin.proxy.IntegrationServerProxy;
public class DeployExample {
 public static void main(String[] args) {
 IntegrationNodeProxy node = new IntegrationNodeProxy("localhost",4414,"","",false);
 try {
 IntegrationServerProxy server = node.getIntegrationServerByName("server1");
 DeployResult result = server.deploy("C:\\temp\\mybarfile.bar"); 
 int deployStatus = server.getLastHttpResponse().getStatusCode(); 
 if (deployStatus >= 400)
 {
 System.out.println("Http response error: " + deployStatus );
 }
 else
 { // deploy worked, check for any Log entries 
 LogEntry[] logEntries = result.getLogEntry(); 
 if (logEntries != null)
 {
 for (LogEntry logEntry: logEntries)
 {
 System.out.println("Deploy log entry: "+logEntry.getDetailedText()); 
 }
 }
 } 
 } catch (IntegrationAdminException e) {
 System.out.println("Error connecting: "+e);
 }
 }
}
```
# <span id="page-464-0"></span>**Checking the results of deployment in a custom integration application**

When you deploy from a custom integration application, you can check the results of that action.

# **About this task**

Code your application to test the results of the deployment actions that it takes. For example:

```
import com.ibm.integration.admin.model.common.LogEntry;
import com.ibm.integration.admin.model.server.DeployResult;
import com.ibm.integration.admin.proxy.IntegrationAdminException;
import com.ibm.integration.admin.proxy.IntegrationNodeProxy;
import com.ibm.integration.admin.proxy.IntegrationServerProxy;
public class DeployExample {
 public static void main(String[] args) {
 IntegrationNodeProxy node = new IntegrationNodeProxy("localhost",4414,"","",false);
 try {
 IntegrationServerProxy server = node.getIntegrationServerByName("server1");
 DeployResult result = server.deploy("C:\\temp\\mybarfile.bar");
 int deployStatus = server.getLastHttpResponse().getStatusCode();
 if (deployStatus >= 400)
 {
 System.out.println("Http response error: " + deployStatus );
 }
 else
 { // deploy worked, check for any Log entries 
 LogEntry[] logEntries = result.getLogEntry();
 if (logEntries != null)
 {
 for (LogEntry logEntry: logEntries)
 {
 System.out.println("Deploy log entry: "+logEntry.getDetailedText()); 
 }
 }
 }
 } catch (IntegrationAdminException e) {
 System.out.println("Error deploying: "+e);
 }
 }
}
```
If the deployment message could not be sent to the integration node, an IntegrationAdminException exception is thrown at the time of the deployment. If the integration node receives the deployment message, log messages for the overall deployment are displayed, followed by completion codes specific to each integration node that is affected by the deployment.

# <span id="page-465-0"></span>**Managing integration nodes by using JavaCompute nodes**

You can use the IBM Integration API to manage integration nodes and their associated resources from JavaCompute nodes in deployed message flows.

# **Before you begin**

You must create a node in a message flow.

# **About this task**

Use IBM Integration API methods and classes in your JavaCompute node to explore and manage integration nodes and other resources.

# **Procedure**

- 1. Create the Java class for the node in which you want to include IBM Integration API methods.
- 2. Add the IBM Integration API JAR file (IntegrationAPI.jar), which is in the *install\_dir*/ common/classes/ directory, to the Java build path for the associated Java project.
- 3. To work with the integration node, add the following constructor to your code:

IntegrationNodeProxy node = new IntegrationNodeProxy();

This method returns an instance of the IntegrationNodeProxy object for the integration node to which the message flow (that contains this node) is deployed.

4. To work with an integration server on this integration node, or an independent integration server, add the following constructor to your code:

IntegrationServerProxy server = new IntegrationServerProxy();

This method returns an instance of the IntegrationServerProxy object for the integration server to which the message flow is deployed.

5. If you want to connect to a different integration node on the computer to which your node and message flow are deployed, you can use a variant of this class:

IntegrationNodeProxy node = new IntegrationNodeProxy(*string*);

Specify the name of the alternative local integration node as the value of the variable *string*. Your code can manage this second integration node, and its associated resources, by using the IntegrationNodeProxy object that is returned by this call.

6. Include additional IBM Integration API methods in your Java code to run the operations that you want against the integration node or integration server by using the objects that are obtained by following the previous steps.

You can follow the guidance that is provided in other topics in this section for further information and examples that show how to use IBM Integration API methods in custom integration applications.

If you include methods that affect the message flow in which your custom integration application is running, it might not be able to receive all notifications that these operations are successfully complete. Stopping, deleting, and redeploying the message flow are examples in this category; consider carefully the consequences of using these methods.

7. Deploy the JAR file, and all associated message flows, in a BAR file.

You do not have to deploy the IntegrationAPI.jar file to the target integration server, because the integration node can access these classes independently.

# <span id="page-466-0"></span>**Creating objects by using a custom integration application**

Create new objects associated with an integration node.

# **About this task**

The following example adds an integration server called EG2 to the connected integration node.

```
import com.ibm.integration.admin.proxy.*;
public class AddIntegrationServer {
 public static void main(String[] args) {
 IntegrationNodeProxy node = new IntegrationNodeProxy("localhost",4414,"","",false);
 try {
 IntegrationServerProxy server = node.createIntegrationServer("EG2");
 } catch (IntegrationAdminException e) {
 System.out.println("Error connecting: "+e);
 }
 }
}
```
If the request to create the object described by the skeleton fails, all requests that use the skeleton also fail. Therefore, if integration server EG2 cannot be created, all subsequent requests that concern the skeleton object fail. However, unless the application explicitly checks for errors, it works in the same way as it does in the successful case, because no exception is thrown unless, because of a communication problem, a message cannot be sent to the integration node.

# <span id="page-466-1"></span>**Developing applications using the IBM Integration API: Example code**

Examples of IBM Integration API code for common tasks, to help you write your own Java code to develop message flow applications or modify user-defined patterns.

# **About this task**

The IBM Integration API uses the com.ibm.broker.appdev.\* classes in the IntegrationAPI.jar file.

The following topics show examples of Java code that you can use to complete common tasks:

- "Loading an existing message flow into [memory"](#page-467-0) on page 456
- ["Renaming](#page-468-0) a node" on page 457
- ["Adding](#page-468-1) a node and a subflow node" on page 457
- ["Setting](#page-469-0) the position of a node" on page 458
- ["Copying](#page-469-1) a node" on page 458
- ["Removing](#page-470-0) a node" on page 459
- "Adding [connections](#page-470-1) between nodes" on page 459
- "Adding and connecting [user-defined](#page-472-0) nodes" on page 461
- "Removing [connections](#page-473-0) between nodes" on page 462
- "Creating or changing [user-defined](#page-473-1) properties" on page 462
- "Changing pattern [parameter](#page-474-0) values" on page 463
- ["Reading](#page-474-1) table values" on page 463
- "Creating ESQL [modules"](#page-475-0) on page 464
- ["Renaming](#page-476-0) a message flow" on page 465
- ["Updating](#page-476-1) filter tables on Route nodes" on page 465
- ["Running](#page-477-0) PHP code" on page 466
- "Saving a message flow file from [memory"](#page-477-1) on page 466

# <span id="page-467-0"></span>**Loading an existing message flow into memory**

Use the IBM Integration API when developing message flow applications to load a message flow into memory. You can then access the message flow in your Java code.

You must load a message flow into memory to use it with the IBM Integration API methods within your Java code. To load a message flow into memory, create a File object and use the read() method of the FlowRendererMSGFLOW, which makes the message flow available for your Java code. The read() method takes the message flow project that contains the required message flow file and the relative path to the message flow file from this project.

The following example shows how to load a message flow that is in the mqsi directory:

```
import java.io.File;
import java.io.IOException;
import com.ibm.broker.MessageBrokerAPIException;
import com.ibm.broker.config.appdev.MessageFlow;
import com.ibm.broker.config.appdev.FlowRendererMSGFLOW;
public class LoadMessageFlow {
 public static void main(String[] args) {
 File msgFlow = new File("../mqsi/main.msgflow");
 try {
 MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
 } catch (IOException e) {
 // Add your own code here
 e.printStackTrace();
 } catch (MessageBrokerAPIException e) {
 // Add your own code here
 e.printStackTrace();
 }
 }
}
```
# **Pattern authoring**

When you create patterns with the pattern authoring tool, use the getMessageFlow() method of the PatternInstanceManager object, which is automatically passed to your Java code. Modify a pattern instance to load a message flow into memory and make it available to other IBM Integration API methods.

The following example shows how to load a message flow that is in the default schema:

```
public class MyJava implements GeneratePatternInstanceTransform {
 public void onGeneratePatternInstance(PatternInstanceManager patternInstanceManager) {
 MessageFlow mf1 = patternInstanceManager.getMessageFlow("MyFlowProject",
 "main.msgflow");
 if (mf1 != null) {
 // Message flow was found
 }
 else {
 // Message flow was not found
 }
 }
}
```
The following example shows how to load a message flow that is in the mqsi schema:

```
public class MyJava implements GeneratePatternInstanceTransform {
 public void onGeneratePatternInstance(PatternInstanceManager patternInstanceManager) {
 MessageFlow mf1 = patternInstanceManager.getMessageFlow("MyFlowProject", "mqsi/
main.msgflow");
 if (mf1 != null) {
 // Message flow was found
 }
 else {
 // Message flow was not found
 }
 }
```
# <span id="page-468-0"></span>**Renaming a node**

Use the IBM Integration API when developing message flow applications to rename a node.

To rename a node, you must first access the required node. You can access the node by using the existing name of the node and the getNodeByName() method. You can then rename the node by using the setNodeName() method, which takes the new node name as a parameter.

The following example shows how to rename a node that is named My Input Node:

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
Node mqinNode = mf1.getNodeByName("My Input Node");
mqinNode.setNodeName("New Input Node");
```
# **Pattern authoring**

The following example shows how to rename the previous example node for a pattern:

```
MessageFlow mf1 = patternInstanceManager.getMessageFlow("MyFlowProject", "main.msgflow");
Node mqinNode = mf1.getNodeByName("My Input Node");
mqinNode.setNodeName("New Input Node");
```
# <span id="page-468-1"></span>**Adding a node and a subflow node**

Use the IBM Integration API when developing message flow applications to add a new node or subflow node to a message flow.

You can add a new built-in node, or a new subflow node to a message flow.

• When you add a subflow node by using the IBM Integration API, you must link the subflow node with the subflow message flow by using the setSubFlow() method of the subflow node object. For example, if you have assigned your subflow message flow to message flow instance *sub1* and you have assigned your subflow node to subflow node instance *sfNode*, you must use the following statement to link the subflow node with the subflow message flow:

*sfNode*.setSubFlow(*sub1*);

• If you want to set a node property on a subflow node, use the addNodeProperty() method to set the property before you link the node to the subflow by using the setSubFlow() method. If you use addNodeProperty() after setSubFlow(), the node property might not be stored.

The following example shows you how to add a new built-in node:

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
MQInputNode mqinNode = new MQInputNode();
mqinNode.setNodeName("My Input Node");
mqinNode.setQueueName("INPUTQ");
mf1.addNode(mqinNode);
```
The following example shows you how to add a new subflow node to a message flow:

- 1. The new subflow node is added to the message flow held in object mf1.
- 2. The subflow node is linked to the subflow message flow by using the setSubFlow() method.
- 3. The subflow node name is set to My Sub Flow Node.
- 4. A new subflow node is created and assigned to object sfNode.

The subflow can be stored in a .msgflow format:

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
File subFlow = new File("subflow.msgflow");
```
}

```
MessageFlow sub1 = FlowRendererMSGFLOW.read(subFlow);
SubFlowNode sfNode = new SubFlowNode();
sfNode.setNodeName("My Sub Flow Node");
sfNode.setSubFlow(sub1);
mf1.addNode(sfNode);
```
The subflow can be stored in a .subflow format:

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
sFile subFlow = new File("subflow.subflow");
MessageFlow sub1 = FlowRendererMSGFLOW.read(subFlow);
SubFlowNode sfNode = new SubFlowNode();
sfNode.setNodeName("My Sub Flow Node");
sfNode.setSubFlow(sub1);
mf1.addNode(sfNode);
```
# **Pattern authoring**

The following example shows you how to add a new built-in node to a pattern instance:

```
MessageFlow mf1 = patternInstanceManager.getMessageFlow("MyFlowProject", "main.msgflow");
MQInputNode mqinNode = new MQInputNode();
mqinNode.setNodeName("My Input Node");
mqinNode.setQueueName("INPUTQ");
mf1.addNode(mqinNode);
```
The following example shows you how to add a new subflow node to a message flow:

```
MessageFlow mf1 = patternInstanceManager.getMessageFlow("MyFlowProject", "main.msgflow");
MessageFlow sub1 = patternInstanceManager.getMessageFlow("MyFlowProject", "subflow.msgflow");
SubFlowNode sfNode = new SubFlowNode();
sfNode.setNodeName("My Sub Flow Node");
sfNode.setSubFlow(sub1);
mf1.addNode(sfNode);
```
# <span id="page-469-0"></span>**Setting the position of a node**

Use the IBM Integration API to set the position of a node on the canvas in the Application Development view.

Set the position of a node on the canvas by using the setLocation() method of the node object. The following example sets the position of a new MQOutput node to coordinates x=300 pixels, y=100 pixels:

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
MQOutputNode mqoutNode = new MQOutputNode();
mqoutNode.setLocation(300, 100);
```
# **Pattern authoring**

The following example is the same as the previous, but for pattern authoring:

```
MessageFlow mf1 = patternInstanceManager.getMessageFlow("MyFlowProject", "main.msgflow");
MQOutputNode mqoutNode = new MQOutputNode();
mqoutNode.setLocation(300, 100);
```
# <span id="page-469-1"></span>**Copying a node**

Use the IBM Integration API to copy a node or subflow node to a message flow.

You can copy a built-in or subflow node by using the clone() method. In the following example, a new MQInput node *mqinNode* is created and properties on the node are set. A new MQInput node *mqinNode1* is then created by copying *mqinNode* by using the clone() method. When the node is copied, the node properties are also copied.

Example:

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
MQInputNode mqinNode = new MQInputNode();
mqinNode.setNodeName("My Input Node");
mqinNode.setQueueName("INPUTQ");
MQInputNode mqinNode1 = (MQInputNode) mqinNode.clone();
mqinNode1.setNodeName("Copy of My Input Node");
mf1.addNode(mqinNode1);
```
# **Pattern authoring**

The following example is the same as the previous, but for pattern authoring:

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
MQInputNode mqinNode = new MQInputNode();
mqinNode.setNodeName("My Input Node");
mqinNode.setQueueName("INPUTQ");
MQInputNode mqinNode1 = (MQInputNode) mqinNode.clone();
mqinNode1.setNodeName("Copy of My Input Node");
mf1.addNode(mqinNode1);
```
# <span id="page-470-0"></span>**Removing a node**

Use the IBM Integration API when developing message flow applications to remove a node from a message flow.

To remove a node, you must first get the required node from the message flow object. In the following example, the getNodeByName() method is used to get the required node from message flow object *mf1*. The node is then removed by using the removeNode() method. When a node is removed, any connections to or from the node are also removed.

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
Node mqinNode = mf1.getNodeByName("My Input Node");
mf1.removeNode(mqinNode);
```
# **Pattern authoring**

The following example is the same as the previous, but for pattern authoring:

```
MessageFlow mf1 = patternInstanceManager.getMessageFlow("MyFlowProject", "main.msgflow");
Node mqinNode = mf1.getNodeByName("My Input Node");
mf1.removeNode(mqinNode);
```
# <span id="page-470-1"></span>**Adding connections between nodes**

Use the IBM Integration API when developing message flow applications to add connections between nodes.

# **Pattern authoring**

You can connect both subflow and built-in nodes. The first example shows you how to connect two builtin nodes. The second example shows you how to connect a built-in node to a subflow node.

To use the terminals of a subflow node, you must link the subflow node with the subflow message flow by using the setSubFlow() method of the subflow node object. For example, if you have assigned your subflow message flow to message flow instance *sub1* and you have assigned your subflow node to subflow node instance *sfNode*, you must use the following statement to link the subflow node with the subflow message flow:

```
sfNode.setSubFlow(sub1);
```
The following example shows you how to connect two built-in nodes:

- 1. A MQInput node and a Collector node are created.
- 2. The getInputTerminal() method is used to create a dynamic Input terminal called *NEWIN* on the Collector node.
- 3. The Input terminal is connected to the Output terminal of the MQInput node by using the connect() method of the message flow object *mf1*.

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
MQInputNode mqinNode = new MQInputNode();
mqinNode.setNodeName("My Input Node");
mqinNode.setQueueName("INPUTQ");
CollectorNode colNode = new CollectorNode();
colNode.getInputTerminal("NEWIN");
mf1.connect(mqinNode.OUTPUT_TERMINAL_OUT, colNode.getInputTerminal("NEWIN"));
```
To use a static terminal on a node, you must use the appropriate constant defined for it in the IBM Integration API. These constants are listed in the IBM Integration API javadoc, see IBM [Integration](../com.ibm.etools.mft.cmp.doc/index.html) API.

The following example shows you how to connect a subflow node to a built-in node. You must load the subflow message flow and link it to a subflow node. You must use the getInputTerminal(), getInputTerminals(), getOutputTerminal() or getOutputTerminals() method to access the terminal on the subflow node to which you want to connect. The example code completes the following steps:

- 1. The main message flow, main.msgflow, and a Compute node in the main message flow are loaded into memory.
- 2. The subflow message flow, subflow.msgflow, and the subflow node in the main message flow are loaded into memory.
- 3. The setSubFlow() method of the subflow node is used to link the subflow message flow *sub1* to the subflow node *sfNode*.
- 4. The getOutputTerminal() method is used to get the Process terminal of the subflow node. The connect() method of the message flow object is used to connect this terminal to the Input terminal of the Compute node.

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
ComputeNode compNode = (ComputeNode)mf1.getNodeByName("My Compute Node");
File subFlow = new File("subflow.msgflow");
MessageFlow sub1 = FlowRendererMSGFLOW.read(subFlow);
SubFlowNode sfNode = (SubFlowNode)mf1.getNodeByName("My Subflow Node");
sfNode.setSubFlow(sub1);
mf1.connect(sfNode.getOutputTerminal("Process"), compNode.INPUT_TERMINAL_IN);
```
The following example is the same as the previous example for connecting two build-in nodes, but for pattern authoring:

```
MessageFlow mf1 = patternInstanceManager.getMessageFlow("MyFlowProject", "main.msgflow");
MQInputNode mqinNode = new MQInputNode();
mqinNode.setNodeName("My Input Node");
mqinNode.setQueueName("INPUTQ");
CollectorNode colNode = new CollectorNode();
colNode.getInputTerminal("NEWIN");
mf1.connect(mqinNode.OUTPUT_TERMINAL_OUT, colNode.getInputTerminal("NEWIN"));
```
The following example is the same as the previous example for using static terminals on a node, but for pattern authoring:

```
MessageFlow mf1 = patternInstanceManager.getMessageFlow("MyFlowProject", "main.msgflow");
ComputeNode compNode = (ComputeNode)mf1.getNodeByName("My Compute Node");
MessageFlow sub1 = patternInstanceManager.getMessageFlow("MyFlowProject", "subflow.msgflow");
SubFlowNode sfNode = (SubFlowNode)mf1.getNodeByName("My Subflow Node");
sfNode.setSubFlow(sub1);
mf1.connect(sfNode.getOutputTerminal("Process"), compNode.INPUT_TERMINAL_IN);
```
# <span id="page-472-0"></span>**Adding and connecting user-defined nodes**

Use the IBM Integration API to add user-defined nodes and to connect user-defined nodes to other nodes.

The code required to add and connect user-defined node is different to the code required for built-in nodes and subflow nodes.

When you write Java code for user-defined nodes you must be aware of the following information:

- User-defined nodes are supported by instances of the GenericNode class. To add user-defined nodes to message flows, create instances of GenericNode and add them to the message flow instance.
- To retrieve existing instances of a user-defined node, call getNodeByName() and cast the returned object to a GenericNode object.
- The terminals defined on your user-defined nodes are not automatically available in the API. If you create an instance of a GenericNode class, it does not have any input or output terminals listed. The methods getInputTerminals() and getOutputTerminals() return empty lists.
- To get an input terminal for a GenericNode, call getInputTerminal() and pass the terminal name that exists on the generic node. This method returns the input terminal and makes it available in the message flow object that contains your generic node. After you have used getInputTerminal() with a known terminal name, this input terminal is returned if getInputTerminals() is used.
- To get an output terminal for a GenericNode, call getOutputTerminal() and pass the terminal name that exists on the generic node. This method returns the output terminal and makes it available in the message flow object that contains your generic node. After you have used getOutputTerminal() with a known terminal name, this output terminal is returned if getOutputTerminals() is used.

The following example shows how you can add a user-defined node to a message flow and connect it to a built-in node:

- 1. An MQInput node is created and added to the message flow.
- 2. A user-defined node is created by using the GenericNode class and is added to the message flow object.
- 3. The static output terminal of the MQInput is assigned to the variable *outputTerminal*.
- 4. The input terminal of the user-defined node is assigned to the variable *inputTerminal* by using the getInputTerminal() method with the known terminal name *In*.
- 5. The nodes are connected by using the connect() method.
- 6. The final section of code shows that the input node is now available for use in the message flow, by using the getInputTerminals() method of the user-defined node instance.

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
MQInputNode mqinNode = new MQInputNode();
mqinNode.setNodeName("My Input Node");
mqinNode.setQueueName("IN");
mf1.addNode(mqinNode);
GenericNode myNode = new GenericNode("MyUserDefinedNode");
myNode.setNodeName("MyNode");
mf1.addNode(myNode);
OutputTerminal outputTerminal = mqinNode.OUTPUT_TERMINAL_OUT;
InputTerminal inputTerminal = myNode.getInputTerminal("In");
mf1.connect(outputTerminal, inputTerminal);
InputTerminal[] inputTerminals = myNode.getInputTerminals();
System.out.println("Input terminals on my node:");
for (int i = 0; i < inputTerminals.length; i++) {
 InputTerminal inputTerminal = inputTerminals[i];
 System.out.println(inputTerminal.getName());
}
```
# **Pattern authoring**

The following example is the same as the previous example, but for pattern authoring:

```
MessageFlow mf1 = patternInstanceManager.getMessageFlow("MyFlowProject", "main.msgflow");
MQInputNode mqinNode = new MQInputNode();
mqinNode.setNodeName("My Input Node");
mqinNode.setQueueName("IN");
mf1.addNode(mqinNode);
GenericNode myNode = new GenericNode("MyUserDefinedNode");
myNode.setNodeName("MyNode");
mf1.addNode(myNode);
OutputTerminal outputTerminal = mqinNode.OUTPUT_TERMINAL_OUT;
InputTerminal inputTerminal = myNode.getInputTerminal("In");
mf1.connect(outputTerminal, inputTerminal);
InputTerminal[] inputTerminals = myNode.getInputTerminals();
System.out.println("Input terminals on my node:");
for (int i = 0; i < inputTerminals.length; i++) {
 InputTerminal inputTerminal = inputTerminals[i];
 System.out.println(inputTerminal.getName());
}
```
# <span id="page-473-0"></span>**Removing connections between nodes**

Use the IBM Integration API to remove connections between nodes.

You can disconnect two nodes by using the disconnect() method of the message flow object. You must provide this method with the names of the terminal instances that you want to disconnect.

The following example shows how you can disconnect two nodes:

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
MQInputNode mqinNode = (MQInputNode)mf1.getNodeByName("My Input Node");
MQOutputNode mqoutNode = (MQOutputNode)mf1.getNodeByName("My Output Node");
mf1.disconnect(mqinNode.OUTPUT_TERMINAL_OUT, mqoutNode.INPUT_TERMINAL_IN);
```
# **Pattern authoring**

The following example is the same as the previous example, but for pattern authoring:

```
MessageFlow mf1 = patternInstanceManager.getMessageFlow("MyFlowProject", "main.msgflow");
MQInputNode mqinNode = (MQInputNode)mf1.getNodeByName("My Input Node");
MQOutputNode mqoutNode = (MQOutputNode)mf1.getNodeByName("My Output Node");
mf1.disconnect(mqinNode.OUTPUT_TERMINAL_OUT, mqoutNode.INPUT_TERMINAL_IN);
```
# <span id="page-473-1"></span>**Creating or changing user-defined properties**

Use the IBM Integration API to create or change user-defined properties (UDPs).

You can create new UDPs and add them to the message flow, or you can discover existing UDPs and modify them.

The following example shows you how to create a UDP and add it to a message flow:

- 1. A UDP called Property1 is created in parameter group Group1. The data type of the UDP is defined as a string, and the UDP is given the default value Hello World!
- 2. The UDP is then added to the message flow by using the addFlowProperty() method.

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
UserDefinedProperty udp = new UserDefinedProperty("Group1", "Property1",
 UserDefinedProperty.Usage.MANDATORY, UserDefinedProperty.Type.STRING, "Hello World!");
mf1.addFlowProperty(udp);
```
In the following example, the existing UDPs in a message flow are discovered by using the getFlowProperties() method on the message flow. The setName() method is then used to set the name of the first UDP to Property3:

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
Vector<FlowProperty> flowProperties = mf1.getFlowProperties();
flowProperties.get(0).setName("Property3");
```
You can also modify user-defined properties by using the administration REST API, as described in "Setting message flow user-defined properties at run time by using the [administration](#page-447-0) REST API" on page [436](#page-447-0).

# **Pattern authoring**

The following examples are the same as the previous UDP examples, but for pattern authoring:

```
MessageFlow mf1 = patternInstanceManager.getMessageFlow("MyFlowProject", "main.msgflow");
UserDefinedProperty udp = new UserDefinedProperty("Group1", "Property1",
 UserDefinedProperty.Usage.MANDATORY, UserDefinedProperty.Type.STRING, "Hello World!");
mf1.addFlowProperty(udp);
```

```
MessageFlow mf1 = patternInstanceManager.getMessageFlow("MyFlowProject", "main.msgflow");
Vector<FlowProperty> flowProperties = mf1.getFlowProperties();
flowProperties.get(0).setName("Property3");
```
# <span id="page-474-0"></span>**Changing pattern parameter values**

Use the IBM Integration API to modify a pattern instance to change pattern parameter values.

You can change a pattern parameter value by using the PatternInstanceManager object.

The following example sets the value of the pattern parameter with the pattern parameter ID pp1 to true:

patternInstanceManager.setParameterValue("pp1", "true");

# <span id="page-474-1"></span>**Reading table values**

Use the IBM Integration API to read table values by accessing and extracting table values.

To read table values, you must first access the table and then extract the data from each row. To read the table values, use one of the following examples:

Use this example to access and extract the table values by providing the name of the columns. In this example, *noRows* is the number of rows in the table, *value* is the parameter that stores the table value, *column* is the name of the column in the table, and *pp3* is the parameter ID.

```
PatternParameterTable paramtable = pim.getParameterTable("pp3");
int noRows = paramtable.getRowCount();
String value;
PatternParameterRow row;
for(int i=0; i<noRows; i++) {
 row = paramtable.getRow(i);
 value = row.getValue("column");
 //insert your code here
}
```
Alternatively, if you do not provide the name of the columns, you can use this example to access and extract the table values by using the getColumns() method. In this example, *noColumns* is the number of columns in the table, *value* is the parameter that stores the table value, *columns* is an array containing the names of the columns in the table, and *pp3* is the parameter ID.

```
PatternParameterTable paramtable = pim.getParameterTable("pp3");
int noRows = paramtable.getRowCount();
PatternParameterRow row;
```

```
String[] columns;
String value;
for(int i=0; i<noRows; i++) {
 row = paramtable.getRow(i);
 columns = row.getColumns();
 int noColumns = columns.length;
 for(int j=0; j<noColumns; j++) {
 value = row.getValue(columns[j]);
 //insert your code here
 }
```
# <span id="page-475-0"></span>**Creating ESQL modules**

Use the IBM Integration API when developing message flow applications to create ESQL modules. You can then associate ESQL modules with nodes that use ESQL. For example, if you create a Compute node, you can write Java code to create an ESQL module and then associate that module with the node.

Examples of nodes that use ESQL are Compute, Database, DatabaseInput, and Filter nodes. If you are using a non-default broker schema, you must set the schema by using the setBrokerSchema() method.

The following example shows you how to create an ESQL module in the mqsi schema. The module is then assigned to a new Compute node by using the setComputeExpression() method:

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
ESQLModule module = new ESQLModule();
module.setBrokerSchema("mqsi");
module.setEsqlMain("MyESQLMain");
ComputeNode compNode = new ComputeNode();
compNode.setNodeName("My Compute Node");
compNode.setComputeExpression(module);
mf1.addNode(compNode);
```
The following example shows you how to create an ESQL module in the default schema. The setBrokerSchema() method is not required.

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
File esql = new File("FileBatchProcessingSample_Branch.esql");
ESQLFile esqlFile = new ESQLFile(esql);
Vector<ESQLModule> esqlModules = esqlFile.getEsqlModules();
ComputeNode compNode = new ComputeNode();
compNode.setNodeName("My Compute Node");
compNode.setComputeExpression(esqlModules.get(0));
mf1.addNode(compNode);
```
The following example shows you how to discover an ESQL module from within an ESQL file by using the getEsqlModules() method. You can then use the ESQL module to set the compute expression on a Compute node by using the setComputeExpression() method.

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
File esql = new File("FileBatchProcessingSample_Branch.esql");
ESQLFile esqlFile = new ESQLFile(esql);
Vector<ESQLModule> esqlModules = esqlFile.getEsqlModules();
ComputeNode compNode = new ComputeNode();
compNode.setNodeName("My Compute Node");
compNode.setComputeExpression(esqlModules.get(0));
mf1.addNode(compNode);
```
# **Pattern authoring**

The following examples are the same as the three previous examples, but tailored for pattern authoring:

```
MessageFlow mf1 = patternInstanceManager.getMessageFlow("MyFlowProject", "main.msgflow");
ESQLModule module = new ESQLModule();
module.setBrokerSchema("mqsi");
module.setEsqlMain("MyESQLMain");
ComputeNode compNode = new ComputeNode();
compNode.setNodeName("My Compute Node");
compNode.setComputeExpression(module);
```

```
mf1.addNode(compNode);
```

```
MessageFlow mf1 = patternInstanceManager.getMessageFlow("MyFlowProject", "main.msgflow");
ESQLModule module = new ESQLModule();
module.setEsqlMain("MyESQLMain");
ComputeNode compNode = new ComputeNode();
compNode.setNodeName("My Compute Node");
compNode.setComputeExpression(module);
mf1.addNode(compNode);
MessageFlow mf1 = patternInstanceManager.getMessageFlow("MyFlowProject", "main.msgflow");
File esql = new File("FileBatchProcessingSample_Branch.esql");
ESQLFile esqlFile = new ESQLFile(esql);
Vector<ESQLModule> esqlModules = esqlFile.getEsqlModules();
ComputeNode compNode = new ComputeNode();
compNode.setNodeName("My Compute Node");
compNode.setComputeExpression(esqlModules.get(0));
mf1.addNode(compNode);
```
# <span id="page-476-0"></span>**Renaming a message flow**

Use the IBM Integration API when developing message flow applications to rename message flows.

You can write code to rename a message flow by using the setName() method. In the following example, a message flow file called main.msgflow is renamed to mainGenerated.msgflow.

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
mf1.setName(mf1.getName()+"Generated");
```
# **Pattern authoring**

The following example is the same as the previous example, but for pattern authoring:

```
MessageFlow mf1 = patternInstanceManager.getMessageFlow("MyFlowProject", "main.msgflow");
mf1.setName(mf1.getName()+"Generated");
```
# <span id="page-476-1"></span>**Updating filter tables on Route nodes**

Use the IBM Integration API to update filter tables on Route nodes.

You can add and update rows on the filter table of a Route node.

#### **Adding a new row**

The following example shows you how to add a new row to a filter table by using the createRow() method:

- 1. The message flow and the Route node are loaded into memory.
- 2. The filter table of the Route node is loaded into memory by using the getFilterTable() method of the RouteNode object.
- 3. A new filter table row is created by using the createRow() method.
- 4. The value of the filter pattern property on this new row is set to value="123" by using the setFilterPattern() method.
- 5. The routing output terminal property is set to NEWOUT by using the setRoutingOutputTerminal() method.
- 6. The new row is then added to the filter table by using the addRow() method.

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
RouteNode routeNode = (RouteNode)mf1.getNodeByName("My Route Node");
RouteNode.FilterTable filterTable = (RouteNode.FilterTable)routeNode.getFilterTable();
RouteNode.FilterTableRow newRow = filterTable.createRow();
newRow.setFilterPattern("value=\"123\"");
newRow.setRoutingOutputTerminal("NEWOUT");
filterTable.addRow(newRow);
```
#### **Updating a row**

The following example shows you how to update rows on the filter table of a Route node.

- 1. The message flow, Route node, and filter table of the Route node are loaded into memory.
- 2. The rows of the filter table are loaded into memory by using the getRows() method.
- 3. The filter pattern property of the first row of the filter table is set to value2="456".

4. The routing output terminal property of the first row of the filter table is set to NEWOUT2.

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
RouteNode routeNode = (RouteNode)mf1.getNodeByName("My Route Node");
RouteNode.FilterTable filterTable = (RouteNode.FilterTable)routeNode.getFilterTable();
Vector<RouteNode.FilterTableRow> filterTableRows = filterTable.getRows();
filterTableRows.get(0).setFilterPattern("value2=\"456\"");
filterTableRows.get(0).setRoutingOutputTerminal("NEWOUT2");
```
# **Pattern authoring**

The following examples are the same as the previously described examples, but for pattern authoring:

#### **Adding a new row**

```
MessageFlow mf1 = patternInstanceManager.getMessageFlow("MyFlowProject", "main.msgflow");
RouteNode routeNode = (RouteNode)mf1.getNodeByName("My Route Node");
RouteNode.FilterTable filterTable = (RouteNode.FilterTable)routeNode.getFilterTable();
RouteNode.FilterTableRow newRow = filterTable.createRow();
newRow.setFilterPattern("value=\"123\"");
newRow.setRoutingOutputTerminal("NEWOUT");
filterTable.addRow(newRow);
```
#### **Updating a row**

```
MessageFlow mf1 = patternInstanceManager.getMessageFlow("MyFlowProject", "main.msgflow");
RouteNode routeNode = (RouteNode)mf1.getNodeByName("My Route Node");
RouteNode.FilterTable filterTable = (RouteNode.FilterTable)routeNode.getFilterTable();
Vector<RouteNode.FilterTableRow> filterTableRows = filterTable.getRows();
filterTableRows.get(0).setFilterPattern("value2=\"456\"");
filterTableRows.get(0).setRoutingOutputTerminal("NEWOUT2");
```
# <span id="page-477-0"></span>**Running PHP code**

Use the IBM Integration API to modify a pattern instance to run PHP scripts from within your Java code.

You can run PHP scripts from within the IBM Integration API by using the runScript() method of the PatternInstanceManager object. In the following example, the IBM Integration API runs a PHP script in the com.your.company.domain.code plug-in, templates/script.php.

```
@Override
public void onGeneratePatternInstance (PatternInstanceManager patternInstanceManager) {
 patternInstanceManager.runScript("com.your.company.domain.code", "templates/script.php");
}
```
# <span id="page-477-1"></span>**Saving a message flow file from memory**

Use the IBM Integration API when developing message flow applications to save a message flow from memory.

Save a message flow to a message flow file to preserve additions and modifications that you have made. To save a message flow from memory, use the write() method of the FlowRendererMSGFLOW object. The write() method writes all the changes made using the IBM Integration API to the specified message flow file.

The schema for a message flow is stored in the message flow, and cannot be modified by using the IBM Integration API. When you save your message flow file by using the IBM Integration API, the file is saved to a directory that has the same name as the schema. If the directory does not exist, it is created. For

example, if your message flow is part of the mqsi schema, when you save the message flow file it is saved to the mqsi directory.

The following example shows how to save a message flow in the specified directory by using the write() method. On Windows, if the message flow is part of the mqsi schema, the message flow file is saved to C:\MB\mqsi\main.msgflow.

```
File msgFlow = new File("main.msgflow");
MessageFlow mf1 = FlowRendererMSGFLOW.read(msgFlow);
FlowRendererMSGFLOW.write(mf1,"C:\MB");
```
# <span id="page-478-0"></span>**The IBM Integration API samples**

Explore the samples to learn the basic features that are provided by the IBM Integration API.

# **Deploy BAR**

The Deploy BAR sample deploys a BAR file to an integration server, and displays the outcome. Read about this sample in "Running the IBM [Integration](#page-478-1) API Deploy BAR file sample" on page 467.

# **Modify IBM Integration API samples**

You can modify the IBM Integration API samples, and change various parameters that affect how the samples run. Read "Modifying the IBM [Integration](#page-479-0) API samples" on page 468 and follow the guidance given about possible changes.

# <span id="page-478-1"></span>**Running the IBM Integration API Deploy BAR file sample**

Run the IBM Integration API Deploy BAR file sample to deploy a BAR file to an integration server.

# **Before you begin**

- You must have an integration node and an integration server that are started.
- You must have a BAR file.

# **About this task**

Use the *Deploy BAR file* sample to deploy a BAR file to an integration server, and display the outcome. The *Deploy BARfile* sample consists of one file:

- On Windows: *install\_dir*\server\sample\admin\IntegrationAPI \DeployBAR.java
- On other platforms: *install\_dir*/server/sample/admin/ IntegrationAPI/DeployBAR.java.

1. Run the *Deploy BAR file* sample by compiling and then running DeployBAR.java for your platform, with the parameters *host\_name*, *port\_number*, *int\_server\_name*, and *bar\_file\_name*,

where:

#### *host\_name*

Specifies the host name of the integration node; for example localhost.

#### *port\_number*

Specifies the port number of the integration node; for example 4414.

#### *int\_server\_name*

Specifies the name of the integration server; for example default.

#### *bar\_file\_name*

Specifies the name of the BAR file; for example mybar.bar.

The IBM Integration API connects to the integration node by using the host name and port that are specified. Next, the IBM Integration API deploys the specified BAR file to the specified integration server. The following message is displayed to confirm the actions.

```
Connecting to the integration node running at host_name:port_number...
Discovering integration server 'int_server_name'...
Deploying bar_file_name...
Result = success
```
2. Check the results of the sample by viewing the integration node in the IBM App Connect Enterprise Toolkit.

# <span id="page-479-0"></span>**Modifying the IBM Integration API samples**

Modify the IBM Integration API samples to change the parameters that they use to complete their tasks.

# **About this task**

If you change a sample, you must recompile the source code to implement those changes. For example, you might choose to change the default connection parameters. If you modify these and other values, you change the behavior of the sample.

To modify a sample, perform the following steps:

# **Procedure**

- 1. Set up the environment by following the instructions provided in "Configuring an [environment](#page-455-1) for developing and running custom integration [applications"](#page-455-1) on page 444.
- 2. Locate the source file for the sample that you want to change.

The source files for the samples are located in the following directories:

#### **Deploy BAR sample**

*install\_dir*/server/sample/admin/IntegrationAPI/DeployBar.java

#### **Integration node info sample**

*install\_dir*/server/sample/admin/IntegrationAPI/IntegrationNodeInfo.java

#### **Integration node operations sample**

*install\_dir*/server/sample/admin/IntegrationAPI/ IntegrationNodeOperations.java

- 3. Open the source file, and modify the appropriate parameters.
- 4. Save and recompile the source file.

# **What to do next**

Run the modified sample by following the instructions in the appropriate link:

# <span id="page-480-0"></span>**Managing resources by using the IBM App Connect Enterprise web user interface**

Use the IBM App Connect Enterprise web user interface to manage resources.

# **Before you begin**

Understand how you can access the IBM App Connect Enterprise web user interface. For more information, see ["Accessing](#page-100-0) the web user interface" on page 89.

# **About this task**

You can use the IBM App Connect Enterprise web user interface to manage resources. For more information, see the following topics:

- "Applying a [user-defined](#page-480-1) property override in the IBM App Connect Enterprise web user interface" on [page](#page-480-1) 469.
- "Removing a [user-defined](#page-481-0) property override in the IBM App Connect Enterprise web user interface" on [page](#page-481-0) 470.
- "Update the message flow thread pool by using the IBM App Connect [Enterprise](#page-483-0) web user interface" on [page](#page-483-0) 472.

# <span id="page-480-1"></span>**Applying a user-defined property override in the IBM App Connect Enterprise web user interface**

You can apply a user-defined property override by using the IBM App Connect Enterprise web user interface.

# **Before you begin**

Read the following topics:

- ["User-defined](#page-580-0) properties" on page 569
- "Setting message flow user-defined properties at run time by using the [administration](#page-447-0) REST API" on [page](#page-447-0) 436

# **About this task**

User-defined property overrides are not persistent, which means that they must be reapplied after the integration node or integration server is restarted.

You can also remove a user-defined property override by using the IBM App Connect Enterprise administration REST API, as described in "Removing a [user-defined](#page-481-0) property override in the IBM App Connect [Enterprise](#page-481-0) web user interface" on page 470.

- 1. Start the web user interface, by using one of the following methods:
	- **From the IBM App Connect Enterprise Toolkit:** In the toolkit, right-click the integration node or server and select **Start web user interface** from the menu.
	- **From a web browser:** Enter the URL for the web user interface into a web browser, in the following form:

*protocol*://*hostname*:*port*

where:

- *protocol* is either http or https
- *hostname* is the host that you specified in the **host** property in the .yaml configuration file for the integration node or server (for example, localhost or 127.0.0.1)
- *port* identifies the port that is to be used for the web user interface and the toolkit, and must match the value that you set for the **port** property in the .yaml configuration file. By default the port is set to 4414.

Examples:

https://localhost:4414

or

https://127.0.0.1:4414

- 2. In the web user interface, click the **Open List of Options** icon for the required integration server, and select **Open** from the drop-down menu.
	- If you are viewing all the available servers under the **Servers** tab, the **Open List of Options** icon appears within the tile for each integration server.
	- If you are viewing the content of an integration server under the **Contents** tab, the **Open List of Options** icon appears in the title bar for the integration server.
- 3. Click the **Open List of Options** icon for the required application, and select **Open** from the drop-down menu. The **Open List of Options** icon appears within the tile for each deployed application.
- 4. Click the **Open List of Options** icon for the required message flow, and select **Open** from the dropdown menu. The **Open List of Options** icon appears within the tile for each message flow.
- 5. Select the **Properties** tab for the message flow. The properties tab has a list of properties and a list of user-defined properties.
- 6. Click **Override user-defined-property** to open the **Override user-defined-property** wizard.
- 7. In the drop-down menu in the **Override user-defined-property** wizard, select the user-defined property that you want to override.
- 8. In the **Value** field, type in the new value for the user-defined property.
- 9. Click **Apply**.

The new value appears in the list of user-defined properties. The **Remove override** button appears next to the **Override user-defined-property** button. The **Override user-defined-property** wizard closes.

# <span id="page-481-0"></span>**Removing a user-defined property override in the IBM App Connect Enterprise web user interface**

You can remove a user-defined property override by using the IBM App Connect Enterprise web user interface.

# **Before you begin**

Read the following topics:

- ["User-defined](#page-580-0) properties" on page 569
- "Setting message flow user-defined properties at run time by using the [administration](#page-447-0) REST API" on [page](#page-447-0) 436

You can also apply a user-defined property override by using the IBM App Connect Enterpriseweb user interface. For more information, see "Applying a [user-defined](#page-480-1) property override in the IBM App Connect [Enterprise](#page-480-1) web user interface" on page 469.

# **Procedure**

1. Start the web user interface, by using one of the following methods:

- **From the IBM App Connect Enterprise Toolkit:** In the toolkit, right-click the integration node or server and select **Start web user interface** from the menu.
- **From a web browser:** Enter the URL for the web user interface into a web browser, in the following form:

*protocol*://*hostname*:*port*

where:

- *protocol* is either http or https
- *hostname* is the host that you specified in the **host** property in the .yaml configuration file for the integration node or server (for example, localhost or 127.0.0.1)
- *port* identifies the port that is to be used for the web user interface and the toolkit, and must match the value that you set for the **port** property in the .yaml configuration file. By default the port is set to 4414.

```
Examples:
```

```
https://localhost:4414
```
or

https://127.0.0.1:4414

- 2. In the web user interface, click the **Open List of Options** icon for the required integration server, and select **Open** from the drop-down menu.
	- If you are viewing all the available servers under the **Servers** tab, the **Open List of Options** icon appears within the tile for each integration server.
	- If you are viewing the content of an integration server under the **Contents** tab, the **Open List of Options** icon appears in the title bar for the integration server.
- 3. Click the **Open List of Options** icon for the required application, and select **Open** from the drop-down menu. The **Open List of Options** icon appears within the tile for each deployed application.
- 4. Click the **Open List of Options** icon for the required message flow, and select **Open** from the dropdown menu. The **Open List of Options** icon appears within the tile for each message flow.
- 5. Select the **Properties** tab for the message flow. The properties tab has a list of properties and a list of user-defined properties.
- 6. Click **Remove override** to open the **Remove user-defined property override** wizard.
- 7. In the drop-down menu in the **Remove user-defined property override** wizard, select the userdefined property override that you want to remove.
- 8. Click **Remove**.

The original value of the user-defined property appears in the list of user-defined properties. The **Remove override** button continues to appear next to the **Override user-defined-property** button unless all of the user-defined property overrides are removed. The **Remove user-defined property override** wizard closes.

# <span id="page-483-0"></span>**Update the message flow thread pool by using the IBM App Connect Enterprise web user interface**

You can change the number of threads for a message flow by using the IBM App Connect Enterprise web user interface to update the size of the thread pool for the message flow.

### **Before you begin**

Read the following topic:

• "Workload [management"](#page-2884-0) on page 2873

#### **Procedure**

- 1. Start the web user interface, by using one of the following methods:
	- **From the IBM App Connect Enterprise Toolkit:** In the toolkit, right-click the integration node or server and select **Start web user interface** from the menu.
	- **From a web browser:** Enter the URL for the web user interface into a web browser, in the following form:

*protocol*://*hostname*:*port*

where:

- *protocol* is either http or https
- *hostname* is the host that you specified in the **host** property in the .yaml configuration file for the integration node or server (for example, localhost or 127.0.0.1)
- *port* identifies the port that is to be used for the web user interface and the toolkit, and must match the value that you set for the **port** property in the .yaml configuration file. By default the port is set to 4414.

Examples:

https://localhost:4414

or

https://127.0.0.1:4414

- 2. In the web user interface, click the **Open List of Options** icon for the required integration server, and select **Open** from the drop-down menu.
	- If you are viewing all the available servers under the **Servers** tab, the **Open List of Options** icon appears within the tile for each integration server.
	- If you are viewing the content of an integration server under the **Contents** tab, the **Open List of Options** icon appears in the title bar for the integration server.
- 3. Click the **Open List of Options** icon for the required application, and select **Open** from the drop-down menu. The **Open List of Options** icon appears within the tile for each deployed application.
- 4. Click the **Open List of Options** icon for the required message flow, and select **Open** from the dropdown menu. The **Open List of Options** icon appears within the tile for each message flow.
- 5. Select the **Properties** tab for the message flow.
- 6. Select the **Open List of Options** icon that appears in the title bar for the message flow.
- 7. Click **Update thread pool** to open the **Update thread pool** wizard.
- 8. In the **Thread pool size** field in the **Update thread pool** wizard, type in the new value, or use the up and down arrow keys to select the new value.
- 9. Optional: Select the checkbox for **Start all threads immediately on flow start**.
- 10. Optional: Select the checkbox for **Delete and recreate the thread pool**.
- 11. Click **Apply**.

The new values appear for the following properties in the **Properties** tab for the message flow:

- *Thread capacity*
- *Thread instances start immediately*
- *Threads*
- *Threads in use*

The **Update thread pool** wizard closes.

# <span id="page-484-0"></span>**Administering Java applications**

Manage the Java applications that are deployed to an integration node.

# **About this task**

You can deploy message flows that contain Java applications to an integration node. The Java code is run within a JVM that is created by the integration server. The JVM runs in the same process as other integration node components such as message parsing and nodes that are not Java-based.

Administration of Java applications includes the following tasks:

- "Tuning JVM [parameters"](#page-484-1) on page 473
- "Configuring class loaders for Java [user-defined](#page-484-2) nodes" on page 473
- "Configuring class loaders for [JavaCompute](#page-484-3) nodes" on page 473
- ["Configuring](#page-485-0) class loaders for ESQL routines" on page 474

# <span id="page-484-1"></span>**Tuning JVM parameters**

# **About this task**

Use the **mqsichangeproperties** command to tune the JVM parameters to ensure that there are sufficient resources for all the Java applications that are deployed to the integration server. For more details, see command and JVM parameter values.

# <span id="page-484-2"></span>**Configuring class loaders for Java user-defined nodes**

# **About this task**

Java user-defined nodes are manually installed onto an integration node as either a PAR file or a JAR file. Because PAR and JAR files are only loaded by the integration node on startup, the integration node must be restarted. For more details, see "Packaging a Java [user-defined](#page-2461-0) node " on page 2450.

A PAR file is given its own Java class loader, ensuring that the node classes are isolated from any other node classes.

For more details, see ["User-defined](#page-2462-0) node class loading" on page 2451.

# <span id="page-484-3"></span>**Configuring class loaders for JavaCompute nodes**

# **About this task**

A JavaCompute node is deployed to an integration server as part of a BAR file. A JavaCompute node can specify a Java Class Loader policy to be used by the node. A Java Class Loader policy defines the behavior of the class loaders that are used by the node (see ["JavaCompute](#page-1765-0) node class loading" on page 1754).

If a JavaCompute node specifies a Java Class Loader policy, you must define a policy with the name that is specified by the node (see ["JavaCompute](#page-1765-1) node class loading by using a policy" on page 1754).

# <span id="page-485-0"></span>**Configuring class loaders for ESQL routines**

# **About this task**

You can identify Java methods to invoke from ESQL routines by using the CREATE FUNCTION statement or the CREATE PROCEDURE statement with a LANGUAGE clause of JAVA. You use the EXTERNAL NAME clause of the statement to specify the fully-qualified class and name of the method. To find the Java class that contains a method, the integration node uses the search algorithm that is described in Deploying Java classes. You can optionally specify a Java Class Loader policy when you identify a Java method in this way. The Java Class Loader policy defines the behavior of the class loader that is used to load the class specified in the EXTERNAL NAME clause. If you include a CLASSLOADER clause in a CREATE FUNCTION statement or a CREATE PROCEDURE statement, you must ensure that the corresponding policy is defined on the integration node. For more details, see Java Class Loader policy (JavaClassLoader).

ESQL Java routines and JavaCompute nodes that specify the same Java Class Loader policy share one instance of the class loader. Therefore, the nodes and the routines use the same in-memory version of Java classes, and have access to the same static variables. The class-loading mechanism for ESQL routines is the same as for JavaCompute nodes; for more details, see ["JavaCompute](#page-1765-1) node class loading by using a [policy"](#page-1765-1) on page 1754.

# <span id="page-485-1"></span>**Changing the location of the IBM App Connect Enterprise working directory**

The IBM App Connect Enterprise working directory is the location where components store internal data, such as installation logs, component details, and trace output. The shared-classes directory is also located in the work path directory and is used for deployed Java code. If the working directory does not have enough capacity, redirect the directory to another file system that has enough capacity.

# **About this task**

The IBM App Connect Enterprise working directory [1](#page-485-3) is fixed at installation time so that IBM App Connect Enterprise can always find the information that it needs, and always knows where to store new information.

If you need to change the location (for example, if you do not have enough capacity on the automaticallydesignated file system), do not change the path to the directory; instead, redirect the original working directory to a new location.

**Note:** When you create an integration node, you can specify a separate working directory for that integration node. For more information about this, see the -w *workPath* parameter of the command.

# **Procedure**

- ["Changing](#page-485-2) the location of the working directory on Windows systems" on page 474
- ["Changing](#page-486-0) the location of the working directory on Linux " on page 475

# <span id="page-485-2"></span>**Changing the location of the working directory on Windows systems**

# **About this task**

When you change the location of the IBM App Connect Enterprise working directory, you mount a new partition at the location of the original working directory.

<span id="page-485-3"></span><sup>1</sup> This working directory is sometimes referred to as the IBM App Connect Enterprise work path directory.

To change the location of the working directory on Windows, complete the following steps:

# **Procedure**

- 1. Shut down all IBM App Connect Enterprise services and processes.
- 2. Create a new partition on the system.
	- The new partition can be on the same drive as the original working directory, or on a different drive.
- 3. In the IBM App Connect Enterprise Console, locate the working directory for your installation on the local system by running the following command:

echo %MQSI\_WORKPATH%

- 4. Copy the contents of the working directory to the new partition.
- 5. Delete the contents of the original working directory.
- 6. Open the Computer Management dialog: Click **Start** > **Settings** > **Control Panel** > **Administrative Tools** > **Computer Management**. The Computer Management dialog opens.
- 7. In the left pane of the Computer Management dialog, click **Disk Management**. The new partition that you added, and any existing partitions, are listed in the right pane.
- 8. Right-click the new partition, then click **Change Drive Letter and Paths**. The Change Drive Letter and Paths dialog opens.
- 9. Click **Add**.

The Add Drive Letter or Path dialog opens.

- 10. Ensure that **Mount in the following empty NTFS folder** is selected, then browse to the original working directory location.
- 11. Click **OK**, then click **OK** again.

### **Results**

Any files that IBM App Connect Enterprise creates in the working directory location are stored on the new partition.

# <span id="page-486-0"></span>**Changing the location of the working directory on Linux**

### **About this task**

When you change the location of the IBM App Connect Enterprise working directory, you can either mount a new partition at the location of the original working directory, or you can replace the original working directory with a soft link that points to a new working directory.

To change the location of the working directory on Linux, complete the following steps:

# **Procedure**

- 1. Shut down all IBM App Connect Enterprise services and processes.
- 2. Create a new directory on a suitable file system.
- 3. Locate the working directory for your installation on the local system by running the following command:

echo \$MQSI\_WORKPATH

- 4. Copy the contents of the working directory to the new partition.
- 5. Delete the contents of the original working directory.
- 6. Perform one of the following tasks so that the IBM App Connect Enterprise installation uses the new working directory location:
	- Use the **mount** command to mount the new working directory at the location of the original working directory.
	- Delete the original working directory and replace it with a soft link. Give the soft link the same name as the original working directory and point the link to the new working directory.

### **Results**

Any files that IBM App Connect Enterprise creates in the working directory location are stored in the new location.

# <span id="page-487-0"></span>**Backing up the IBM App Connect Enterprise Toolkit workspace**

The IBM App Connect Enterprise Toolkit workspaces contain your personal settings and data, such as message flow and message set resources. You can have multiple workspaces in different locations, and you can also have references to projects that are in other locations, therefore consider all these locations when you back up your resources.

# **About this task**

The default workspace directory for the IBM App Connect Enterprise Toolkit depends on the platform on which it is running:

- On Windows, the default workspace directory is created at C:\Users\*user\_name*\IBM \ACET12\workspace.
- On Linux, the default workspace directory is created at \$HOME/IBM/ACET12/workspace.

where *user\_ID* is the user name with which you are logged on. Back up files in these locations, and in all other locations in which you have saved workspace files.

The IBM App Connect Enterprise Toolkit workspace directory contains a directory called .metadata, which contains your personal settings and preferences for the IBM App Connect Enterprise Toolkit. If the .metadata directory gets corrupted, you lose these settings, and the IBM App Connect Enterprise Toolkit reverts to the default layout and preferences. If you have not backed up the .metadata directory, you must manually set all preferences again, and import all projects, such as message flow projects, that were displayed in the Application Development view. To back up the .metadata directory, take a copy of the directory.

The IBM App Connect Enterprise Toolkit workspace also contains a directory for each project (for example, a message flow project) that you have created in the IBM App Connect Enterprise Toolkit. These directories contain your data, which you must back up.

Use one of the following methods to back up the data in your workspace.

# **Procedure**

• Export your working projects.

You can export the projects directly as a compressed file. For further information, see *Exporting* in the Eclipse Workbench User Guide.

- Copy the project directories from the workspace directory to another location.
- Copy all your BAR files to back up their contents.

Include all the associated source files when you build your BAR files; you can then save all content by saving only the BAR file. To add resources to a BAR file that is ready for deployment, select **Include source files**, which adds the message flow and message set source files, and the compiled files.

# **What to do next**

If you want to restore the resources, copy the directories back into your workspace directory and import the projects. For instructions, see *Importing* in the Eclipse Workbench User Guide.

# <span id="page-488-0"></span>**Backing up resources**

Back up your integration node components, and the working files associated with integration nodes and the IBM App Connect Enterprise Toolkit, so that you can restore these resources if required.

# **About this task**

Back up your integration node components regularly to ensure that you can return to a known operational state if necessary. In addition to configuration and operation state, the integration node maintains additional resources in its work path, and you can request that these resources are also backed up.

Back up the workspaces you have created in the IBM App Connect Enterprise Toolkit; these resources contain your application development resources; for example message flows and message model schema files. If you use a development repository to store application resources, such as Rational ClearCase, see the documentation associated with that repository to check how you can back up this data.

The following topics tell you how to back up and restore integration nodes and the IBM App Connect Enterprise Toolkit workspace:

- "Backing up the [integration](#page-488-1) node" on page 477
- "Restoring the [integration](#page-489-0) node" on page 478
- "Backing up the IBM App Connect Enterprise Toolkit [workspace"](#page-487-0) on page 476

On distributed systems, you can use the backed up components to restore the integration node only on an identical operating environment. The operating system must be at the same level, and the integration node and queue manager names must be identical.

# <span id="page-488-1"></span>**Backing up the integration node**

Back up the integration node configuration and all associated resources.

# **Before you begin**

Create the [integration](#page-125-0) node.

# **About this task**

You can back up the integration node and its resources to preserve the current state of the integration node configuration. You can use the backup file that is created to restore an integration node in an identical operating environment: the operating system must be at the same level, and the integration node and queue manager names must be identical.

You can run this command for an integration node that is active. However, you must not take a backup while the integration node is processing configuration changes and deployments; the backup file created might contain incomplete information. If the file contains partial records, you cannot use it to restore the integration node at a later time.

To ensure that the backup is complete and correct, take a backup either when the integration node is not processing a configuration change (such as a deployment or change property) or when the integration node is stopped.

1. If you want to back up an active integration node, check that no configuration change requests are in progress.

For example, if you are changing integration node properties, or have initiated a deployment, wait for these actions to complete before you back up the integration node. Active message flows are unaffected by the backup process.

If you prefer, you can stop the integration node before you take a backup by using the **mqsistop** command.

2. Back up the integration node.

Specify the integration node name and the location in which the backup file is created. You can also optionally specify the name of the backup file, and the name of a file to which a detailed trace is written.

• Run the **mqsibackupbroker** command, specifying the integration node name and the directory to which the backup file is written.

For example, to back up an integration node on Windows, enter the following command:

**mqsibackupbroker** INODE -d c:\MQSI\BACKUP

3. When the command has completed successfully, you can continue to use the integration node.

If you stopped the integration node, restart it by using the **mqsistart** command.

#### **Results**

The current integration node configuration is saved in the backup file. Keep the file safe so that you can restore the integration node at a later date if required.

# <span id="page-489-0"></span>**Restoring the integration node**

Restore an integration node configuration that you backed up previously.

# **Before you begin**

Back up the [integration](#page-488-1) node.

### **About this task**

You can restore an integration node on a computer that has an identical configuration by using the backup file that you created. The operating system must be at the same level, and the integration node and queue manager names must be identical.

# **Procedure**

1. If you have deleted the integration node and it no longer exists, or if you are restoring it on a different computer, create it by using the **mqsicreatebroker** command.

Use the same name and parameters that you used for the integration node that you backed up.

2. If the integration node is running, stop it by using the **mqsistop** command.

If you intend to restore common configuration information from other integration nodes that you have configured on this computer, you must also stop all the integration nodes that share this common information. For example, you can restore profile information from common files.

3. Restore the integration node.

Specify the integration node name and the name and location of the backup file. If you want to restore common configuration information, or if you want a trace of the actions that are taken, specify the appropriate parameters for your platform.

• Run the **mqsirestorebroker** command.

For example, to restore an integration node on Windows, enter the following command:

**mqsirestorebroker** WBRK\_BROKER -d c:\MQSI\BACKUP -a mybroker.zip

4. When the command has completed successfully, start the integration node by using the **mqsistart** command. If the integration node has an associated queue manager, it must be running before you restart the integration node.

### **What to do next**

The integration node configuration has been restored; you can continue your work with this integration node.

