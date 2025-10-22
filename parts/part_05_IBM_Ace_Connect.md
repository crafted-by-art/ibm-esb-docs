# <span id="page-2474-0"></span>**Chapter 7. Deploying integration solutions**

Deployment is the process of transferring the development resources for an integration solution to the runtime environment. The development resources are deployed to an integration server or to the cloud. To deploy an integration solution to a production environment, you can package your development resources into a single file for transfer to the production environment.

# **About this task**

To develop an integration solution, you might need to create a number of resources such as message flows, subflows, message models, maps, Java code, and ESQL files.

You can store your development resources in applications or libraries. If some of your resources are used by multiple applications, you can store those resources in a static library or a shared library. To understand the difference between static libraries and shared libraries, see ["Libraries"](#page-1956-0) on page 1945. You can then deploy the resources by deploying the applications and libraries that contain the resources.

During the development of a solution, you can deploy the development resources directly to an integration server by using options in the IBM App Connect Enterprise Toolkit. By using this approach, you can quickly verify changes as you develop your solution; see ["Deploying](#page-2475-0) integration solutions during [development"](#page-2475-0) on page 2464.

When you are ready to deploy your solution to a production environment, you can package the resources into a BAR file. You can add applications and libraries to the BAR file. If your solution contains message flows or other resources that are in an integration project, you can add these resources individually to the BAR file. If you use policies to override the properties that are set on the message flows and message flow nodes, you also add these policies to the BAR file.

You can also include version information in your resources so that you can match the packaged or deployed resources with the resources that you maintain in a source control system.

For more information, see ["Packaging](#page-2476-1) integration solutions" on page 2465.

Before you deploy your solution to a production environment, you can customize the BAR file to configure the solution for any differences between the development environment and the production environment.

You can also choose to precompile the resources that the BAR file contains (such as XML schema, DFDL schema, and graphical data maps), so that they are ready to run when the integration server starts. This reduces the time that it takes for the deployed application to start processing messages. For more information, see the command.

When your BAR file is configured, you can deploy it to a production environment; see ["Deploying](#page-2491-0) integration solutions to a production [environment"](#page-2491-0) on page 2480. Your production environment could be IBM App Connect Enterprise or IBM App Connect on IBM Cloud.

When an integration solution is no longer required, you can remove the integration solution from your environment; see "Deleting deployed [resources"](#page-330-1) on page 319. If you want to redeploy your solution, you must first delete the existing deployed solution and then deploy again.

You can also deploy IBM App Connect Enterprise to IBM Cloud Private, by using Helm Charts. For more information, see IBM App Connect in containers.

# <span id="page-2475-0"></span>**Deploying integration solutions during development**

During development, you can deploy a solution directly to an integration server by using options in the IBM App Connect Enterprise Toolkit.

# **Before you begin**

You must have an integration server in the IBM App Connect Enterprise Toolkit that you can deploy resources to. For more information, see ["Configuring](#page-183-0) an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172.

# **About this task**

The mode in which IBM App Connect Enterprise is running can affect the number of integration servers and message flows that you can deploy. For more information, see ["Restrictions](#page-16-0) that apply in each [operation](#page-16-0) mode" on page 5.

If you are developing a solution and you want to test the solution or some of the solution resources quickly, you can deploy the resources that you want to test directly to an integration server. You can deploy the following resources:

- An application or library
- A message flow that is contained in an integration project
- A subflow that is defined in a .subflow file and contained in an integration project
- One or more policies that are contained in a policy project

For prerequisites and guidelines that are associated with the deployment of integration solutions, see ["Deployment](#page-2476-0) rules and guidelines" on page 2465.

# **Procedure**

In the IBM App Connect Enterprise Toolkit, deploy your resources by using one of the following methods:

- Use drag-and-drop:
	- a) In the **Application Development** pane, select the resources that you want to deploy.
	- b) Drag the resources onto an integration server in the **Integration Explorer** pane.
- Use menu options that are associated with the resource:
	- a) In the **Application Development** pane, right-click the resource that you want to deploy and click **Deploy**.
	- b) In the **Integration Explorer** pane, select the integration server where you want to deploy the resource and click **Finish**.

Repeat these steps to deploy any other resources that you want to deploy.

- Use menu options that are associated with the integration server:
	- a) In the **Integration Explorer** pane, right-click the integration server where you want to deploy your resources, and click **Deploy**.
	- b) Select the type of resource that you want to deploy to see a list of available resources of that type that can be deployed.
	- c) Select the resource that you want to deploy and click **OK**.

Repeat these steps to deploy any other resources that you want to deploy.

# **Results**

Your solution resources are deployed. One or more BAR files are generated automatically, and deployed to the integration server. You can find these BAR files in the **GeneratedBarFiles** folder in the Application Development view. If you deploy an application that refers to a static library, the static library is added to the same BAR file as the application. If you deploy an application that refers to a shared library, you must first deploy the shared library; a separate BAR file is generated for the shared library.

# <span id="page-2476-0"></span>**Deployment rules and guidelines**

When you deploy all or part of an integration solution to an integration server, you must adhere to a number of rules.

Check the following list for any rules or guidelines for deploying all or part of your integration solution:

- If you are deploying an application that depends on a shared library, you must deploy the shared library with the application or before you deploy the application.
- If you deploy a message flow that is contained in an application or static library, the whole application or library is deployed; you cannot deploy a message flow on its own if the message flow belongs to an application or static library. You cannot store a message flow in a shared library.
- If you deploy a message flow that contains a subflow that is defined in a .subflow file, you must deploy the subflow to the same integration server. You must deploy the subflow with the message flow or before you deploy the message flow.
- If you redeploy a subflow that is defined in a .subflow file to an integration server, any message flows that use the subflow in that integration server are stopped and restarted. When the message flows restart, they use the updated subflow.
- If you deploy an application or library to an integration server where the application or library already exists, the existing application or library and its contents are removed, before the new application or library is deployed.
- If you are deploying a message flow that uses one or more Mapping nodes, see Deploying message maps.
- If you are deploying a message flow that uses WebSphere Adapters, see ["WebSphere](#page-2486-0) Adapters [resources"](#page-2486-0) on page 2475.
- If your message flows call .NET code from a .NETCompute node or from ESQL, you must distribute the assemblies to every integration server that uses these message flows. For more information, see "Deploying .NET [assemblies"](#page-1804-1) on page 1793.
- If your BAR file contains a mixture of resources that are compiled and resources that are not compiled, you might see unexpected results. For example, if you select the **Compile and in-line resources** option to create a BAR file that contains an ESQL file and a message flow, the ESQL is embedded in the compiled message flow (.cmf) file. If you then update the ESQL and add it to the BAR file with the **Compile and in-line resources** option cleared, the ESQL file is added as an individual resource, but the .cmf file uses the original ESQL because the original ESQL remains embedded in the .cmf file. To avoid confusion, select one of the following deployment options:
	- 1. Deploy all the resources (for example .msgflow, .subflow, and .esql) as source code.
	- 2. Deploy all the resources in the compiled form. This deployment method requires that all the subflows are implemented in .msgflow files. As a result, all the flow, subflow, and ESQL code is inlined into the parent CMF file. This method does not allow the same flexibility as the source code deployment, but it does provide an unambiguous runtime behavior.

For other limitations when using CMF files, see BAR file [contents:](#page-2483-0) Message flows.

# <span id="page-2476-1"></span>**Packaging integration solutions**

If you package your integration solution, you can control the deployment of the solution into your production environment. You package integration solutions by adding the required resources to a BAR file.

# **Before you begin**

Develop and test the integration solutions that you want to deploy; see Chapter 6, ["Developing](#page-492-0) integration [solutions,"](#page-492-0) on page 481 and "Testing and [troubleshooting](#page-658-0) message flows" on page 647.

You can deploy some individual resources without packaging them manually; see ["Deploying](#page-2475-0) integration solutions during [development"](#page-2475-0) on page 2464.

However, you can deploy all your integration solution resources together if you package them in a single BAR file, then deploy the BAR file.

You can also include version information in your resources so that you can match the packaged or deployed resources with the resources that you maintain in a source control system; see ["Version](#page-2477-0) and keyword [information](#page-2477-0) for deployable resources" on page 2466.

# **Procedure**

To package resources into a BAR file, complete the following steps:

- 1. Create a BAR file; see ["Creating](#page-2480-0) a BAR file" on page 2469.
- 2. Add resources to the BAR file; see "Adding [resources](#page-2481-0) to a BAR file" on page 2470.

# **What to do next**

- 1. Optional: Prepare your packaged solution for deployment by configuring properties with the appropriate values for your production environment.
- 2. Deploy your BAR file to an integration server, to IBM Integration Bus on Cloud, or to IBM App Connect on IBM Cloud; see "Deploying integration solutions to a production [environment"](#page-2491-0) on page 2480.

# <span id="page-2477-0"></span>**Version and keyword information for deployable resources**

You can add a version and other custom keyword values to deployable resources during development and then check the versions of resources that are packaged in BAR files, or deployed to an integration server.

The ability to add version information to your resources is particularly useful if you use a source control system to manage your resources. The version information that you add to your resources can be viewed when the resources are packaged into a BAR file ready for deployment, and when the resources are deployed to an integration server. You can use the version information to match the versions of the packaged or deployed resources with the versions of the resources that you store in your source control system.

For information about adding and viewing version and keyword information in your deployable resources, see the following topics:

- "Adding version information and custom keyword values to your [development](#page-2477-1) resources" on page 2466
- "Viewing version [information](#page-2479-0) and custom keyword values in your packaged solutions" on page 2468
- "Viewing version [information](#page-330-0) and custom keyword values in your deployed solutions" on page 319

# <span id="page-2477-1"></span>**Adding version information and custom keyword values to your development resources**

You can add a version and other custom keyword values to deployable resources during development.

# **About this task**

Version information is assigned to a development resource by including the following string in the source code of the resource:

\$MQSI\_VERSION=*VersionIdentifier* MQSI\$

For example:

\$MQSI\_VERSION=v1.0 MQSI\$

Custom keywords are assigned to a development resource by including the following string in the source code of the resource:

\$MQSI *KeywordName*=*KeywordValue* MQSI\$

For example:

\$MQSI Author=John Smith MQSI\$

**Note:** Do not use BAR as a keyword name. The BAR keyword is associated with each object automatically when it is deployed and it contains the full path name of the BAR file that deployed the object.

**Note:** Do not use the following characters within keywords because they cause unpredictable behavior:

^ \$ . | \ < > ? + \* = & [ ] ( )

You can use these characters in the values that are associated with keywords; for example:

- \$MQSI RCSVER=\$id\$ MQSI\$ is acceptable (RCSVER is a valid keyword name).
- \$MQSI \$name=Fred MQSI\$ is not acceptable (\$name is not a valid keyword name).

The method for adding version information, custom keywords, and custom keyword values to the source code varies depending on the resource type. The following table describes a method that you can use to add version and custom keyword information to each type of resource:

| Resource<br>type              | Method<br>to<br>add<br>version<br>and<br>custom<br>keywords                                                                                                                                                                                                                                                                                                                                                                                                                                              |  |  |
|-------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|--|
| Message<br>flows              | Add the VersionIdentifier<br>to<br>the<br>Version<br>field<br>in<br>the<br>message<br>flow<br>properties.<br>Information<br>added<br>to<br>the<br>Version<br>field<br>does<br>not<br>need<br>to<br>be<br>encased<br>in<br>\$MQSI<br>tags.                                                                                                                                                                                                                                                                |  |  |
|                               | Add<br>custom<br>keyword<br>strings<br>to<br>the<br>Short<br>Description<br>or<br>Long<br>Description<br>fields<br>in<br>the<br>message<br>flow<br>properties<br>by<br>using<br>the<br>IBM App Connect<br>Enterprise<br>Toolkit<br>or<br>the<br>web<br>user<br>interface.                                                                                                                                                                                                                                |  |  |
| Subflows                      | Add the VersionIdentifier<br>to<br>the<br>Version<br>field<br>in<br>the<br>subflow<br>properties.<br>Information<br>added<br>to<br>the<br>Version<br>field<br>does<br>not<br>need<br>to<br>be<br>encased<br>in<br>\$MQSI<br>tags.                                                                                                                                                                                                                                                                        |  |  |
|                               | Add<br>custom<br>keyword<br>strings<br>to<br>the<br>Short<br>Description<br>or<br>Long<br>Description<br>fields<br>in<br>the<br>subflow<br>properties<br>by<br>using<br>the<br>IBM<br>App<br>Connect<br>Enterprise<br>Toolkit<br>or<br>the<br>web<br>user<br>interface.                                                                                                                                                                                                                                  |  |  |
|                               | Note: If<br>you<br>use<br>Compile and in-line resources<br>when<br>you<br>build<br>your<br>BAR<br>file,<br>you<br>must<br>use<br>a<br>different<br>keyword<br>in<br>each<br>instance<br>of<br>a<br>subflow.<br>Only<br>the<br>first<br>recorded<br>instance<br>of<br>each<br>keyword<br>within<br>the<br>message<br>flow<br>.cmf file<br>is<br>available<br>to<br>applications<br>that<br>use<br>the<br>IBM<br>Integration<br>API, which includes<br>the IBM<br>App<br>Connect<br>Enterprise<br>Toolkit. |  |  |
|                               | The<br>order<br>that<br>subflows<br>appear<br>in<br>the<br>.cmf<br>file<br>is<br>not<br>guaranteed.                                                                                                                                                                                                                                                                                                                                                                                                      |  |  |
| Applications and<br>Libraries | It<br>is<br>not<br>possible<br>to<br>add<br>version<br>or<br>custom<br>keyword<br>strings<br>to<br>an<br>application<br>or<br>library<br>during<br>development.<br>Instead,<br>you<br>must<br>complete<br>the<br>following<br>steps:                                                                                                                                                                                                                                                                     |  |  |
|                               | 1.<br>Create<br>a<br>keywords.txt<br>file.                                                                                                                                                                                                                                                                                                                                                                                                                                                               |  |  |
|                               | 2.<br>Add<br>the<br>version<br>or<br>custom<br>keyword<br>strings<br>to<br>the<br>keywords.txt<br>file.                                                                                                                                                                                                                                                                                                                                                                                                  |  |  |
|                               | 3.<br>Package<br>the<br>application<br>or<br>library<br>in<br>a<br>BAR<br>file.                                                                                                                                                                                                                                                                                                                                                                                                                          |  |  |
|                               | 4.<br>Add the keywords.txt<br>file<br>to<br>the<br>META-INF<br>directory<br>within<br>the<br>.appzip, .libzip, or .shlibzip file that is in the BAR<br>file.                                                                                                                                                                                                                                                                                                                                             |  |  |

For information about viewing version or custom keyword information in your packaged or deployed resources, see the following topics:

- "Viewing version [information](#page-2479-0) and custom keyword values in your packaged solutions" on page 2468
- "Viewing version [information](#page-330-0) and custom keyword values in your deployed solutions" on page 319

# <span id="page-2479-0"></span>**Viewing version information and custom keyword values in your packaged solutions**

You can view version and custom keyword information in your packaged resources.

# **About this task**

If version or custom keyword information was added to your resources during development, you can view the values in a BAR file by using the following methods:

- "Viewing version [information](#page-2479-1) by using the BAR file editor" on page 2468
- "Viewing version and custom keyword information by using the [mqsireadbar](#page-2479-2) command" on page 2468

# <span id="page-2479-1"></span>*Viewing version information by using the BAR file editor*

# **Procedure**

To view the version that is associated with the resources that are packaged in a BAR file by using the BAR file editor, complete the following steps:

1. Open the BAR file in the IBM App Connect Enterprise Toolkit.

The BAR file opens in the BAR file editor.

2. Expand the entries in the **Name** column to see all the resources in the BAR file.

### **Results**

If any of the resources have a version, the value is displayed in the **Version** column. It is not possible to view custom keywords and values by using the BAR file editor.

# <span id="page-2479-2"></span>*Viewing version and custom keyword information by using the mqsireadbar command*

# **Procedure**

From the command environment (on Linux) or the IBM App Connect Enterprise Console (on Windows), type the following command:

```
mqsireadbar -b BARFileName -r
```
where *BARFileName* is the fully qualified name of your BAR file.

# **Results**

The content of the BAR file is listed. If a resource has a version or custom keyword value, the values are listed under the resource name. For example, in the following system output, you can see that the ESQL resource has an associated version (esql2.0) and custom keyword and value (Author = John Smith).

```
BIP1052I: Reading Bar file using runtime mqsireadbar...
Error Handler Message Flowsproject.generated.bar:
 Error Handler Message Flows.appzip (12/06/15 17:46):
 Error_Handler.esql (12/06/15 17:46):
 application.descriptor (12/06/15 17:46):
 Main_Flow.msgflow (12/06/15 17:46):
 Error_Handler.subflow (12/06/15 17:46):
 Main_Flow.esql (12/06/15 17:46):
```

```
 Author = John Smith
 VERSION = esql2.0
 Deployment descriptor:
 startMode
 javaIsolation
 Error_Handler#Check Backout Count.dataSource
 Error_Handler#Check Backout Count.connectDatasourceBeforeFlowStarts
 Error_Handler#Copy Message.dataSource
...
```
# **What to do next**

For information about adding version or custom keyword information to your development resources, or viewing version or custom keyword information in your deployed resources, see the following topics:

- "Adding version information and custom keyword values to your [development](#page-2477-1) resources" on page 2466
- "Viewing version [information](#page-330-0) and custom keyword values in your deployed solutions" on page 319

# <span id="page-2480-0"></span>**Creating a BAR file**

Create a separate BAR file for each configuration that you want to deploy.

# **About this task**

When you are ready to deploy your solution to a production environment, you can package the resources into a BAR file. You can add applications and libraries to the BAR file. If your solution contains message flows or other resources that are in an integration project, you can add these resources individually. If you have policies that can be used to override message flow and message flow node properties at run time, you also add them to the BAR file. When you have added all the resources that are required by your solution to your bar file, you can deploy the BAR file to an integration server.

The following instructions describe how to create a BAR file.

# **Creating a BAR file with the IBM App Connect Enterprise Toolkit**

# **About this task**

When you create a BAR file by using the IBM App Connect Enterprise Toolkit, by default it is created in an integration project called **BARfiles**. In the Application Development view, the new BAR file is shown under the **BARfiles** integration project, in a folder called BARs. You can customize the default location of BAR files by setting a preference (**Window** > **Preferences** > **Integration Development** > **Build BAR**).

To create a BAR file by using the IBM App Connect Enterprise Toolkit, complete the following steps:

#### **Procedure**

- 1. Click **File** > **New** > **BAR file**.
- 2. Select the location for your BAR file.

You can select an existing application, library, or integration project, or you can create a new integration project by clicking **New**.

- 3. Enter a name for the BAR file that you are creating.
- 4. Click **Finish**.

# **Results**

A file with a .bar extension is created and is displayed under the application, library, or integration project, in a folder called BARs. The BAR File editor opens. All BAR files are also shown in a separate category in the Application Development view called BARs. Each BAR file that is listed here displays information about the project in which the BAR file is stored.

# **What to do next**

Add files to the BAR file by following the instructions in "Adding [resources](#page-2481-0) to a BAR file" on page 2470.

# <span id="page-2481-0"></span>**Adding resources to a BAR file**

To deploy a group of related resources to an integration server, include them in a BAR file.

# **Before you begin**

Create a BAR file for each configuration that you want to deploy. For more information, see ["Creating](#page-2480-0) a BAR file" on page [2469](#page-2480-0).

# **About this task**

You can add any deployable resources from the workspace to a BAR file. If you select **Add workspace project source files**, the source and project files for all message flows, message model schema files, message sets, or other deployable resources in the BAR file are included. If you do not add the source and project files to the BAR file, make sure that you keep a copy of the source and project files because you cannot regenerate the development resources from the compiled resources that are in the BAR file. If you add the source and project files to the BAR file, make sure that you keep a copy of the BAR file because you cannot regenerate the BAR file or from the deployed resources on an integration server.

For more information about the files that you can include in a BAR file, see "BAR file [contents"](#page-2483-1) on page [2472](#page-2483-1).

To add files to a BAR file by using the IBM App Connect Enterprise Toolkit, complete the following steps.

# **Procedure**

1. Open the BAR file by double-clicking it.

The contents of the BAR file are shown in the BAR File editor. (If the BAR file is new, this view is empty.)

- 2. On the **Prepare** tab of the BAR File editor, select deployable workspace resources to add to the BAR file:
	- Click **Applications, shared libraries, services, and REST APIs** to see a list of these resources that can be deployed. If you select an application, shared library, or service, all the contained resources are deployed with that container.
	- Click **Policies** to see a list of policy projects that can be deployed. You can add multiple policy projects to the BAR file. Properties that are set in these policies override the properties that are set on deployed message flows, message flow nodes, and the integration server at run time.
	- Click **Message flows, static libraries, and other message flow dependencies** to see the individual resources that you can deploy directly to the integration server. After these resources are deployed, they are visible to all other deployed resources in the same integration server.

#### **Note:**

- If an application refers to a shared library, that library must be deployed before or with the application. A shared library can be deployed in the same BAR file as an application that refers to it, or the application and referenced shared library can be deployed in separate BAR files.
- If an application that you select refers to one or more static libraries, those libraries are added to the application .appzip file as nested .libzip files. These referenced static libraries are private and are not accessible to resources outside the application. Therefore, those static libraries are not selected on the **Prepare** tab by default. However, if you want to deploy a static library as an integration server-level library, which is accessible to other resources, select the static library to

deploy it separately. A .libzip file is created for that static library and added to the BAR file at root level.

- If you select a static library that refers to other static libraries, those referenced libraries are also added to the BAR file as .libzip files.
- If the application that you select refers to one or more .NET application domains, those application domains are added to the BAR file at root level as a .appdomainzip file.
- You cannot add an integration project to a BAR file. Instead, add the individual resources that are contained in the integration project to the BAR file.
- If your solution contains Java code or message sets, you must compile these resources and add the compiled resources to the BAR file; see ["Packaging](#page-2485-0) resources that include Java code or message sets" on page [2474](#page-2485-0).
- If a message flow that you select contains one or more WebSphere Adapters nodes, a dialog box opens so that you can identify the following resources:
	- One or more WebSphere Adapters components to be used by the WebSphere Adapters nodes.
	- One or more libraries that contain an XSD for the business objects that are used by the WebSphere Adapters nodes

For more information about including WebSphere Adapters in a BAR file, see "Including [WebSphere](#page-2486-1) Adapters [resources](#page-2486-1) in a BAR file" on page 2475.

3. Optional: To include source files, select **Add workspace project source files**.

If you select **Add workspace project source files**, source projects for all applications, libraries, and other compiled resources are added to the src folder of the BAR file.

- 4. Optional: To remove existing content from the BAR file before you build the new BAR file, select **Remove contents of BAR before building**.
- 5. Optional: If you are adding a message flow to a BAR for a second time, and used the **Manage** tab to change flow parameters, select **Override configurable property values** to reset configuration settings. If this control is cleared, existing settings are left in place when a flow is replaced.
- 6. Optional: To include message flows as compiled message flow (.cmf) files, and to include ESQL code directly in the .cmf file of each message flow that references an ESQL file, select **Compile and inline resources**. By default, when you add a message flow to a BAR file, it is added as a .msgflow file. By default, each ESQL file that is referenced by one or more of your message flows is deployed as an individual resource, and can be accessed by multiple .msgflow files.

If any of the flows that you add to your BAR file contain a subflow that is defined in a .msgflow file, you must select **Compile and in-line resources**.

7. Click **Build and Save**.

# **Results**

The **Manage** tab lists the files that are now in your BAR file. Expand your applications and libraries to view their contents. Compiled resources in the BAR file are shown in alphabetical order in the tree. You can edit only root elements. For example, if you added an application to the BAR file, you can rename the .appzip file or add comments to it. You cannot edit the resources inside the .appzip file, but you can edit the configurable properties for those resources.

You cannot remove individual resources from .appzip, .appdomainzip, .libzip, or .shlibzip files. To remove these resources, you must remove the application, .NET application domain, or library.

You can choose not to display your source files by selecting **Built resources** or **Configurable properties** from the list in the **Filter by** menu.

# **What to do next**

Complete one or both of the following tasks:

• Deploy the BAR file; see "Deploying integration solutions to a production [environment"](#page-2491-0) on page 2480.

# <span id="page-2483-1"></span>*BAR file contents*

The BAR file is a compressed file to which you can add a number of deployable resources.

When you select resources to add to the BAR file, the following files are added for each resource type:

#### **Applications**

A .appzip file for each application.

The .appzip file contains all resources that belong to the application, such as .msgflow, .cmf, .esql, .map, .xsd, and any message set .dictionary and .xsdzip files. If an application refers to one or more libraries, .libzip or .shlibzip files for the referenced libraries are also added to the BAR file.

#### **Static libraries**

A .libzip file for each static library.

This file contains all resources that belong to the static library, such as .msgflow, .cmf, .esql, .map, .xsd, and any message set .dictionary and .xsdzip files. If a static library refers to other static libraries, .libzip files for the referenced libraries are also added to the BAR file.

#### **Shared libraries**

A .shlibzip file for each shared library.

This file contains all resources that belong to the shared library, such as .cmf, .esql, .map, .xsd, and any message set .dictionary and .xsdzip files. If a shared library refers to other shared libraries, .shlibzip files for the referenced libraries are also added to the BAR file.

#### <span id="page-2483-0"></span>**Message flows**

• If you select **Compile and in-line resources** in the BAR File editor, a .cmf file is added to the BAR file for each message flow. This file is a compiled version of the message flow.

The following limitations apply when you are testing compiled message flows:

- You cannot use the Flow Exerciser with compiled message flows.
- You cannot set debugger breakpoints on connections in compiled message flows.
- The flow diagram that is shown in the web user interface does not match how the flow is shown in the IBM App Connect Enterprise Toolkit.
- Monitoring events and statistics records do not match the points in the original flow diagram.
- If you do not select **Compile and in-line resources** in the BAR File editor, a .msgflow file is added to the BAR file for each message flow. This file contains a definition for the message flow. This file is not compiled.

You cannot add the same message flow to a BAR file as both a .cmf file and a .msgflow file. If your flow contains one of the following nodes, you cannot add the flow as a .msgflow file:

- A user-defined node that is created from a subflow
- A subflow node that represents a subflow that is defined in a .msgflow file
- A WebSphere Message Broker Version 7.0 Mapping node

#### **Subflows**

A .subflow file for each subflow that is contained in an integration project. This file is not compiled.

Subflows that are defined in .msgflow files are not displayed in the BAR file as separate items, and are added to the BAR file automatically when the BAR file is built. To include these subflows, you must add only the parent flow. Subflows that are defined in .subflow files are displayed in the BAR file as separate items and can be deployed as individual resources.

#### **.NET assemblies**

A .appdomainzip file for each AppDomain that contains .NET assemblies that are used by a message flow in the BAR file.

.NET assemblies that are required by .NETCompute nodes in message flows are added to the BAR file from your integration project automatically when you add the message flow.

#### **Message set dictionaries**

A .dictionary file for each message set dictionary.

#### **DFDL, XML schema, or WSDL files**

The following files are added:

- A .xsd file for each DFDL or XML schema file that is defined in an application or library.
- XSD compressed files (.xsdzip) for each XML schema and WSDL that is defined in a message set.

#### **XML files, stylesheets, and XSLT files**

XML files (.xml), stylesheets (.xsl), and XSLT files (.xslt), if required by nodes in the message flows that you added to this BAR file. For example, the XSLTransform node might require these files.

XML and XSL files are added to the BAR file automatically if they are required by the flow

#### **JAR files**

JAR files (.jar), if required by JavaCompute nodes in the message flows that you added to this BAR file.

JAR files that are required by JavaCompute nodes in message flows are added to the BAR file from your Java project or integration project automatically when you add the message flow.

JAR files that are available to the integration server include JAR files that you deployed and JAR files that exist in the classes directories in the installation directory. For example, the files IntegrationAPI.jar, jplugin2.jar, and javacompute.jar are always visible to the integration server, and do not have to be deployed separately.

#### **WebSphere Adapter files**

Inbound or outbound adapter files (.inadapter or .outadapter), if required by WebSphere Adapter nodes (for example, the SiebelInput node) in the message flows that you added to this BAR file.

#### **ESQL files**

- If you select **Compile and in-line resources** in the BAR File editor, ESQL code is embedded in the .cmf file that references it.
- If you do not select **Compile and in-line resources** in the BAR File editor, ESQL files (.esql) are added to the BAR file as individual resources.

If your BAR file contains a mixture of resources that are compiled and resources that are not compiled, you might see unexpected results. For example, if you select the **Compile and in-line resources** option to create a BAR file that contains an ESQL file and a message flow, the ESQL is embedded in the compiled message flow (.cmf) file. If you then update the ESQL and add it to the BAR file with the **Compile and in-line resources** option cleared, the ESQL file is added as an individual resource, but the .cmf file uses the original ESQL because the original ESQL remains embedded in the .cmf file. To ensure that all your resources are either compiled or not compiled, when you change the **Compile and in-line resources** option, also select **Remove contents of BAR before building**, and rebuild the BAR file.

#### **Graphical maps**

A .map file for each graphical data mapping routine.

#### **Policies**

A .policyxml file for each policy.

The .policyxml file contains a list of property values that override, at run time, properties that are set on deployed message flows, message flow nodes, or the integration server.

#### **Other files that you might want to associate with this BAR file**

You might want to include Java source files, .msgflow files, or .wsdl files for future reference. BAR files can contain all files types. If you choose to include source files in the BAR file, source projects for all applications, libraries, and other compiled resources are added to the src folder of the BAR file.

# <span id="page-2485-0"></span>*Packaging resources that include Java code or message sets*

Compile Java code and message sets so that you can add them to a BAR file.

# **About this task**

You can use the **mqsipackagebar** command to create BAR files on computers that do not have IBM App Connect Enterprise Toolkit installed. This command adds only deployable resources to the BAR file, so if you want to add message sets or Java code you must first compile them to create deployable resources. For more information about the **mqsipackagebar** command, see command.

You can compile resources by using the **mqsicreatebar** command, or by using the IBM App Connect Enterprise Toolkit. If you use the IBM App Connect Enterprise Toolkit, you can either compile resources in the current workspace or you can compile resources in selected projects.

If you want to use the **mqsipackagebar** command to create BAR files from source files that are stored in a version control system, use one of the following processes to ensure that your message sets and Java code are compiled before you create a BAR file:

- Use the **mqsicreatebar** command to compile message sets and Java code that are stored in the version control system. You might use this command as part of an automated process.
- Ensure that your message sets and Java code are compiled before you add them to the version control system by using the IBM App Connect Enterprise Toolkit.

### **Procedure**

To compile your message sets and Java code, complete one of the following steps:

- To compile message sets and Java code by using the **mqsicreatebar** command, complete the following steps. For more information about the **mqsicreatebar** command, see command.
	- a) Open a command window that is configured for your environment.
	- b) Enter the following command:

**mqsicreatebar** -data *workspace* -compileOnly

where *workspace* is the fully qualified path to the workspace that contains the message set projects or Java projects that you want to compile.

Your message sets are compiled into .dictionary, or .xsdzip files. Your Java code is compiled into .jar files.

- To compile all message sets and Java code in the current workspace by using the IBM App Connect Enterprise Toolkit, complete the following steps:
	- a) Click **Project** > **Build for mqsipackagebar**.

The **Build Information** window shows the directories in which the compiled resources are created. Your message sets are compiled into .dictionary, or .xsdzip files. Your Java code is compiled into .jar files.

- b) Click **OK**.
- To compile message sets and Java code in selected projects by using the IBM App Connect Enterprise Toolkit, complete the following steps:
	- a) In the Application Development view, right-click the message set project or Java project that you want to compile. Click **Build for mqsipackagebar**.

The **Build Information** window shows the directories in which the compiled resources are created. Your message sets are compiled into .dictionary, or .xsdzip files. Your Java code is compiled into .jar files.

b) Click **OK**.

# **What to do next**

Run the **mqsipackagebar** command to create your BAR file, see ["Creating](#page-2480-0) a BAR file" on page 2469.

### <span id="page-2486-1"></span>*Including WebSphere Adapters resources in a BAR file*

Deploy the resources that are generated when you run the **Adapter Connection** wizard by adding them to a BAR file.

# **Before you begin**

• Read ["WebSphere](#page-1061-0) Adapters nodes" on page 1050.

# **About this task**

To deploy the message flow successfully, you must deploy the WebSphere Adapters component in the same application, static library, or BAR file as your message flow. If the WebSphere Adapters component is not available, deployment of the message flow fails. The following list includes the file extensions of the resources that you deploy:

- .msgflow (the message flow)
- .inadapter (the inbound WebSphere Adapters component)
- .outadapter (the outbound WebSphere Adapters component)
- Optional: .appzip (an application)
- Optional: .libzip (a static library)
- Optional: .shlibzip (a shared library)

For more information, see ["WebSphere](#page-2486-0) Adapters resources" on page 2475.

The mode in which IBM App Connect Enterprise is running can affect the number of integration servers and message flows that you can deploy. For more information, see ["Restrictions](#page-16-0) that apply in each [operation](#page-16-0) mode" on page 5.

# **Procedure**

- 1. For details of the steps that you must complete before you can deploy a message flow, see ["Deployment](#page-2476-0) rules and guidelines" on page 2465.
- 2. Add the message flow to the BAR file.

When you add a message flow that contains one or more WebSphere Adapters nodes to a BAR file, a dialog box opens so that you can identify the following resources:

- One or more WebSphere Adapters components to be used by the WebSphere Adapters nodes
- One or more libraries that contain an XSD for the business objects that are used by the WebSphere Adapters nodes
- 3. When you have added the message flow, WebSphere Adapters components, and library, deploy the BAR file.

#### <span id="page-2486-0"></span>*WebSphere Adapters resources*

After you run the **Adapter Connection** wizard and create a message flow, you must deploy the resources that are generated by adding them to an application, library, or BAR file.

To build an IBM App Connect Enterprise solution that integrates with an Enterprise Information System (EIS), such as SAP, Siebel, JD Edwards, or PeopleSoft, you need the following resources:

- A message flow that contains at least one WebSphere Adapters node
- A library (created by the **Adapter Connection** wizard) that describes the logical model of the data, as defined by the EIS
- An adapter, which includes two sets of information that are used by the WebSphere Adapters node in the message flow:
	- Connection information
	- Interface information

The interface information contains a list of methods. For outbound adapters, methods define the operations or services that can be run on the EIS by the WebSphere Adapters request node. For inbound adapters, the method defines callout functions or events from the EIS that cause the WebSphere Adapters input node to propagate a message through the message flow.

For each method, the information consists of the name of the method, and the name and namespaces of the message types that are used for input and output. To run the method successfully, the message types must be defined in the library.

#### **Iterative deployment**

The message flow can be coded with knowledge of the logical model of the data that is exchanged with the EIS (for example, where Mapping nodes are used to transform the data), but it can also act as a gateway to the EIS, where no transformation of data takes place. When the flow acts as a gateway, you need to be able to run new operations or respond to new events in the EIS without changing or reloading the resources that are already deployed.

You can use iterative deployment to deploy the resources that are required to support the new methods, without affecting any resources that are already deployed. Iterative deployment is possible by using primary and secondary adapters. The primary adapter for a WebSphere Adapters node contains its connection information and part of its interface; the secondary adapters contain the rest of the interface.

You can store a secondary adapter in the same library as the primary adapter, or a different library. If the library that contains the primary adapter is referenced by an application or library, you can reference the project that contains the secondary adapter from the same application or library, or from a different application or library.

You must stop any message flow that references a primary adapter before you redeploy the primary adapter. However, you do not need to stop the message flow when you deploy the secondary adapter. During deployment of the secondary adapter, the primary adapter provides connection information, and the secondary adapter supplies additional interface information.

# <span id="page-2487-0"></span>**Preparing packaged solutions for deployment**

You can configure properties on the resources in your BAR file to match the properties or requirements of your production environment.

# **About this task**

You can configure the following properties that are associated with your message flows:

- The name of the consumer and provider policies that are used to authenticate, encrypt, and sign messages for SOAP nodes.
- Whether the message flow is processed as an XA coordinated transaction that is coordinated by IBM MQ.
- The name of the security profile that a message flow uses to complete authorization with Security Profiles policy (SecurityProfiles)
- The Workload Management policy that is used to manage the message flow. If you do not have a Workload Management policy, you can set the workload management properties directly in the BAR file.

For information on how to set these properties; see "Editing [configurable](#page-2488-0) properties in a BAR file" on page [2477](#page-2488-0).

You can configure the value of user-defined properties that were configured on your message flows during the development of your solution; see "Configuring a message flow at deployment time with [user-defined](#page-1760-0) [properties"](#page-1760-0) on page 1749.

You can add additional instances of a message flow to your solution; see "Adding multiple [instances](#page-2490-0) of a [message](#page-2490-0) flow to a BAR file" on page 2479.

# <span id="page-2488-0"></span>**Editing configurable properties in a BAR file**

An administrator can use configurable properties to update target-dependent properties that are associated with a solution, such as queue names, queue manager names, and database connections.

# **Before you begin**

Create a BAR file and add resources to it. For more information, see ["Creating](#page-2480-0) a BAR file" on page 2469 and "Adding [resources](#page-2481-0) to a BAR file" on page 2470.

# **About this task**

By changing configurable properties, you can customize a BAR file for a new integration node (for example, a test system) without editing and rebuilding the message flows or the resources that they use, such as message mappings, ESQL code, and Java code. For example, if you select an application, you can set the start mode for that application. If you select a message flow, you can change properties for policy sets, monitoring, and the security profile. You can also expand a message flow and set the properties for the nodes in that flow. For information about the configurable properties that you can set, see Configurable properties in a file.

Properties that you define are contained in the deployment descriptor file (META-INF/broker.xml). The deployment descriptor is parsed when the BAR file is deployed.

You can edit configurable properties in the following ways:

- "Editing [configurable](#page-2488-1) properties with the IBM App Connect Enterprise Toolkit" on page 2477
- "Editing configurable properties with the [mqsiapplybaroverride](#page-2489-1) command" on page 2478

# <span id="page-2488-1"></span>**Editing configurable properties with the IBM App Connect Enterprise Toolkit**

# **About this task**

To edit properties by using the IBM App Connect Enterprise Toolkit, complete the following steps.

# **Procedure**

1. Open the BAR file.

The resources in your BAR file are listed on the **Manage** tab.

- 2. Optional: You can view the properties that can be configured for your message flows and subflows by selecting **Built resources that are configurable** from the **Filter by** list.
- 3. Optional: If you migrated the BAR file from a previous version, refresh the contents so that you can see and configure all the available properties. For more information, see ["Refreshing](#page-2499-0) the contents of a BAR file" on page [2488.](#page-2499-0)
- 4. Select the resource that you want to configure.

You can expand resources to show individual message flow nodes.

The values that you can configure for the selected resource are displayed in the **Properties** view, on the **Configure** and **Workload Management** tabs.

- 5. Update the appropriate values in the **Properties** view; see Configurable properties in a file.
- 6. Save the BAR file.

# **What to do next**

Deploy the BAR file by following the instructions in ["Deploying](#page-2491-0) integration solutions to a production [environment"](#page-2491-0) on page 2480.

# <span id="page-2489-1"></span>**Editing configurable properties with the mqsiapplybaroverride command**

# **About this task**

To edit properties by using the **mqsiapplybaroverride** command, complete the following steps.

# **Procedure**

- 1. Open a command window that is configured for your environment.
- 2. Run the **mqsireadbar** command to see which properties you can configure; see command. For example, the following command reads the file c:\myBarFile.bar and lists the properties for all applications and libraries in the file, including libraries inside applications:

```
mqsireadbar -b c:\myBarFile.bar -r
```
3. Create a text file, and list the properties that you want to change in the following format:

*property*=*newValue*

For example, the following text file sets the value of the queueName property on the node MQ Input in the message flow sampleFlow, to NEW\_INPUT\_QUEUE, and clears the value of the queueName property on the subflow sampleSubflow1:

```
# override.properties file
sampleFlow#MQ Input.queueName=NEW_INPUT_QUEUE
sampleSubflow1#queueName
```
4. Run the **mqsiapplybaroverride** command, and specify the location of your BAR file, and the text file that lists the properties to change.

For example, the following command reads the BAR file c:\myBarFile.bar, uses the c: \override.properties file to change the property values set in c:\myBarFile.bar and creates a new BAR file, c:\myNewBarFile.bar, with the resources you configured to use the new properties:

**mqsiapplybaroverride** -b c:\myBarFile.bar -p c:\override.properties -o c:\myNewBarFile.bar

For more information about the **mqsiapplybaroverride** command, see command.

# **What to do next**

Deploy the BAR file by following the instructions in ["Deploying](#page-2491-0) integration solutions to a production [environment"](#page-2491-0) on page 2480.

# <span id="page-2489-0"></span>**Configuring a message flow at deployment time with user-defined properties**

Use user-defined properties (UDPs) to configure message flows at deployment and run time, without modifying program code. You can give a UDP an initial value when you declare it in your program, or when you use the Message Flow editor to create or modify a message flow.

# **Before you begin**

For an overview of user-defined properties, see ["User-defined](#page-580-0) properties" on page 569.

For an example of how to code a UDP statement, see DECLARE statement.

# **About this task**

In ESQL, you can define UDPs at the module or schema level. After a UDP has been defined in the Message Flow editor, you can modify the value before you deploy it. You can also modify the value of a UDP dynamically at run time by using the administration REST API, as described in "Setting [message](#page-447-0) flow user-defined properties at run time by using the [administration](#page-447-0) REST API" on page 436.

To configure UDPs, complete the following steps.

# **Procedure**

1. Open the BAR file.

The contents of the BAR file are shown on the **Manage** tab of the BAR File editor. On this tab, you can expand a flow to show the individual nodes that it contains.

2. Click the relevant message flow or subflow (not the .cmf compiled message flow file).

The UDPs that are defined in that flow are displayed with their values in the **Properties** view.

3. If the value of the UDP is unsuitable for your current environment or task, change it to an appropriate value.

The value of the UDP is set at the flow level, and is the same for all eligible nodes that are contained in the flow.

**Note:** If a subflow includes a UDP that has the same name as a UDP in the main flow, the value of the UDP in the subflow is not changed.

4. Save your BAR file.

# **What to do next**

Deploy the message flow by following the instructions in ["Deploying](#page-2491-0) integration solutions to a production [environment"](#page-2491-0) on page 2480.

# <span id="page-2490-0"></span>**Adding multiple instances of a message flow to a BAR file**

Add more than one instance of a message flow to a BAR file and use configurable properties to customize each instance.

# **About this task**

You can deploy multiple instances of the same message flow with different values for configurable properties. By using the same flow with different configurable property values, you can reuse a flow but customize each instance to your requirements. For example, you might use one flow with a particular value for an output queue, then add a second instance of the same flow and use a configurable property to set a different value for the output queue.

If you want to create multiple instances of a message flow to improve performance, see ["Optimizing](#page-2774-0) message flow [throughput"](#page-2774-0) on page 2763.

# **Procedure**

To deploy multiple instances of a message flow with different values for the configurable properties, complete the following steps:

- 1. In the Application Development view, create a copy of the message flow of which you want to deploy multiple instances; see ["Copying](#page-591-0) a message flow or subflow by using copy" on page 580.
- 2. Add the original message flow and the copy of the message flow to your BAR file; see ["Adding](#page-2481-0) [resources](#page-2481-0) to a BAR file" on page 2470.
- 3. Open the BAR file.

The resources in your BAR file are listed on the **Manage** tab.

4. On the **Manage** tab, you can now edit the configurable properties for both message flows. For more information, see "Editing [configurable](#page-2488-0) properties in a BAR file" on page 2477.

# **Results**

**Tip:** The names that are assigned in the BAR file are also used on the command line when you run the **mqsilist** command on the integration server, or the **mqsichangeflowstats** command for a message flow.

# **What to do next**

Deploy the BAR file by following the instructions in ["Deploying](#page-2491-0) integration solutions to a production [environment"](#page-2491-0) on page 2480. Both message flows are deployed and use the values for the configurable properties that you set in the BAR file.

# <span id="page-2491-0"></span>**Deploying integration solutions to a production environment**

After you create and populate a BAR file with the development resources, you can deploy the integration solution to an integration server.

# **Before you begin**

Complete the following steps:

- Review the deployment rules and guidelines; see ["Deployment](#page-2476-0) rules and guidelines" on page 2465.
- Package your integration solution in a BAR file; see ["Packaging](#page-2476-1) integration solutions" on page 2465.

#### **Note:**

The mode in which IBM App Connect Enterprise is running can affect the number of integration servers and message flows that you can deploy. For more information, see ["Restrictions](#page-16-0) that apply in each [operation](#page-16-0) mode" on page 5.

# **About this task**

Choose one of the following methods to deploy a BAR file:

- ["Deploying](#page-2491-1) a BAR file by using the web user interface" on page 2480
- ["Deploying](#page-2492-0) a BAR file by using the IBM App Connect Enterprise Toolkit" on page 2481
- ["Precompiling](#page-2492-1) and deploying a BAR file by using the mqsibar command" on page 2481
- "Deploying a BAR file by using the [mqsideploy](#page-2493-0) command" on page 2482
- "Deploying a BAR file by using the IBM [Integration](#page-2494-0) API" on page 2483
- ["Deploying](#page-2495-0) a BAR file to IBM App Connect on IBM Cloud" on page 2484
- "Deploying a BAR file to IBM App Connect in [containers"](#page-2495-1) on page 2484

If you change a BAR file and want to propagate those changes to one or more integration servers, you must delete the existing BAR file from the integration server and deploy the new one.

# <span id="page-2491-1"></span>**Deploying a BAR file by using the web user interface**

# **About this task**

You can select a BAR file and deploy it to an integration server by using the web user interface.

You can also select an *overrides file*, which defines the BAR file properties that you want to change for a specific deployment. For more information, see command.

1. Start the web user interface for your integration node or independent integration server, as described in ["Accessing](#page-100-0) the web user interface" on page 89.

For an integration node, the web user interface displays the node's integration servers. For an integration server, the web user interface displays the server's deployed message flows and other resources.

2. Select the **Deploy** action.

For example:

- In the web user interface for an integration node, select the required integration server (where you want to deploy the BAR file), and then click **Deploy**.
- In the web user interface for an independent integration server, click **Deploy**.
- 3. Follow the instructions that are displayed.

# **Results**

The contents of the BAR file are deployed to the integration server, and the deployed resources are shown.

# <span id="page-2492-0"></span>**Deploying a BAR file by using the IBM App Connect Enterprise Toolkit**

# **About this task**

To deploy a BAR file by using the IBM App Connect Enterprise Toolkit, complete the following steps. You can deploy to only one integration server at a time.

# **Procedure**

1. Optional: Typically, an incremental BAR file deployment is done. To do a complete BAR file deployment, right-click the target integration server in the Integration Explorer view and click **Delete** > **All Flows and Resources**.

Wait for the operation to complete before you continue.

To refresh only some of the resources with the contents of the BAR file, do not click **Delete** > **All Flows and Resources**.

- 2. Deploy a BAR file to an integration server by using one of the following methods.
	- Drag the BAR file onto your target integration server in the Integration Explorer view.
	- Right-click the BAR file, then click **Deploy** and select the target integration server.
	- Right-click the target integration server, click **Deploy**, select **BAR from workspace** or **BAR from file system**, select the BAR file that you want to deploy, and click **OK**.
- 3. If the BAR file has changed since you last edited it, you are asked whether you want to save the file before deployment. If you click **Cancel**, the BAR file is not saved and deployment does not take place.

# **Results**

The contents of the BAR file (for example, message flows and message sets) are deployed to the integration server. In the Integration Explorer view, the deployed resources are added to the appropriate integration server.

# <span id="page-2492-1"></span>**Precompiling and deploying a BAR file by using the mqsibar command**

# **About this task**

You can use the **mqsibar** command to deploy a BAR file to an integration server, by unpacking the contents directly into the integration server's run directory. You can also choose to precompile the resources that the BAR file contains (such as XML schema, DFDL schema, and graphical data maps), so that they are ready to run when the integration server starts.

You can use the **mqsibar** command in a script, as part of an automated process that might include commands to test, tune, deploy, and run the application, as an alternative to deploying through the toolkit or web user interface. This method can be particularly useful if you are running IBM App Connect Enterprise in a cloud container.

Deploy a BAR file by using the **mqsibar** command, by completing the following steps.

# **Procedure**

1. Open a command window that is configured for your environment.

For information about configuring your command environment in preparation for running commands, see "Setting up a command [environment"](#page-75-1) on page 64.

2. Run the **mqsibar** command, as shown in the following example:

#### **On Windows and Linux:**

Unpack the BAR file and compile resources into the integration server work directory, ready to be run when the integration server starts:

**mqsibar** -a myAppAndShLibs.bar -c -w /sis01Wrk

where:

• **-a** specifies the name of the input BAR file to be processed.

The BAR file must contain all referenced resources. If an application in the BAR file references a library that is contained by a different BAR file, an error occurs.

• **-c** specifies that the contents of the BAR file will be compiled.

Resources that are included in the BAR file, such as DFDL schema, XML schema, and graphical data maps, are compiled as a result of specifying this parameter.

• **-w** specifies the integration server work directory.

The integration server work directory is created by the **mqsicreateworkdir** command, which you run when you are configuring the integration server. When the work directory is created, a run subdirectory is also created, and it is this directory that the contents of the BAR file are unpacked into when the **mqsibar** command is run. For more information about configuring and starting an integration server, see ["Configuring](#page-183-0) an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172 and "Starting an [integration](#page-261-0) server" on page 250.

For more information about using the **mqsibar** command, see command.

3. Start (or restart) the integration server, for the changes to take effect.

#### **Results**

The command reports when responses are received from the integration server. If the command completes successfully, it returns 0 (zero).

# <span id="page-2493-0"></span>**Deploying a BAR file by using the mqsideploy command**

### **About this task**

To deploy a BAR file by using the **mqsideploy** command, complete the following steps.

#### **Procedure**

1. Open a command window that is configured for your environment.

2. Enter the appropriate command for your operating system and configuration, by using the following examples as a guide.

```
mqsideploy -i ipAddress -p port -a barfile
```
**mqsideploy --admin-host** *ipAddress* **--admin-port** *port* **--bar-file** *barfile*

The command completes an incremental deployment. To do a complete BAR file deployment, add the **-m** parameter.

The **-i** (IP address) and **-p** (port) parameters represent the connection details for the independent integration server or the integration node.

If deploying to an integration node, you must also specify the **-e** (integration server name) parameter. If you want to run this command against an integration node on the same computer, you can specify the integration node name instead of -i and -p, as in the following example:

```
mqsideploy integrationNodeName -e integrationServerName
-a barfile
```
If you have a .broker file that contains the connection details for an independent integration server or integration node, you can specify this file instead of -i and -p by using the **-n** parameter, as in the following example:

```
mqsideploy -n integrationNodeFileName -e integrationServerName
-a barfile
```
where *integrationNodeFileName* is the path and file name of the .broker file.

For alternative long names for parameters, and for more information about the command, see command.

#### **Results**

The command reports when responses are received from the integration node or independent integration server. If the command completes successfully, it returns 0 (zero).

# <span id="page-2494-0"></span>**Deploying a BAR file by using the IBM Integration API**

#### **About this task**

To deploy a BAR file by using the IBM Integration API, use the deploy method of the ExecutionGroupProxy class.

The following code shows how an application can do an incremental deployment:

```
import
com.ibm.broker.config.proxy.*;
public class DeployBAR {
 public static void main(String[] args) {
 BrokerConnectionParameters bcp =
 new IntegrationNodeConnectionParameters("localhost",
4414);
 try {
 BrokerProxy b = BrokerProxy.getInstance(bcp);
 ExecutionGroupProxy eg = b.getExecutionGroupByName("default");
 DeployResult dr = eg.deploy("MyBAR.bar", true, 30000);
 System.out.println("Result = "+dr.getCompletionCode());
 } catch (Exception e) {
 e.printStackTrace();
 }
 }
}
```
By default, the deploy method completes an incremental deployment. To do a complete deployment, use a variant of the method that includes a false value for the Boolean isIncremental parameter. For example, eg.deploy("MyBAR.bar", false, 30000).

# <span id="page-2495-0"></span>**Deploying a BAR file to IBM App Connect on IBM Cloud**

With IBM App Connect on IBM Cloud (IBM App Connect on IBM Cloud - with the Lite plan or an Enterprise plan), you can also deploy and manage integration solutions that were developed in the App Connect Toolkit.

# **Before you begin**

Before you can deploy an integration solution to IBM App Connect on IBM Cloud, you must sign up for an account with enterprise capabilities (the Lite plan or an Enterprise plan); see [IBM App Connect in IBM](https://console.bluemix.net/catalog/services/app-connect) [Cloud](https://console.bluemix.net/catalog/services/app-connect).

# **About this task**

App Connect on IBM Cloud provides a fully managed environment that you can use to deploy integration solutions to the cloud without the need to acquire and maintain an IT infrastructure.

You deploy a solution to App Connect on IBM Cloud by uploading the BAR file to the cloud. When you upload your BAR file to the cloud, an integration server is created in the cloud, and the contents of the BAR file are unpackaged and run on that integration server. Each integration server in App Connect on IBM Cloud contains the contents of a single BAR file. You can see your integration servers on the App Connect on IBM Cloud dashboard, where you can start and stop them. You can also configure authentication and secure connectivity between your resources in the cloud and on premises.

For detailed instructions about how to upload BAR files to the cloud, see Running enterprise [integration](https://www.ibm.com/support/knowledgecenter/SSTTDS_11.0.0/com.ibm.ace.cloud.doc/index.html) [solutions in App Connect on IBM Cloud.](https://www.ibm.com/support/knowledgecenter/SSTTDS_11.0.0/com.ibm.ace.cloud.doc/index.html)

# **What to do next**

You can check the results of your deployment; see "Checking the results of [deployment"](#page-2496-0) on page 2485.

# <span id="page-2495-1"></span>**Deploying a BAR file to IBM App Connect in containers**

Using IBM Cloud Pak for Integration or the App Connect Enterprise, you can deploy an IBM App Connect Enterprise Toolkit integration to run in an integration server in the container.

# **Before you begin**

Before you can deploy an integration solution to IBM App Connect in containers, you must have installed IBM App Connect by using the IBM App Connect Operator, and created an instance of the App Connect Dashboard into which you want to deploy the BAR file.

• Ensure that you have access to the App Connect Dashboard.

# **About this task**

You create the integration server by uploading your IBM App Connect Enterprise Toolkit integration in the form of a broker archive (BAR) file by using the App Connect Dashboard.

After you have uploaded your BAR file, you can create configurations that can be applied to the integration server when you deploy it, and can configure the integration server details.

The integration server is displayed as a tile on the **Servers** page of the dashboard, with an initial status of Unavailable, which then changes to Started when the deployment completes.

For detailed instructions about how to deploy BAR files to IBM App Connect in containers, see the following documentation:

• Deploying Toolkit integrations to [IBM App Connect](../../SSTTDS_contcd/com.ibm.ace.icp.doc/certc_deployingtoolkitintegrations.html) in containers (Continuous delivery)

• Deploying Toolkit integrations to [IBM App Connect](../../SSTTDS_conteus/com.ibm.ace.icp.eus.doc/certc_deployingtoolkitintegrations.html) in containers (Extended Update Support)

# **What to do next**

You can click the integration server tile to view the deployed integration. From the **Servers** page, you can also view the integrations for all listed integration servers by clicking **Integrations** to open the **Integrations** page.

# <span id="page-2496-0"></span>**Checking the results of deployment**

After you deploy a BAR file, you can check that the operation completed successfully.

# **About this task**

You can check the results of a deployment by using any of the following methods:

- "Checking [deployment](#page-2496-1) by using the IBM App Connect Enterprise Toolkit" on page 2485
- "Checking [deployment](#page-2496-2) by using the mqsideploy command" on page 2485
- "Checking [deployment](#page-2497-0) by using the IBM Integration API" on page 2486
- "Checking [deployment](#page-2497-1) to IBM Integration Bus on Cloud" on page 2486
- "Checking [deployment](#page-2498-1) to IBM App Connect on IBM Cloud" on page 2487

Also, check the system log on the target system where the integration node was deployed to make sure that the integration node did not report any errors.

If version or custom keyword information was included in the resources, you can also check the version of the resources that are deployed to your integration server; see "Viewing version [information](#page-330-0) and custom keyword values in your deployed [solutions"](#page-330-0) on page 319.

# <span id="page-2496-1"></span>**Checking deployment by using the IBM App Connect Enterprise Toolkit**

# **About this task**

Follow these steps to check a deployment by using the IBM App Connect Enterprise Toolkit:

# **Procedure**

- 1. In the Integration Development perspective, open the Deployment Log view:
	- a) Click **Window** > **Show View** > **Other**.
	- b) In the **Show View** window expand **Integration Development**, and click **Deployment Log**.
- 2. View the messages that relate to each deployment in the Deployment Log view.

# **Results**

The Deployment Log is updated only after a deployment is processed completely by the integration node. If a deployment fails, the reasons for the failure are shown here.

# <span id="page-2496-2"></span>**Checking deployment by using the mqsideploy command**

# **About this task**

If you use the **mqsideploy** command to deploy, the command displays the results of the deployment. For example, if you type the following command for the default integration server of the integration node:

mqsideploy INODE -e default -a my.bar

the following response indicates that the deployment was successful:

```
BIP1039I: Deploying BAR file 'my.bar' to integration node 'INODE' (integration
server 'default') ...
BIP1092I: The integration node successfully processed the deployment request.
```
The command also returns a numeric completion code value to indicate the outcome. If the deployment completes successfully, the command returns 0. For details of other values that you might see returned, see command.

# <span id="page-2497-0"></span>**Checking deployment by using the IBM Integration API**

### **About this task**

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
If the deployment message could not be sent to the integration node, an

IntegrationAdminException exception is thrown at the time of the deployment. If the integration node receives the deployment message, log messages for the overall deployment are displayed, followed by completion codes specific to each integration node that is affected by the deployment.

# <span id="page-2497-1"></span>**Checking deployment to IBM Integration Bus on Cloud**

# **About this task**

When you upload BAR files into IBM Integration Bus on Cloud, a list of integrations is created. You can then start and stop those integrations, and view information about them.

To check the status of your integrations on the cloud, complete the following steps.

# **Procedure**

1. Log in to IBM Integration Bus on Cloud. For more information, see [Getting](https://www.ibm.com/support/knowledgecenter/SSMKHH_10.0.0/com.ibm.iib.cloud.doc/cl00002_.htm) started.

- 2. Click **Integrations** to open the Integrations view.
- 3. Look at the status for the relevant integration.
	- If the status is Started, the BAR file has been deployed, and the integration is running.
	- If the status is Stopped, the BAR file has been deployed, but the integration has not yet been started.
	- If the status is Preparing, the BAR file is being deployed.

# <span id="page-2498-1"></span>**Checking deployment to IBM App Connect on IBM Cloud**

### **About this task**

When you upload a BAR file into IBM App Connect on IBM Cloud, an integration server is created to run the contents of that BAR file. The integration server is represented by a tile on the App Connect on IBM Cloud dashboard. You can start and stop the integration servers, and view information about them.

To check the status of your integrations on the cloud, complete the following steps.

# **Procedure**

- 1. Log in to App Connect on IBM Cloud.
- 2. The App Connect on IBM Cloud dashboard should open automatically, but if it does not, click **Dashboard**.
- 3. Look at the status for the relevant integration server:
	- If the status is Preparing, the BAR file is being deployed.
	- If the status is Stopped, the BAR file has been deployed, but the integration server has not yet been started.
	- If the status is Started, the BAR file has been deployed, and the integration server is running.

### **What to do next**

You can administer your integration node, integration server, and deployed resources; see [Chapter](#page-254-0) 5, ["Administering](#page-254-0) IBM App Connect Enterprise," on page 243.

# <span id="page-2498-0"></span>**Redeploying integration solutions to a production environment**

If you change an integration solution, you can redeploy the updated solution to the same integration servers.

# **About this task**

You can package an updated integration solution for redeployment by using one of the following methods:

- You can repackage the updated integration solution in the BAR file editor, and generate a new BAR file; see "Preparing packaged solutions for [deployment"](#page-2487-0) on page 2476.
- You can refresh the existing BAR file; see ["Refreshing](#page-2499-0) the contents of a BAR file" on page 2488.

You can redeploy the updated BAR file to one or more integration servers by using one of the deployment methods that are described in "Deploying integration solutions to a production [environment"](#page-2491-0) on page [2480](#page-2491-0). You do not have to stop the message flows that you deployed previously. All the resources in the integration server that are also in the redeployed BAR file are replaced.

You do not have to redeploy JAR files unless you updated them. If one or more JAR files in your BAR file are present on the computer where the integration node is running, you can remove them from your BAR file before you deploy the BAR file again.

If your updates to the BAR file include the deletion of resources, a redeployment does not result in their deletion from the integration node. For example, assume that your BAR file contains applications A1, A2, and A3. Update the file by removing A2 and adding application A4. If you redeploy the BAR file, all four applications are available in the integration server when the redeployment completes. A1 and A3 are replaced by the contents of the redeployed BAR file.

To clear previously deployed resources from the integration server before you redeploy (for example, if you are deleting resources), use one of the methods that are described in "Deleting deployed [resources"](#page-330-1) on [page](#page-330-1) 319.

- To use the IBM App Connect Enterprise Toolkit, follow the instructions for a new deployment, making sure that you select **Delete** > **All Flows and Resources** before you deploy resources.
- To use the **mqsideploy** command, follow the instructions for a new deployment, making sure that you add the **-m** parameter to perform a complete BAR file deployment.
- To use the IBM Integration API, follow the instructions for a new deployment.

If your message flows are not transactional, stop the message flows before you redeploy resources to ensure that all the applications complete cleanly and are in a known and consistent state. You can stop individual message flows, integration servers, or integration nodes.

If your message flows are transactional, the processing logic that handles commitment or rollback ensures that resource integrity and consistency are maintained.

# **What to do next**

Check the results of the redeployment by following the instructions in ["Checking](#page-2496-0) the results of [deployment"](#page-2496-0) on page 2485.

# <span id="page-2499-0"></span>**Refreshing the contents of a BAR file**

Refresh the contents of a BAR file by rebuilding it in the BAR file editor.

# **Before you begin**

You must have created a BAR file and added files to it. For more information, see ["Creating](#page-2480-0) a BAR file" on page [2469](#page-2480-0) and "Adding [resources](#page-2481-0) to a BAR file" on page 2470.

# **About this task**

If you change resources that you added to your BAR file, the BAR file is inconsistent, and is shown with an "out-of-sync" icon in the Application Development view. The BAR file is also inconsistent if any changes are made to the container (integration project, application, or library) to which the resources belong. For example, the BAR file is inconsistent if a new message flow is added to an application where existing resources from the application are in the BAR file.

If you want to rename a deployed resource, see ["Renaming](#page-2500-0) resources that are deployed to integration [servers"](#page-2500-0) on page 2489.

To refresh the contents of a BAR file before you deploy it, complete the following steps.

# **Procedure**

1. Open the BAR file.

The contents of the BAR file are shown on the **Manage** tab of the BAR File editor.

- 2.
- To refresh all the resources in the BAR file on the **Manage** tab, click **Rebuild existing BAR entries** .

A dialog box opens, showing progress. When the operation is complete, click **Details** to see information about what was refreshed.

Alternatively, you can refresh the archive contents by right-clicking a BAR file in the Application Development view and selecting **Build and Save BAR**. The BAR file is rebuilt in the background.

You can view the user and service logs on the **User Log** and **Service Log** tabs of the BAR File editor.

Clear the contents of logs by clicking **Remove** ( ).

3. Optional: To view details about the build of an individual deployable resource on the **Manage** tab, rightclick the resource and click **Details**.

The Properties view opens and the **Details** tab is displayed. The **Details** tab shows the following details about the deployable resource:

- The workspace resource, with references to the linked workspace resources (for example, .msgflow .mset, .xml, and .xslt files).
- The status of the last compilation, which shows the user log entry for the last compilation.

### **What to do next**

Deploy the BAR file by following the instructions in ["Deploying](#page-2491-0) integration solutions to a production [environment"](#page-2491-0) on page 2480 or "Redeploying integration solutions to a production [environment"](#page-2498-0) on page [2487](#page-2498-0).

# <span id="page-2500-0"></span>**Renaming resources that are deployed to integration servers**

You cannot rename a resource while it is still deployed to an integration server. You must change the name of the resource that is in the BAR, then redeploy the BAR file.

# **Before you begin**

You must have deployed resources to an integration server.

# **About this task**

To rename a deployed resource, complete the following steps.

#### **Procedure**

1. Remove the deployed resource from the integration server.

For more information, see "Deleting deployed [resources"](#page-330-1) on page 319.

- 2. Right-click the development resource.
- 3. Optional: If you rename a resource that is referenced by another resource, you might need to update the references to the renamed resource.

For example, suppose you rename a library that is referenced by an application. Renaming the library breaks the reference between the application and library. To fix the reference, right-click the application, click **Manage library references**, and select the renamed library.

- 4.
- Refresh the contents of the BAR file by clicking **Rebuild and save BAR** on the **Manage** tab of the BAR File editor.
- 5. Redeploy the BAR file.

# <span id="page-2502-0"></span>**Chapter 8. Security**

Security is an important consideration for both developers of IBM App Connect Enterprise applications, and for system administrators configuring IBM App Connect Enterprise authorities.

When you are designing an IBM App Connect Enterprise application, it is important to consider the security measures that are needed to protect the information in the system.

The "Security [overview"](#page-2502-1) on page 2491 introduces the concepts that you need to understand before you set up security for IBM App Connect Enterprise.

The following topics explain the different aspects of security that you need to consider when you are designing your applications:

- ["Administration](#page-2508-0) security" on page 2497
- ["Message](#page-2561-0) flow security" on page 2550
- "Security for runtime [components"](#page-2643-0) on page 2632
- "Security for the IBM App Connect [Enterprise](#page-2659-0) Toolkit " on page 2648
- "Routing requests through an HTTP proxy server that has [authentication](#page-2660-0) enabled" on page 2649
- ["WS-Security"](#page-2661-0) on page 2650

# <span id="page-2502-1"></span>**Security overview**

When you are designing an IBM App Connect Enterprise application it is important to consider the security measures that are needed to protect the information in the system.

An important aspect of securing an enterprise system is the ability to protect the information that is passed from third parties. This capability includes restricting access to IBM MQ and JMS queues. For information about the steps involved, refer to the documentation supplied by your transport provider. If you are using HTTPS, you need to set specific properties in the HTTP nodes. For information about this option, see node, node, and node.

In addition to securing the transport, you can secure individual messages based on their identity. For more information about securing messages in a message flow, see ["Message](#page-2561-0) flow security" on page [2550](#page-2561-0).

Some security configuration is required to enable IBM App Connect Enterprise to work correctly and to protect the information in the system. For example, you can secure the messaging transport with SSL connections, restrict access to queues, apply WS-Security to web services, and secure access to message flows.

The following topics introduce the concepts that you need to understand before you set up security for IBM App Connect Enterprise:

- "Message flow security [overview"](#page-2561-1) on page 2550
- ["Authorization](#page-2503-0) for configuration tasks" on page 2492
- ["Security](#page-2503-1) exits" on page 2492
- "Public key [cryptography"](#page-2503-2) on page 2492
- "Digital [certificates"](#page-2504-0) on page 2493
- "Digital [signatures"](#page-2507-0) on page 2496

# <span id="page-2503-0"></span>**Authorization for configuration tasks**

Authorization is the process of granting or denying access to a system resource.

For IBM App Connect Enterprise, authorization is concerned with controlling who has permission to access the integration server and its resources, and ensuring that users who attempt to work with them have the necessary permissions to do so.

Examples of tasks that require authorization are:

- Configuring an integration server; for more information, see ["Configuring](#page-183-0) an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172.
- Accessing queues; for example, putting a message to the input queue of a message flow.
- Taking actions within the IBM App Connect Enterprise Toolkit; for example, deploying a message flow to an integration server.

# <span id="page-2503-1"></span>**Security exits**

Use security exit programs to verify that the partner at the other end of a connection is genuine.

When you connect from the IBM App Connect Enterprise Toolkit to an integration server on another computer, a security exit is not started by default to monitor the connection. If you want to protect access to the integration server from client programs, you can use the IBM MQ security exit facility.

You can enable a security exit at each end of the connection between your client session and the integration server :

- Set up a security exit on the channel at the integration server end. This security exit has no special requirements; you can provide a standard security exit.
- Set up a security exit in the IBM App Connect Enterprise Toolkit. Identify the security exit properties when you connect to the integration server . The security exit is a standard IBM MQ security exit, written in Java.

For an overview of security exits and details of their implementation, see "Channel security exit programs" in the *Intercommunication* section of the IBM MQ product [documentation](https://www.ibm.com/support/knowledgecenter/SSFKSJ/com.ibm.mq.helphome.doc/product_welcome_wmq.htm) online.

# <span id="page-2503-2"></span>**Public key cryptography**

All encryption systems rely on the concept of a key. A key is the basis for a transformation, usually mathematical, of an ordinary message into an unreadable message. For centuries, most encryption systems have relied on private key encryption. Public key encryption is the only challenge to private key encryption that has appeared in the last 30 years.

# **Private key encryption**

Private key encryption systems use a single key that is shared between the sender and the receiver. Both must have the key; the sender encrypts the message by using the key, and the receiver decrypts the message with the same key. Both the sender and receiver must keep the key private to keep their communication private. This kind of encryption has characteristics that make it unsuitable for widespread general use:

- Private key encryption requires a key for every pair of individuals who need to communicate privately. The necessary number of keys rises dramatically as the number of participants increases.
- Keys must be shared between pairs of communicators, therefore the keys must be distributed to the participants. The need to transmit secret keys makes them vulnerable to theft.
- Participants can communicate only by prior arrangement. You cannot send a usable encrypted message to someone spontaneously. You and the other participant must make arrangements to communicate by sharing keys.

Private key encryption is also called symmetric encryption because the same key is used to encrypt and decrypt the message.

# **Public key encryption**

Public key encryption uses a pair of mathematically-related keys. A message that is encrypted with the first key must be decrypted with the second key, and a message that is encrypted with the second key must be decrypted with the first key.

Each participant in a public key system has a pair of keys. One key is nominated as the private key and is kept secret. The other key is distributed to anyone who wants it; this key is the public key.

Anyone can encrypt a message by using your public key, but only you can read it. When you receive the message, you decrypt it by using your private key.

Similarly, you can encrypt a message for anyone else by using their public key, and they decrypt it by using their private key. You can then send the message safely over an unsecured connection.

This kind of encryption has characteristics that make it very suitable for general use:

- Public key encryption requires only two keys per participant.
- The need for secrecy is more easily met: only the private key needs to be kept secret, and because it does not need to be shared, it is less vulnerable to theft in transmission than the shared key in a symmetric key system.
- Public keys can be published, which eliminates the need for prior sharing of a secret key before communication. Anyone who knows your public key can use it to send you a message that only you can read.

Public key encryption is also called asymmetric encryption, because the same key cannot be used to encrypt and decrypt the message. Instead, one key of a pair is used to undo the work of the other.

With symmetric key encryption, beware of stolen or intercepted keys. In public key encryption, where anyone can create a key pair and publish the public key, the challenge is in verifying the identity of the owner of the public key. Nothing prevents a user from creating a key pair and publishing the public key under a false name. The listed owner of the public key cannot read messages that are encrypted with that key because the owner does not have the corresponding private key. If the creator of the false public key can intercept these messages, that person can decrypt and read messages that are intended for someone else. To counteract the potential for forged keys, public key systems provide mechanisms for validating public keys and other information with digital certificates and digital signatures.

# **Public Key Infrastructure (PKI)**

PKI is an infrastructure that uses public key technology to allow applications to interact securely. PKI uses public key encryption to provide privacy. In practice, only a small amount of data is encrypted in this way. Typically, a *session key* is used with a symmetric algorithm to transmit the bulk of the data efficiently.

In business transactions, trust is even more important than privacy. PKI uses the private key to allow an application to sign a document. For the recipient to authenticate the sender, it needs a reliable way to obtain the public key for the sender. This public key is provided in the form of a digital certificate, which is mediated by a trusted third party certificate authority (CA).

# <span id="page-2504-0"></span>**Digital certificates**

Certificates provide a way of authenticating users. Instead of requiring each participant in an application to authenticate every user, third-party authentication relies on the use of digital certificates.

A digital certificate is equivalent to an electronic ID card. The certificate serves two purposes:

- Establishes the identity of the owner of the certificate
- Distributes the owner's public key

Certificates are issued by trusted third parties, called certificate authorities (CAs). These authorities can be commercial ventures or local entities, depending on the requirements of your application. The CA is trusted to adequately authenticate users before issuing certificates. A CA issues certificates with digital signatures. When a user presents a certificate, the recipient of the certificate validates it by using the digital signature. If the digital signature validates the certificate, the certificate is recognized

as intact and authentic. Participants in an application need to validate certificates only; they do not need to authenticate users. The fact that a user can present a valid certificate proves that the CA has authenticated the user. The designation, "trusted third parties", indicates that the system relies on the trustworthiness of the CAs.

The certificates and private keys are stored in files called *keystores* and *truststores*.

- A keystore holds the private keys and public key certificates for an application.
- A truststore contains the CA certificates required to authenticate certificates that are presented by another application.

# **Contents of a digital certificate**

A certificate contains several pieces of information, including information about the owner of the certificate and the issuing CA. Specifically, a certificate includes:

- The distinguished name (DN) of the owner. A DN is a unique identifier, a fully qualified name including not only the common name (CN) of the owner but also the owner's organization and other distinguishing information.
- The public key of the owner.
- The date on which the certificate is issued.
- The date on which the certificate expires.
- The distinguished name of the issuing CA.
- The digital signature of the issuing CA. The message-digest function creates a signature based upon all the previously listed fields.

The idea of a certificate is that a CA takes the public key of the owner, signs the public key with its own private key, and returns the information to the owner as a certificate. When the owner distributes the certificate to another party, it signs the certificate with its private key. The receiver can extract the certificate that contains the CA signature with the public key of the owner. By using the CA public key and the CA signature on the extracted certificate, the receiver can validate the CA signature. If valid, the public key that is used to extract the certificate is considered good. The owner signature is validated, and if the validation succeeds, the owner is successfully authenticated to the receiver.

The additional information in a certificate helps an application to determine whether to honor the certificate. With the expiration date, the application can determine if the certificate is still valid. With the name of the issuing CA, the application can check that the CA is considered trustworthy by the site.

An application that needs to authenticate itself must provide its personal certificate, the one containing its public key, and the certificate of the CA that signed its certificate, called a signer certificate. In cases where chains of trust are established, several signer certificates can be involved.

# **Requesting certificates**

To get a certificate, send a certificate request to the CA. The certificate request includes:

- The distinguished name of the owner or the user for whom the certificate is requested
- The public key of the owner
- The digital signature of the owner

The message digest function creates a signature based on all the previously listed fields.

The CA verifies the signature with the public key in the request to ensure that the request is intact and authentic. The CA then authenticates the owner. Exactly what the authentication consists of depends on a prior agreement between the CA and the requesting organization. If the owner in the request is authenticated successfully, the CA issues a certificate for that owner.

# **Using certificates: Chain of trust and self-signed certificate**

To verify the digital signature on a certificate, you must have the public key of the issuing CA. Public keys are distributed in certificates, therefore you must have a certificate for the issuing CA that is signed by the issuer. One CA can certify other CAs, so a chain of CAs can issue certificates for other CAs, all of whose public keys you need. Eventually, you reach a root CA that issues itself a self-signed certificate. To validate a user certificate, you need certificates for all of the intervening participants back to the root CA. You then have the public keys that you need to validate each certificate, including the user certificate.

A self-signed certificate contains the public key of the issuer and is signed with the private key. The digital signature is validated like any other, and if the certificate is valid, the public key it contains is used to check the validity of other certificates issued by the CA. However, anyone can generate a selfsigned certificate. In fact, you can probably generate self-signed certificates for testing purposes before installing production certificates. The fact that a self-signed certificate contains a valid public key does not mean that the issuer is a trusted certificate authority. To ensure that self-signed certificates are generated by trusted CAs, such certificates must be distributed by secure means; for example, handdelivered on floppy disks, downloaded from secure sites, and so on.

Applications that use certificates store these certificates in a keystore file. This file typically contains the necessary personal certificates, its signing certificates, and its private key. The private key is used by the application to create digital signatures. Servers always have personal certificates in their keystore files. A client requires a personal certificate only if the client must authenticate to the server when mutual authentication is enabled.

To allow a client to authenticate a server, a server keystore file contains the private key and the certificate of the server and the certificates of its CA. A client truststore file must contain the signer certificates of the CAs of each server, which the client must authenticate. The following diagram illustrates how a client authenticates a server.

![](_page_2506_Figure_5.jpeg)

If mutual authentication is needed, the client keystore file must contain the client private key and certificate. The server truststore file requires a copy of the certificate of the client CA. The following diagram illustrates mutual authentication.

![](_page_2507_Figure_0.jpeg)

# <span id="page-2507-0"></span>**Digital signatures**

A digital signature is a number that is attached to a document. For example, in an authentication system that uses public-key encryption, digital signatures are used to sign certificates.

This signature establishes the following information:

- The integrity of the message: Is the message intact? That is, has the message been modified between the time it was digitally signed and now?
- The identity of the signer of the message: Is the message authentic? That is, was the message signed by the user who claims to have signed it?

A digital signature is created in two steps. The first step distills the document into a large number. This number is the digest code or fingerprint. The digest code is then encrypted, which results in the digital signature. The digital signature is appended to the document from which the digest code is generated.

Several options are available for generating the digest code. This process is not encryption, but a sophisticated checksum. The message cannot regenerate from the resulting digest code. The crucial aspect of distilling the document to a number is that if the message changes, even in a trivial way, a different digest code results. When the recipient gets a message and verifies the digest code by recomputing it, any changes in the document result in a mismatch between the stated and the computed digest codes.

To stop someone from intercepting a message, changing it, recomputing the digest code, and retransmitting the modified message and code, you need a way to verify the digest code as well. To verify the digest code, reverse the use of the public and private keys. For private communication, it makes no sense to encrypt messages with your private key; these keys can be decrypted by anyone with your public key. However, this technique can be useful for proving that a message came from you. No one can create it because no-one else has your private key. If some meaningful message results from decrypting a document by using someone's public key, the decryption process verifies that the holder of the corresponding private key did encrypt the message.

The second step in creating a digital signature takes advantage of this reverse application of public and private keys. After a digest code is computed for a document, the digest code is encrypted with the sender's private key. The result is the digital signature, which is attached to the end of the message.

When the message is received, the recipient follows these steps to verify the signature:

- 1. Recomputes the digest code for the message.
- 2. Decrypts the signature by using the sender's public key. This decryption yields the original digest code for the message.
- 3. Compares the original and recomputed digest codes. If these codes match, the message is both intact and authentic. If not, something has changed and the message is not to be trusted.

# <span id="page-2508-0"></span>**Administration security**

Administration security controls the rights of users to complete administrative tasks for integration nodes, integration servers, and other IBM App Connect Enterprise resources.

The following topics introduce the concepts that you need to understand before you can set up administration security for IBM App Connect Enterprise, and explain the steps involved in securing integration nodes and their resources:

- ["Administration](#page-2508-1) security overview" on page 2497
- "Setting up [administration](#page-2515-0) security" on page 2504

You can also control access to independent integration servers and integration nodes by using either HTTP basic authentication or by using SSL or TLS. The following topics explain how to configure basic authentication and SSL or TLS:

- "Configuring HTTP basic [authentication](#page-2559-0) for an integration node or server" on page 2548
- ["Configuring](#page-2559-1) SSL or TLS for an integration node or server" on page 2548

# <span id="page-2508-1"></span>**Administration security overview**

Administration security controls users' permissions to access integration nodes, integration servers, and their resources, and to complete administrative tasks.

Administration security is an optional feature of IBM App Connect Enterprise; it is not enabled by default. You can enable authentication and select the required authorization mode, either by using the **mqsichangeauthmode** command or by setting properties in the server.conf.yaml or node.conf.yaml configuration files. For more information, see "Enabling [administration](#page-2515-1) security" on page [2504](#page-2515-1).

You can control users' access to integration nodes, integration servers, and their resources by associating users with roles. A role is a set of security permissions that control access to runtime components and resources, and each user account is associated with a particular role. The permissions are checked to determine a user's authorization to perform tasks through the web user interface, REST API, IBM App Connect Enterprise Toolkit, and IBM App Connect Enterprise commands. For more information about roles, see ["Role-based](#page-2514-0) security" on page 2503, and for information about how to create and assign roles to web users, see ["Managing](#page-2521-0) web user accounts" on page 2510.

The following aspects of administration security are supported by IBM App Connect Enterprise:

- Authentication
- Authorization

#### **Authentication**

Authentication is the process of establishing the identity of a user or system and verifying that the identity is valid. IBM App Connect Enterprise provides authentication support for the following administration interfaces:

• IBM App Connect Enterprise web user interface

- IBM App Connect Enterprise RESTful application programming interface (API)
- IBM App Connect Enterprise Toolkit
- IBM App Connect Enterprise commands. You can use some commands to provide security credentials when you are connecting to a remote host, by providing an ID and password as a URI, on the **-i** *URI* parameter.

For these administration interfaces, authentication is done by App Connect Enterprise. To use App Connect Enterprise to authenticate a user, you create a web user account with a local password. The user ID and password are then checked against the credentials that are held in the system.

Alternatively, you can use an external LDAP server to authenticate a user. To use an LDAP server, you must configure your integration node to use an LDAP server for authentication. Credentials are checked against the username and password set in the LDAP server. When LDAP is enabled, local passwords are ignored. Unless you intend to use file-based authorization, you do not need to create a web user account with a local password.

For more information about the authentication support that is provided by IBM App Connect Enterprise, see ["Authenticating](#page-2518-0) users for administration" on page 2507.

#### **Authorization**

Authorization is the process of controlling users' access to resources, by verifying that they have the necessary permissions to complete the requested actions against the specified resources.

When administration security is enabled, you can control users' access to integration nodes, integration servers, and resources. Control the access by setting permissions that allow user IDs associated with specified roles to complete actions on specified resources. App Connect Enterprise checks the authorizations when it receives a request to view or change its properties or resources. If the user ID associated with the request is not authorized, the request is denied. Permissions are checked for all actions that are attempted by users of the following interfaces:

- IBM App Connect Enterprise
- IBM App Connect Enterprise Toolkit sessions
- IBM App Connect Enterprise RESTful application programming interface (API)
- Java programs that use the IBM Integration API to complete operations on the integration node.
- All the following commands:
	- **mqsichangeresourcestats**
	- **mqsicreateexecutiongroup**
	- **mqsideleteexecutiongroup**
	- **mqsideploy**
	- **mqsilist**
	- **mqsimode**
	- **mqsireloadsecurity**
	- **mqsireportresourcestats**
	- **mqsistartmsgflow**
	- **mqsistopmsgflow**
	- **mqsiwebuseradmin**

For more information about authorization that is required for these commands, see Commands and authorizations for administration security.

You can run all commands that are not stated here only on the computer on which the integration node or server is running. When you run any unlisted commands, the user ID that is used to run the commands must be a member of the security group mqbrkrs. Alternatively, it must be the same user ID that is running the integration node or server.

Users of the web user interface and the IBM App Connect Enterprise Toolkit who do not have read, write, and execute permissions for the integration node or integration servers, have only restricted access to those resources.

For **integration nodes** and their managed integration servers, three modes of authorization are supported: file-based authorization (*file* mode), queue-based authorization (*mq* mode), and LDAP authorization mode. You can enable administration security for an integration node and specify file-based authorization or queue-based authorization mode, by using either of the following methods:

- Use the **mqsichangeauthmode** command, as described in "Configuring [authorization](#page-2539-0) by using the [mqsichangeauthmode](#page-2539-0) command" on page 2528.
- Set the properties in the integration node's node.conf.yaml configuration file, as described in "Configuring authorization for an integration node by modifying the [node.conf.yaml](#page-2534-1) file" on page 2523.

You can specify LDAP authorization by setting properties in the integration node's configuration file, as described in "Configuring [authorization](#page-2548-0) by using LDAP groups" on page 2537.

For independent **integration servers**, file-based authorization (*file* mode), and LDAP authorization are supported. You can enable file-based authorization for an independent integration server (which is not managed by an integration node), by using one of the following methods:

- Use the **mqsichangeauthmode** command as described in "Configuring [authorization](#page-2539-0) by using the [mqsichangeauthmode](#page-2539-0) command" on page 2528.
- Set the properties in the integration server's server.conf.yaml configuration file, as described in "Configuring authorization for an integration server by modifying the [server.conf.yaml](#page-2537-0) file" on page [2526.](#page-2537-0)

You can enable LDAP authorization for an independent integration server (which is not managed by an integration node), by setting properties in the integration server's server.conf.yaml configuration file, as described in "Configuring [authorization](#page-2548-0) by using LDAP groups" on page 2537.

#### **File-based authorization (***file* **mode)**

File-based authorization can be configured for integration nodes (and their managed integration servers) and for independent integration servers.

If an integration node or server is configured to use file-based authorization, you can grant permissions to a role by using the command, or by setting permissions in the node.conf.yaml or server.conf.yaml configuration file. For more information, see and "Setting [file-based](#page-2541-0) [permissions"](#page-2541-0) on page 2530.

If no permissions are found for the role name, a check is conducted to see if the role name matches a system user ID. If a matching system user ID exists, and if it is a member of the mqbrkrs group, full permissions are given.

#### **Queue-based authorization (***mq* **mode)**

Queue-based authorization can be configured for integration nodes (and their managed integration servers).

If the queue-based mode of authorization is set for an integration node, you specify permissions on authorization queues, which are defined on the queue manager that is specified on the integration node:

- SYSTEM.BROKER.AUTH. This queue represents the integration node and its properties. Only one queue exists of this name for each integration node. This queue is defined as a local queue.
- One SYSTEM.BROKER.AUTH.*EG* for each integration server that you define on the integration node, where *EG* is the name of the integration server. These queues are defined as alias queues.

Read, write, and execute authorities are granted automatically to the user group mqbrkrs on the SYSTEM.BROKER.AUTH queue.

When you create an integration server on an integration node for which security is enabled, the integration server authorization queue SYSTEM.BROKER.AUTH.*EG* is created, where *EG* is the name of the integration server. Read, write, and execute authorities are automatically granted to the user group mqbrkrs on this queue.

If the integration node is configured to use queue-based authorization, you must create a system user ID on the operating system on which your integration node is running. You then assign permissions to the system user ID, and this set of permissions represents a role with a name that corresponds to the name of the system user ID. For example, the set of permissions that you define for a system user who is called ibmuser for a role that is called ibmuser. For more information about setting permissions for queue-based authorization, see "Setting [queue-based](#page-2544-0) permissions" on page 2533.

#### **LDAP authorization mode**

LDAP authorization can be configured for integration nodes (and their managed integration servers) and for independent integration servers. If an integration node or server is configured to use LDAP authorization, you can grant permissions to a role by setting permissions in the node.conf.yaml or server.conf.yaml configuration file. For more information, see "Configuring [authorization](#page-2548-0) by using LDAP [groups"](#page-2548-0) on page 2537.

For more information about the authorization support provided by IBM App Connect Enterprise, see "Authorizing users for [administration"](#page-2527-0) on page 2516 and ["Role-based](#page-2514-0) security" on page 2503.

For more information about security permissions, see the following topics:

- ["Permissions](#page-2529-0) for acting on integration nodes, integration servers, and resources" on page 2518
- ["Permissions](#page-2532-0) for connecting to a queue manager" on page 2521
- "Setting file-based [permissions"](#page-2541-0) on page 2530
- "Setting [queue-based](#page-2544-0) permissions" on page 2533
- "Authorization queues for queue-based [administration](#page-2512-0) security" on page 2501
- ["Role-based](#page-2514-0) security" on page 2503

# **IBM App Connect Enterprise permissions and equivalent IBM MQ permissions and LDAP permissions**

If you have enabled integration node administration security, you can give different permissions to user IDs to allow them to complete various actions against an integration node or its resources.

When a user requests an action against an integration node or an integration server, the integration node accesses the stored authorization information to check whether the user ID has the required permissions for that action against the target resource.

If queue-based administration security is enabled on the integration node, permissions are specified on authorization queues. Permission to perform an integration node administration task is mapped to an IBM MQ authority associated with the relevant authorization queue, and is created and maintained by the integration administrator.

If file-based security is enabled on the integration node, permissions are specified using the **mqsichangefileauth** command, and can be created and maintained by user IDs that are members of the mqbrkrs group.

If LDAP security is enabled on the integration node, permissions are specified by setting properties in the node.conf.yaml configuration file.

The mapping from integration node permission to IBM MQ permission, file-based permission and LDAP permission is shown in the following table.

| Integration<br>node<br>permission | IBM MQ<br>permission | MQ<br>queue-based<br>permission<br>(using<br>setmqaut) | File-based<br>permission<br>(using<br>mqsichangefileauth)<br>or<br>LDAP<br>permission<br>(using<br>.conf.yaml<br>configuration<br>file) |
|-----------------------------------|----------------------|--------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| Read                              | Inquire              | +INQ                                                   | read+                                                                                                                                   |
| Write                             | Put                  | +PUT                                                   | write+                                                                                                                                  |

| Integration<br>node<br>permission | IBM MQ<br>permission | MQ<br>queue-based<br>permission<br>(using<br>setmqaut) | File-based<br>permission<br>(using<br>mqsichangefileauth)<br>or<br>LDAP<br>permission<br>(using<br>.conf.yaml<br>configuration<br>file) |
|-----------------------------------|----------------------|--------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| Execute                           | Set                  | +SET                                                   | set+                                                                                                                                    |

For information about the authorizations that are required for specific tasks, see Tasks and authorizations for administration security.

# **IBM MQ specific and generic profiles**

IBM MQ supports both specific and generic profiles to manage IBM MQ permissions. When you enable queue-based administration security, you can create specific profiles to define IBM MQ permissions on SYSTEM.BROKER.AUTH and on one or more SYSTEM.BROKER.AUTH.*EG* queues (where *EG* is the name of a specific integration server).

You might want to grant a user, or group of users, authority to a number of integration servers, or perhaps all integration servers. You can use an IBM MQ generic profile to grant authority in this way. A generic profile defines authority to an existing set of integration servers, and all additional groups, that match the profile. A generic profile is one that uses special characters (wildcard characters) in the profile name, such as asterisks (\*).

For example, if you want to create a generic profile to authorize access to all integration servers defined on the integration node, you can specify SYSTEM.BROKER.AUTH.\*\*. If you want a profile for a set of integration servers with names that all start with the same character string, you can specify SYSTEM.BROKER.AUTH.TEST\*\*.

For more information about IBM MQ generic profile wildcard characters, see [Wildcards](http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_7.5.0/com.ibm.mq.explorer.doc/o_wildcards.htm) used in generic [profiles,](http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_7.5.0/com.ibm.mq.explorer.doc/o_wildcards.htm) and for information about IBM MQ generic profile priorities, see Profile [priorities](http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_7.5.0/com.ibm.mq.sec.doc/q013520_.htm) in the [IBM MQ](https://www.ibm.com/support/knowledgecenter/SSFKSJ/com.ibm.mq.helphome.doc/product_welcome_wmq.htm) product [documentation](https://www.ibm.com/support/knowledgecenter/SSFKSJ/com.ibm.mq.helphome.doc/product_welcome_wmq.htm) online.

# <span id="page-2512-0"></span>**Authorization queues for queue-based administration security**

If the queue-based mode of administration security is enabled, the integration node examines specific queues to determine whether a user has the required permissions to complete a particular task against the integration node or its resources.

If a queue manager is specified on the integration node, the queue-based mode of administration security (*mq* mode) is specified by default. For more information about authorization modes, see ["Configuring](#page-2534-0) [administration](#page-2534-0) security to use file-based, queue-based, or LDAP authorization" on page 2523.

You set security permissions on the following authorization queues:

#### **SYSTEM.BROKER.AUTH**

The queue SYSTEM.BROKER.AUTH is created when you use the **mqsichangeauthmode** command to enable queue-based administration security (mq mode) on the integration node. Read, write, and execute permissions are granted automatically to the user group mqbrkrs on this queue. The SYSTEM.BROKER.AUTH queue is created as a local queue, and is used to define which users are authorized to perform actions on the integration node and its properties.

If the **mqsichangeauthmode** command fails to create the queue for any reason, you can create it manually; see "Creating the default system queues on an IBM MQ queue [manager"](#page-110-0) on page 99.

#### **SYSTEM.BROKER.AUTH.***integrationServerName*

When you create an integration server on an integration node for which you have enabled queue-based administration security, the integration server authorization queue SYSTEM.BROKER.AUTH.*integrationServerName* is created (if it did not already exist), where *integrationServerName* is the name of the integration server. If the queue already exists, check that the permissions are appropriate. Read, write, and execute permissions are automatically granted to the user group mqbrkrs on this queue. The dedicated integration server queues are created as aliases to the queue SYSTEM.BROKER.AUTH.

If the integration node fails to create the queue for any reason, you can create it manually; see "Creating the default system queues on an IBM MQ queue [manager"](#page-110-0) on page 99.

#### **SYSTEM.BROKER.DC.AUTH**

When you use the **mqsicreatebroker** command to create an integration node with an associated queue manager, the SYSTEM.BROKER.DC.AUTH queue is created automatically. If you create the integration node without specifying a queue manager, and subsequently modify it to specify a queue manager and enable queue-based administration security (mq mode), you must also create the SYSTEM.BROKER.DC.AUTH queue; see ["Creating](#page-110-0) the default system queues on an IBM MQ queue [manager"](#page-110-0) on page 99.

#### **SYSTEM.BROKER.DC.AUTH.***integrationServerName*

When you create an integration server on an integration node for which you have enabled queue-based administration security, the integration server authorization queue SYSTEM.BROKER.DC.AUTH.*integrationServerName* is created (if it did not already exist), where *integrationServerName* is the name of the integration server. If the queue already exists, check that the permissions are appropriate. Read, write, and execute permissions are automatically granted to the user group *mqbrkrs* on this queue. The dedicated integration server queues are created as aliases to the queue SYSTEM.BROKER.DC.AUTH.

If the integration node fails to create the queue for any reason, you can create it manually; see "Creating the default system queues on an IBM MQ queue [manager"](#page-110-0) on page 99.

If you create an integration node without enabling administration security, you can change it later by using the **mqsichangeauthmode** command. If you have defined one or more integration servers on that integration node when you change its security setting, the required integration server authorization queues are defined.

A queue can be created only by a user ID that is a member of the IBM MQ security group mqm. Therefore, the user ID that is used to create or change an integration node, and the ID under which the integration node is running when an integration server is created, must be a member of that security group. If the user ID does not have the required permissions, a message is returned to the command , or written to the system log, with the error and the name of the queue. You must create the queue yourself, or ask your IBM MQ administrator to create it for you.

IBM MQ restricts the length of a queue name to 48 characters. Queue name characters must be in the En\_US ASCII character set, and contain only uppercase and lowercase letters, digits, and the following special characters: period (.), forward slash (/), underscore (\_), and percent (%). If the name of your integration server includes a character that is not valid, that character is replaced in the IBM MQ queue name by an underscore character. For example, if you create an integration server with the name test@environment, the authorization queue is created with the name SYSTEM.BROKER.AUTH.test\_environment.

If you are running a secure environment, limit the names of your integration servers to 26 characters. This limit ensures that the authorization queue names generated, which include the prefix SYSTEM.BROKER.AUTH, do not exceed the IBM MQ limit of 48 characters.

If your integration server names do not all conform to the length and character requirements, integration servers with similar names might result in a shared authorization queue. If this situation occurs, a warning message is returned to the user that issued the command, or is written to the system log, when the second integration server is created to state that the queue is shared.

When you delete an integration server, its associated authorization queue is retained. The queue is deleted if you specify the appropriate parameter when you delete the integration node. The queue can be reused if you recreate the integration server, but you must check the permissions that you have defined on the queue to ensure that they are still valid.

If you rename an integration server, you must first create an authorization queue with the appropriate name. You must also recreate the IBM MQ permissions associated with the original authorization queue on this queue before you rename the integration server; the integration node does not perform this task on your behalf. The integration node rejects the rename request if the authorization queue does not exist, to ensure that security is not affected by the renaming. If you do not recreate these permissions, no user IDs are authorized to perform a task against the renamed integration server.

When you delete an integration node, you can specify that all its authorization queues are also deleted; they are not deleted by default.

For more information about setting permissions for queue-based authorization, see "Setting [queue-based](#page-2544-0) [permissions"](#page-2544-0) on page 2533.

# <span id="page-2514-0"></span>**Role-based security**

You can control access to integration nodes, integration servers, and their resources through the web user interface, REST application programming interface (API), IBM App Connect Enterprise Toolkit, and App Connect Enterprise commands, by associating users with roles.

A *role* is defined by a set of security permissions that control users' access to an integration node or integration server, and its associated resources.

As an integration administrator, you can control the access that web users have to integration nodes, integration servers, and resources, by assigning each user to a role. You can authorize users with a particular role to complete specific actions; for example, you might allow users with one role to view integration server resources, while allowing users with another role to modify them.

You can grant the same permissions to multiple users by assigning them to the same role, but each user can be assigned to only one role.

You can configure integration nodes (and their associated integration servers) to use file-based authorization, queue-based authorization, or LDAP authorization. You can configure independent integration servers (which are not associated with an integration node) to use file-based authorization or LDAP authorization. For information about how to set the authorization mode, see ["Configuring](#page-2534-0) [administration](#page-2534-0) security to use file-based, queue-based, or LDAP authorization" on page 2523.

If an integration node or an independent integration server is configured to use file-based authorization (**file** mode), you can grant permissions to a role either by using the **-r** *role* and **-p** *permissions* parameters of the command, or by setting permissions in the node.conf.yaml or server.conf.yaml configuration files. For more information about file-based authorization, see "Setting [file-based](#page-2541-0) [permissions"](#page-2541-0) on page 2530.

In **file** mode, if a user is assigned to a role that has no permissions defined, when that user attempts an action, a check is made to see whether the role name matches a local operating system user name. If there is a match (for example, both the role name and operating system user name are aceadmin), a check is made to see whether that user name is a member of the mqbrkrs group. If it is a member, permission is granted for all actions on all objects.

If an integration node is configured to use queue-based authorization (**mq** mode), you must create a system user name on the operating system on which your integration node is running. You then assign permissions to the system user name, and this set of permissions represents a role with a name that corresponds to the name of the system user name. For example, the set of permissions that you define for a system user called ibmuser form a role called ibmuser. For information about setting permissions for queue-based authorization, see "Setting [queue-based](#page-2544-0) permissions" on page 2533.

If an integration node or an independent integration server is configured to use LDAP authorization (**ldap** mode), you can grant permissions to a role by setting permissions in the node.conf.yaml or server.conf.yaml configuration files. For more information about LDAP authorization, see ["Configuring](#page-2548-0) [authorization](#page-2548-0) by using LDAP groups" on page 2537.

You can create web user accounts and assign them to the appropriate roles by using the command. For more information, see ["Managing](#page-2521-0) web user accounts" on page 2510 and ["Controlling](#page-2555-0) access to data and resources in the web user [interface"](#page-2555-0) on page 2544.

# <span id="page-2515-0"></span>**Setting up administration security**

Control the actions that users can perform on an integration node or integration server, and its resources.

# **About this task**

You can enable administration security and specify the required authorization mode for an integration node or integration server by using the command or in the node.conf.yaml or server.conf.yaml configuration file. When you have activated administration security, grant users or groups the required permissions to complete their tasks.

You can grant permissions to users of the web user interface by associating the web user account with a predefined role. For more information, see ["Role-based](#page-2514-0) security" on page 2503 and ["Managing](#page-2521-0) web user [accounts"](#page-2521-0) on page 2510.

# **Procedure**

To set up administration security for an integration node or integration server, complete the following steps:

1. Enable administration security and set the required authorization mode.

For more information, see "Enabling [administration](#page-2515-1) security" on page 2504.

2. Control access to the administration interfaces by using the authentication capabilities that are provided with IBM App Connect Enterprise.

For more information, see ["Authenticating](#page-2518-0) users for administration" on page 2507 and ["Managing](#page-2521-0) web user [accounts"](#page-2521-0) on page 2510.

3. Set the appropriate permissions to authorize users to complete specific tasks. For more information, see "Authorizing users for [administration"](#page-2527-0) on page 2516.

# <span id="page-2515-1"></span>**Enabling administration security**

Enable administration security on an integration node or integration server, to control which users can complete specific tasks against that integration node or server and its resources.

# **About this task**

If you do not enable administration security for an integration node, all users are able to complete all actions against the integration node and all its managed integration servers. If you do not enable administration security for an independent integration server (which is not managed by an integration node), all users are able to complete all actions against that integration server and its resources. If administration security is not enabled, web users can access the web user interface as the default user, with unrestricted access to data and resources.

You can enable administration security and specify the authorization mode for an integration node or integration server, either by setting the **authorizationEnabled** and **authorizationMode** properties in the node.conf.yaml or server.conf.yaml configuration files, or by using the **mqsichangeauthmode** command.

# **Procedure**

Enable administration security for an integration node or integration server by following the steps in one of the following topics:

- "Enabling administration security by using the node.conf.yaml or [server.conf.yaml](#page-2516-0) configuration file" on page [2505](#page-2516-0)
- "Enabling administration security by using the [mqsichangeauthmode](#page-2517-0) command" on page 2506

# **What to do next**

Set the required permissions to enable users to complete the appropriate tasks on the integration node or integration server and resources. This task is described in "Authorizing users for [administration"](#page-2527-0) on page [2516](#page-2527-0). For more information about specifying authorization modes, see "Configuring [administration](#page-2534-0) security to use file-based, queue-based, or LDAP [authorization"](#page-2534-0) on page 2523.

# <span id="page-2516-0"></span>*Enabling administration security by using the node.conf.yaml or server.conf.yaml configuration file*

Enable administration security on an integration node or integration server to control which users can complete specific tasks against it and its resources.

# **About this task**

If you do not enable administration security for an integration node, all users are able to complete all actions against the integration node and all its managed integration servers. If you do not enable administration security for an independent integration server, all users are able to complete all actions against that integration server and its resources. If administration security is not enabled, web users can access the web user interface as the default user, with unrestricted access to data and resources.

You can enable administration security and specify the authorization mode for the integration node or server, by setting properties in the **Admin Security** section of the node.conf.yaml or server.conf.yaml configuration file for the relevant integration node or server.

# **Procedure**

1. Open the node.conf.yaml or server.conf.yaml configuration file for your integration node or server, by using a YAML editor.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor; however, you must ensure that you do not include any tab characters, because they are not valid characters in YAML and would cause your configuration to fail. If you are using a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

- 2. In the relevant node.conf.yaml or server.conf.yaml file, set the **basicAuth**, **authorizationEnabled**, and **authorizationMode** properties:
	- a) Enable basic authentication by setting the **basicAuth** property to true:

basicAuth: true

b) Enable authorization by setting the **authorizationEnabled** property to true:

authorizationEnabled: true

c) Specify the authorization mode that you require, by setting the **authorizationMode** property to file, mq, or ldap.

For example, to enable administration security with the file-based authorization mode:

authorizationMode: file

- 3. Optional: If basic authentication is enabled, you can use the following properties to control the maximum number of login attempts that can be made within a specified period before the client is locked out:
	- **authMaxAttempts** the maximum number of login attempts that can be made during the specified period before being blocked (default is 5)
	- **authAttemptsDuration** the period of time (in seconds) during which the maximum number of login attempts can be made before being blocked (default is 300)
	- **authBlockedDuration** the period of time (in seconds) for which the client is blocked from logging in when the maximum number of login attempts has been reached without success (default is 300).

For example:

```
Admin Security
 Authentication
 # If basicAuth is enabled, a maximum of authMaxAttempts authentication attempts are
 allowed for a client within period authAttemptsDuration
 # If authMaxAttempts is reached without success, the client is locked out for period
 authBlockedDuration 
 basicAuth: true # Clients web user name and password will be
 authenticated when set true
 authMaxAttempts: 3 # Max allowed authentication attempts 
 authAttemptsDuration: 300 # Authentication attempts period in seconds 
 authBlockedDuration: 600 # Authentication blocked period in seconds
```
4. Save the modified .yaml file.

5. Restart the integration node or server for the changes to take effect.

# **What to do next**

Set the required permissions to enable users to complete the appropriate tasks on the integration node or server and its resources. This task is described in "Authorizing users for [administration"](#page-2527-0) on page 2516. For more information about specifying authorization modes, see "Configuring [administration](#page-2534-0) security to use file-based, queue-based, or LDAP [authorization"](#page-2534-0) on page 2523.

# <span id="page-2517-0"></span>*Enabling administration security by using the mqsichangeauthmode command*

Enable administration security on an integration node or server to control which users can complete specific tasks against it and its resources.

# **About this task**

If administration security is not enabled, web users can access the web user interface as the default user, with unrestricted access to data and resources.

If you do not enable administration security for an integration node, all users are able to complete all actions against the integration node, the integration servers that it manages, and all associated resources. If you do not enable administration security for an independent integration server, all users are able to complete all actions against the integration server and its resources.

You can enable administration security and specify the authorization mode for the integration node or server by using the **mqsichangeauthmode** command to specify queue-based administration security, or file-based authorization mode. For information about LDAP authorization, see "Configuring [authorization](#page-2548-0) by using LDAP [groups"](#page-2548-0) on page 2537.

You can set additional administration security properties, such as the maximum number of login attempts that can be made before a client is locked out, by editing the node.conf.yaml or server.conf.yaml configuration file for the integration node or server. For more information, see "Enabling [administration](#page-2516-0) security by using the node.conf.yaml or [server.conf.yaml](#page-2516-0) configuration file" on page 2505.

To enable administration security by using the **mqsichangeauthmode** command, complete the following steps:

- 1. Stop the integration node by using the web user interface or by running the command.
- 2. Enable administration security and specify the authorization mode, by using the command:
	- a) Enable administration security by specifying the **-s active** parameter on the **mqsichangeauthmode** command.
	- b) Specify the authorization mode that you require by using the **-m** parameter.

For example, to enable administration security with the file-based authorization mode for the ACE11NODE integration node, enter the following command:

**mqsichangeauthmode** ACE11NODE -s active -m file

where -s active enables administration security for the integration node, and -m file specifies the file-based authorization mode.

If you have chosen to use queue-based administration security (mq mode), ensure that the queue manager specified on the integration node is running.

3. Ensure that the system user ID that runs the **mqsichangeauthmode** command is a member of the mqbrkrs group. Read, write, and execute permissions are granted automatically on the integration node to all user IDs that belong to this group.

If you have chosen to use queue-based administration security (mq mode), ensure that the user ID is a member of the mqm group, with permission to create the required authorization queues. If the queues are not created automatically, you can create them manually; see ["Creating](#page-110-0) the default system queues on an IBM MQ queue [manager"](#page-110-0) on page 99. For more information, see ["Authorization](#page-2512-0) queues for queue-based [administration](#page-2512-0) security" on page 2501.

Manage the membership of the mqbrkrs group and mqm group with care, and ensure that this level of authorization is granted only to users who require it.

4. Start the integration node by using the web user interface or the command.

# **What to do next**

Set the required permissions to enable users to complete the appropriate tasks on the integration node and its resources. This task is described in "Authorizing users for [administration"](#page-2527-0) on page 2516. For more information about specifying authorization modes, see "Configuring [administration](#page-2534-0) security to use filebased, queue-based, or LDAP [authorization"](#page-2534-0) on page 2523.

# <span id="page-2518-0"></span>**Authenticating users for administration**

Authentication is the process of establishing the identity of a user or system and verifying that the identity is valid. You can control access to the IBM App Connect Enterprise administration interfaces by using the authentication capabilities that are provided with the product.

# **Before you begin**

Read the following topics:

- ["Administration](#page-2508-1) security overview" on page 2497
- "Setting up [administration](#page-2515-0) security" on page 2504
- ["Role-based](#page-2514-0) security" on page 2503

# **About this task**

IBM App Connect Enterprise provides authentication support for the following administration interfaces:

• IBM App Connect Enterprise web user interface.

- IBM App Connect Enterprise RESTful application programming interface (REST API).
- IBM App Connect Enterprise Toolkit.
- IBM App Connect Enterprise commands.

If administration security authentication (**basicAuth**) is enabled, users of the web user interface and the REST API must log in with a user ID and password. If LDAP authentication is enabled on the integration node or independent integration server, then all users are authenticated by the LDAP server. Any local passwords are ignored. If LDAP authentication is not configured, then the user ID and password are checked against the credentials that are held in the integration node or independent integration server. Users' access to data and resources is controlled by the permissions that are associated with their role. For more information, see ["Role-based](#page-2514-0) security" on page 2503.

If administration security is not enabled, web users can interact with the IBM App Connect Enterprise web user interface without logging on. They interact with the web UI as the 'default' user and can access all data and resources. For users of the REST API, all REST requests are unrestricted if administration security is not enabled.

For the following administration interfaces, authentication is provided only by the system login; no additional authentication is carried out:

- IBM App Connect Enterprise Toolkit
- IBM Integration API
- IBM App Connect Enterprise commands (when they make a local connection, specifying only the integration node name)

For more information about authenticating users for administration, see ["Managing](#page-2521-0) web user accounts" on page [2510](#page-2521-0) and ["Accessing](#page-100-0) the web user interface" on page 89.

For more information about authenticating web user accounts by using LDAP, see ["Enabling](#page-2522-0) LDAP [authentication"](#page-2522-0) on page 2511.

For more information about authorizing users based on the role to which they are assigned, see "Authorizing users for [administration"](#page-2527-0) on page 2516.

You can enable authentication for users of IBM App Connect Enterprise administration interfaces, either by using the **mqsichangeauthmode** command, or by setting security properties in the appropriate .yaml configuration file for your integration node or server.

# **Procedure**

Enable authentication by completing the steps in one of the following tasks:

- "Enable authentication by using the [mqsichangeauthmode](#page-2519-0) command" on page 2508
- "Enable authentication by modifying the node.conf.yaml or [server.conf.yaml](#page-2520-0) file" on page 2509

# <span id="page-2519-0"></span>*Enable authentication by using the mqsichangeauthmode command*

#### **About this task**

Complete the following steps to enable authentication for users of the IBM App Connect Enterprise administration interfaces, by using the **mqsichangeauthmode** command:

1. Run the **mqsichangeauthmode** command on your integration node or server. Specify the **-b** parameter to enable authentication only, as shown in the following example:

**mqsichangeauthmode** -w *myIntegrationServerWorkPath* -b active

In this example, authentication is enabled on the independent integration server, the work path of which is specified by the **-w** parameter.

In the following example, authentication is enabled on the integration node ACE11NODE:

**mqsichangeauthmode** ACE11NODE -b active

Alternatively, you can specify the **-s** parameter, which configures both authentication and authorization. For more information, see command.

2. Restart your integration node or integration server for the changes to take effect.

### <span id="page-2520-0"></span>*Enable authentication by modifying the node.conf.yaml or server.conf.yaml file*

### **About this task**

Modify properties in the .yaml configuration file for your integration node or integration server to enable authentication for users of the IBM App Connect Enterprise administration interfaces.

### **Procedure**

1. Open the node.conf.yaml or server.conf.yaml configuration file for your integration node or server, by using a YAML editor.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor. However, you must ensure that you do not include any tab characters, which are invalid characters in YAML and would cause your configuration to fail. If you are using a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

2. In the Admin Security Authentication section of the .yaml configuration file, set the **basicAuth** property to true:

basicAuth: true

- 3. Optional: If basic authentication is enabled, you can use the following properties to set the maximum number of login attempts that can be made within a specified period before the client is locked out:
	- **authMaxAttempts** the maximum number of login attempts that can be made during the specified period before the user is blocked from logging in (default is 5)
	- **authAttemptsDuration** the time (in seconds) during which the maximum number of login attempts can be made before the user is blocked from logging in (default is 300)
	- **authBlockedDuration** the time (in seconds) for which the client is blocked from logging in when the maximum number of login attempts has been reached without success (default is 300).

For example,

| Admin Security                                                                       |                    |
|--------------------------------------------------------------------------------------|--------------------|
| Authentication                                                                       |                    |
| # If basicAuth is enabled, a maximum of authMaxAttempts authentication attempts are  |                    |
| allowed for a client within period authAttemptsDuration                              |                    |
| # If authMaxAttempts is reached without success, the client is locked out for period |                    |
| authBlockedDuration                                                                  |                    |
| basicAuth: true                                                                      | # Clients web user |
| name and password will be authenticated when set true                                |                    |
| authMaxAttempts: 3                                                                   | # Max allowed      |
| authentication attempts                                                              |                    |
| authAttemptsDuration: 300                                                            | # Authentication   |
| attempts period in seconds                                                           |                    |

- 4. Save the .yaml configuration file.
- 5. Restart your integration node or integration server for the changes to take effect.

#### <span id="page-2521-0"></span>*Managing web user accounts*

IBM App Connect Enterprise administrators can use the **mqsiwebuseradmin** command to create a new web user, to set, or change a web user's password, to remove a web user or to assign a web user to a role.

### **Before you begin**

Read the following topics:

- web user interface
- ["Accessing](#page-100-0) the web user interface" on page 89
- ["Role-based](#page-2514-0) security" on page 2503

# **About this task**

If administration security is enabled, web users can access the web user interface only when they log on using their web user account. As an administrator, you can create multiple roles, with different permissions assigned to them. You can then assign one or more web users to a role. The web users access to data and resources is controlled by the permissions that are set for their role. For more information, see ["Role-based](#page-2514-0) security" on page 2503.

If administration security is not enabled, web users can interact with the web user interface without logging on. They interact with the web user interface as the 'default' user and can access all data and resources.

If the integration node or integration server is configured to use file-based authorization, you assign permissions to the role by using the **mqsichangefileauth** command or in the node.conf.yaml or server.conf.yaml configuration file. Permissions are set for the integration node or integration server, and the data capture object. For more information about setting permissions for file-based authorization, see "Setting file-based [permissions"](#page-2541-0) on page 2530.

If the integration node is configured to use queue-based authorization (**mq** mode), you must create a system user ID on the operating system that is running your integration node. This system user is then used as a role, and you assign permissions to it by setting them on the following authorization queues:

- SYSTEM.BROKER.AUTH
- SYSTEM.BROKER.AUTH.*integrationServerName*
- SYSTEM.BROKER.DC.AUTH

For more information about setting permissions for queue-based authorization, see "Setting [queue-based](#page-2544-0) [permissions"](#page-2544-0) on page 2533.

If the integration node or integration server is configured to use LDAP authorization, you assign permissions to the role by configuring node.conf.yaml or server.conf.yaml configuration file. Permissions are set for the integration node or integration server. For information about setting permissions for LDAP authorization, see "Configuring [authorization](#page-2548-0) by using LDAP groups" on page 2537.

For more information about how to set the permissions that are required for using the web user interface, see ["Controlling](#page-2555-0) access to data and resources in the web user interface" on page 2544.

When you define your roles and set the required permissions, you can assign web users to the appropriate role, and they acquire permissions through their assigned role.

#### **Procedure**

Complete these steps to grant access to web users based on their assigned role:

- 1. Stop the integration node or integration server for which you are configuring administration security.
- 2. Enable administration security for the integration node or server by using the **mqsichangeauthmode** command, or in the node.conf.yaml or server.conf.yaml configuration file, specifying your chosen authorization mode.

For example, to enable administration security with the file-based authorization mode for the ACE11NODE integration node, enter the following command.

**mqsichangeauthmode** ACE11NODE -s active -m file

where -s active enables administration security for the integration node, and -m file specifies the file-based authorization mode.

The following example enables authentication only (not authorization) on an independent integration server whose work path is specified by the **-w** parameter:

```
mqsichangeauthmode -w myIntegrationServerWorkpath -b active
```
For more information, see command and "Enabling [administration](#page-2515-1) security" on page 2504.

- 3. Define the roles and their associated permissions. You can assign permissions to each role that you identify. For example, you might decide that your web users can be categorized into two main roles: web administrators and web users. Define a role for each of these groups of users (for example, ACEUsers and ACEAdmins) with permissions that allow them to complete the required tasks, such as viewing or modifying resources:
	- If the integration node or server is configured to use file-based authorization (**file** mode), you define the roles and associated permissions by using the **mqsichangefileauth** command or in the node.conf.yaml or server.conf.yaml configuration file. For more information about setting permissions for file-based authorization, see "Setting file-based [permissions"](#page-2541-0) on page 2530.
	- If the integration node is configured to use queue-based authorization (**mq** mode), you must create a system user ID on the operating system for each role that you identify. You must then assign permissions to the system user ID, which is then used as a role. For information about setting permissions for queue-based authorization, see "Setting [queue-based](#page-2544-0) permissions" on page 2533.
	- If the integration node or server is configured to use LDAP authorization (**ldap** mode), you define the roles and associated permissions by configuring the node.conf.yaml or server.conf.yaml configuration file. For information about setting permissions for LDAP authorization, see "Configuring [authorization](#page-2548-0) by using LDAP groups" on page 2537.

For more information about setting the appropriate permissions, see ["Authorizing](#page-2527-0) users for [administration"](#page-2527-0) on page 2516 and ["Controlling](#page-2555-0) access to data and resources in the web user interface" on page [2544](#page-2555-0).

4. Use the **mqsiwebuseradmin** command to create your web user accounts and assign them to the appropriate roles.

For more information, see command. For more information about roles, see ["Role-based](#page-2514-0) security" on page [2503](#page-2514-0). For more information about authenticating web user accounts by using LDAP, see "Enabling LDAP authentication by using the [mqsichangeproperties](#page-2526-0) command" on page 2515.

If you add a local password by using the **-a** parameter, and LDAP authentication is enabled, the local password is ignored. When LDAP authentication is enabled, all web user logins must be authenticated by using LDAP. Any local passwords are ignored.

5. Restart the integration node or integration server for the changes to take effect.

# <span id="page-2522-0"></span>*Enabling LDAP authentication*

Web user accounts can be authenticated against a Lightweight Directory Access Protocol (LDAP) or Secure LDAP (LDAPS) server. You can authenticate web users by using the REST API, the web user

interface, the IBM App Connect Enterprise Toolkit, or custom integration applications that use the Integration API.

# **Before you begin**

Ensure that you have an LDAP server that is LDAP Version 3 compliant, for example:

- IBM Tivoli Directory Server
- Microsoft Active Directory
- OpenLDAP

# **About this task**

You can enable LDAP authentication for an integration node. See "Enabling an [integration](#page-2523-0) node to use LDAP for [authentication"](#page-2523-0) on page 2512. You can also enable LDAP authentication for an integration server. See "Enabling an integration server to use LDAP for [authentication"](#page-2524-0) on page 2513.

If a web user account has a local password, and LDAP authentication is enabled, the local password is ignored. When LDAP authentication is enabled, all web user logins must be authenticated by using LDAP. Any local passwords are ignored.

<span id="page-2523-0"></span>*Enabling an integration node to use LDAP for authentication*

# **About this task**

You can enable LDAP authentication for an integration node by modifying the node.conf.yaml configuration file, by following the steps in the following procedure. Alternatively, you can enable LDAP authentication for an integration node by running the

mqsichangeproperties command. For more information, see "Enabling LDAP [authentication](#page-2526-0) by using the [mqsichangeproperties](#page-2526-0) command" on page 2515.

# **Procedure**

- 1. Stop the integration node. See "Starting and stopping an [integration](#page-258-1) node on Windows, Linux, and UNIX [systems"](#page-258-1) on page 247.
- 2. Open the node.conf.yaml configuration file for your integration node by using a YAML editor.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor. However, you must ensure that you do not include any tab characters because they are invalid in YAML and would cause your configuration to fail. If you are using a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

The properties that you need to set are in the **Admin Security** section of the node.conf.yaml configuration file:

```
Admin Security:
# Authentication
 #basicAuth: true # Clients web user name
 and password will be authenticated when set true
 #ldapUrl: ldap[s]://server[:port]/baseDN[?[uid_attr][?[base|sub]]] # ldap authentication
 url
 #ldapBindDn: ldap::adminAuthentication # Resource alias or
 full bind dn
 #ldapBindPassword: ldap::adminAuthentication # Resource alias or
 bind password
 # Authorization
 #authorizationEnabled: false # Clients web user role will be authorized when set true
 #authorizationMode: 'file' # Set authorization mode. Choose 1 of : ldap, file or mq
```
- 3. Set the following properties:
	- a) Set the **basicAuth** property to true.
	- b) Set the **ldapUrl** property to the URL of your LDAP server.
	- c) Optional: Specify the service credentials to be used by the integration node when it binds to the LDAP server during a query. This information is required if the sub option is used in the **ldapUrl** and your LDAP server does not support anonymous bind.

To specify these credentials, set the **ldapBindDn** and **ldapBindPassword** properties. For example:

- **ldapBindDn**: *CN=XXXXXXXXX-XXXXXX,OU=PSST,OU=SAUsers,OU=PBS,OU=SS,DC=ent,DC=ds,DC=xxx,DC=xxx*
- **ldapBindPassword**: *ldap::adminAuthentication*

Set these properties by using one of the following methods:

- Set the properties in the node.conf.yaml file (which stores the credential in clear text).
- Set an alias name that you then use with the **mqsisetdbparms** command.
- Set an alias name that you then use with the **mqsicredentials** command to store the LDAP bind DN and password.
- 4. Start the integration node. See "Starting and stopping an [integration](#page-258-1) node on Windows, Linux, and UNIX [systems"](#page-258-1) on page 247.
- 5. Optional: Configure the web user accounts for each user that you want to authorize. This step is not required if you intend to configure authorization by using LDAP groups. See "Configuring [authorization](#page-2548-0) by using LDAP [groups"](#page-2548-0) on page 2537. The step is required when you use file-based or queue-based authorization. See "Configuring [administration](#page-2534-0) security to use file-based, queue-based, or LDAP [authorization"](#page-2534-0) on page 2523. Either create new web user accounts or modify existing web user accounts:
	- Create a web user account by using the **mqsiwebuseradmin** command. For example,

mqsiwebuseradmin *intNode* -c -u *ldapusername* -x -r *sysrole*

where *ldapusername* is the username in the LDAP directory, and *sysrole* is the role to associate with the web user account. For more information about roles, see ["Role-based](#page-2514-0) security" on page 2503.

• Modify an existing web user account to remove any local password. For example,

mqsiwebuseradmin *intNode* -m -u *ldapusername* -x -r *sysrole*

You can modify an existing web user account to be authenticated by using LDAP only if the existing username matches the username in the LDAP directory. If the usernames do not match, you must create a new web user account.

<span id="page-2524-0"></span>*Enabling an integration server to use LDAP for authentication*

# **Procedure**

- 1. Stop the integration server. See "Stopping an [integration](#page-265-0) server" on page 254.
- 2. Open the server.conf.yaml configuration file for your integration server by using a YAML editor.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor. However, you must ensure that you do not include any tab characters because they are invalid in YAML and would cause your configuration to fail. If you are using a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

The properties that you need to set are in the **Admin Security** section of the server.conf.yaml configuration file:

**Admin Security**: # Authentication

```
 #basicAuth: true # Clients web user name
 and password will be authenticated when set true
 #ldapUrl: ldap[s]://server[:port]/baseDN[?[uid_attr][?[base|sub]]] # ldap authentication
 url
 #ldapBindDn: ldap::adminAuthentication # Resource alias or
 full bind dn
 #ldapBindPassword: ldap::adminAuthentication # Resource alias or
 bind password
 # Authorization
 #authorizationEnabled: false # Clients web user role will be authorized when set true
 #authorizationMode: 'file' # Set authorization mode. Choose 1 of : ldap, file or mq
```
- 3. Set the following properties:
	- a) Set the **basicAuth** property to true.
	- b) Set the **ldapUrl** property to the URL of your LDAP server.
	- c) Optional: Specify the service credentials to be used by the integration server when it binds to the LDAP server during a query. This information is required if the sub option is used in the **ldapUrl** and your LDAP server does not support anonymous bind.

To specify these credentials, set the **ldapBindDn** and **ldapBindPassword** properties. For example:

- **ldapBindDn**: *CN=XXXXXXXXX-XXXXXX,OU=PSST,OU=SAUsers,OU=PBS,OU=SS,DC=ent,DC=ds,DC=xxx,DC=xxx*
- **ldapBindPassword**: *ldap::adminAuthentication*

Set these properties by using one of the following methods: s

- Set the properties in the server.conf.yaml file (which stores the credential in clear text).
- Set an alias name that you then use with the **mqsisetdbparms** command.
- Set an alias name that you then use with the **mqsicredentials** command to store the LDAP bind DN and password.
- 4. Start the integration server. See "Starting an [integration](#page-261-0) server" on page 250.
- 5. Optional: Configure the web user accounts for each user that you want to authorize. This step is not required if you intend to configure authorization by using LDAP groups. See "Configuring [authorization](#page-2548-0) by using LDAP [groups"](#page-2548-0) on page 2537. The step is required when you use file-based or queue-based authorization. See "Configuring [administration](#page-2534-0) security to use file-based, queue-based, or LDAP [authorization"](#page-2534-0) on page 2523. Either create new web user accounts or modify existing web user accounts:
	- Create a web user account by using the **mqsiwebuseradmin** command. For example,

mqsiwebuseradmin *intNode* -c -u *ldapusername* -x -r *sysrole*

where *intNode* is the name of the integration node, *ldapusername* is the username in the LDAP directory, and *sysrole* is the role to associate with the web user account. For more information about roles, see ["Role-based](#page-2514-0) security" on page 2503.

• Modify an existing web user account to remove any local password. For example,

mqsiwebuseradmin *intNode* -m -u *ldapusername* -x -r *sysrole*

You can modify an existing web user account to be authenticated by using LDAP only if the existing username matches the username in the LDAP directory. If the usernames do not match, you must create a new web user account.

#### **What to do next**

You might want to authorize users for administration. For more information, see ["Authorizing](#page-2527-0) users for [administration"](#page-2527-0) on page 2516.

<span id="page-2526-0"></span>*Enabling LDAP authentication by using the mqsichangeproperties command* Web user accounts can be authenticated against a Lightweight Directory Access Protocol (LDAP) or Secure LDAP (LDAPS) server. You can authenticate web users by using the REST API, the web user interface, the IBM App Connect Enterprise Toolkit, or custom integration applications that use the Integration API.

# **Before you begin**

Ensure that you have an LDAP server that is LDAP Version 3 compliant, for example:

- IBM Tivoli Directory Server
- Microsoft Active Directory
- OpenLDAP

# **Procedure**

- 1. Open a command window that is configured for your environment.
- 2. To set the LDAP server that you want to use for authentication, enter the following command on the command line.

```
mqsichangeproperties intNode -b RestAdminListener -n ldapUrl
-v "ldapURL"
```
where *intNode* is the name of your integration node and *ldapURL* is the URL for your LDAP.

Enter the *ldapURL* by using the following syntax:

```
ldap[s]://server[:port]/baseDN[?[uid_attr][?[base|sub]]]
```
#### **ldap or ldaps**

(Required) Fixed protocol string. Use ldaps to specify that SSL is used.

#### **server**

(Required) Name or IP address of the LDAP server.

#### **port**

(Optional) Port on the LDAP server. If SSL is not enabled, the default port is 389. If SSL is enabled, the default port is 636.

#### **baseDN**

(Required) String that defines the base distinguished name (DN) of all users in the directory. If users exist in different subtrees, specify a common subtree under which a search on the username uniquely resolves to the required user entry, and set the sub attribute.

If users who need access to the integration exist in multiple base DNs, you can specify more than one base DN in the *ldapURL* by enclosing each base DN in parentheses. The following syntax shows how to specify the *ldapURL* when users exist in three base DNs:

ldap[s]://server[:port]/|(baseDN1)(baseDN2)(baseDN3)[?[uid\_attr][?[base|sub]]]

#### **uid\_attr**

(Optional) String that defines the attribute to which the incoming username maps, typically uid, CN, or email address. The default is uid.

#### **base or sub**

(Optional) Defines whether to run a base or subtree search. If base is selected, the authentication is faster because the DN of the user is constructed from the uid\_att, username, and baseDN

values. If sub is selected, a search must be completed before the DN can be resolved. The default is sub.

For example,

ldap://ldap.acme.com:389/ou=sales,o=acme.com

or

ldaps://localhost:636/ou=sales,o=acme?cn?base

Put public server certificates in the integration node truststore for use with LDAPS connections; do not put them in the RestAdminListener truststore.

3. Optional: If you want to configure authorization by using LDAP groups, you must set the **authorizationMode** property to 'ldap', by using the **mqsichangeauthmode** command, or by setting it in the .yaml configuration file.

If you set the **authorizationMode** property to 'file', or 'mq', and you enabled LDAP authentication, you must configure the authorization role for web user account for each user that you want to authorize. To configure the role for each web user, either create new web user account or modify any existing web user accounts as follows:

• Create a web user account by using the **mqsiwebuseradmin** command. For example,

mqsiwebuseradmin *intNode* -c -u *ldapusername* -x -r *sysrole*

where *ldapusername* is the username in the LDAP directory, and *sysrole* is the role to associate with the web user account. For more information about roles, see ["Role-based](#page-2514-0) security" on page 2503.

If you add a local password by using the **-a** parameter, and LDAP authentication is enabled, the local password is ignored. When LDAP authentication is enabled, all web user logins must be authenticated by using LDAP. Any local passwords are ignored.

• Modify an existing web user account to remove any local password. For example,

mqsiwebuseradmin *intNode* -m -u *ldapusername* -x -r *sysrole*

You can modify an existing web user account to be authenticated by using LDAP only if the existing username matches the username in the LDAP directory. If the usernames do not match, you must create a new web user account.

### **What to do next**

You might want to authorize users for administration. For more information, see ["Authorizing](#page-2527-0) users for [administration"](#page-2527-0) on page 2516.

# <span id="page-2527-0"></span>**Authorizing users for administration**

Authorize users to complete specific tasks against an integration node or server and its resources.

# **About this task**

Three levels of permission are supported for IBM App Connect Enterprise administration security: read, write, and execute. These permissions can be applied to each role for the following types of objects:

- Integration node resources
- Integration server resources
- Data resources (record-replay)

For more information about roles, see ["Role-based](#page-2514-0) security" on page 2503.

You can enable administration security for an integration node or integration server, either by using the **mqsichangeauthmode** command, or by setting the security properties in the node.conf.yaml or server.conf.yaml configuration files.

If you enable administration security for an integration node, you can also choose which authorization mode (file-based, queue-based, or LDAP authorization) will be used for setting permissions. For independent integration servers (which are not managed by an integration node), you can specify filebased authorization or LDAP authorization.

You control access to an **integration node** (and the integration servers that it manages) by setting filebased or queue-based permissions, or LDAP authorization. You can set file-based permissions either by using the **mqsichangefileauth** command, or by setting properties in the node.conf.yaml configuration file. You can set queue-based permissions by using IBM MQ authorization queues on the queue manager that is specified on the integration node. You can set LDAP authorization by setting properties in the node.conf.yaml configuration file. For information about the permissions that are required for working with an integration node and its resources, see ["Permissions](#page-2529-0) for acting on integration nodes, integration servers, and [resources"](#page-2529-0) on page 2518.

When you enable administration security for an **integration node**, the default mode of authorization depends on whether a queue manager is specified on the integration node. If a queue manager has been specified, authorization for the integration node is based on IBM MQ queues by default (mq mode), and the required queues used for setting authorization are created automatically when the integration node is created. If you create an integration node without specifying an associated queue manager, file-based authorization (file mode) is used by default.

You can control access to an independent **integration server** (which is not managed by an integration node) by using either file-based permissions, or LDAP authorization. You can set file-based permissions either by using the **mqsichangefileauth** command or by setting properties in the server.conf.yaml configuration file. You can set LDAP authorization by setting properties in the server.conf.yaml configuration file.

If you are using any IBM App Connect Enterprise functions that require access to IBM MQ, you must set the required permissions that enable the connection to be made to the queue manager that is specified on the integration node. For information about these permissions, see ["Permissions](#page-2532-0) for connecting to a queue [manager"](#page-2532-0) on page 2521. When you have set the required permissions for connecting to the queue manager, you can set the permissions that authorize users to act on the integration node and its resources.

For information about authentication, see ["Authenticating](#page-2518-0) users for administration" on page 2507.

# **Procedure**

Complete the following steps to set the required authorization mode and to authorize users to work with an integration node or server and its resources:

1. Ensure that administration security for the integration node or server is enabled and configured to use the required authorization mode, as described in "Configuring [administration](#page-2534-0) security to use filebased, queue-based, or LDAP [authorization"](#page-2534-0) on page 2523.

To find out which authorization mode is currently in effect, see "Checking the [authorization](#page-2540-0) mode" on page [2529](#page-2540-0).

2. If you are using queue-based administration security for an integration node, set the required permissions to enable users to connect to the IBM MQ queue manager.

For information about these permissions, see ["Permissions](#page-2532-0) for connecting to a queue manager" on page [2521](#page-2532-0).

3. Set the required permissions to enable users to complete tasks on an integration node or server and its resources. For information about the permissions that are required, see ["Permissions](#page-2529-0) for acting on integration nodes, integration servers, and [resources"](#page-2529-0) on page 2518.

For information about how to set the permissions, see "Setting file-based [permissions"](#page-2541-0) on page 2530, "Setting [queue-based](#page-2544-0) permissions" on page 2533, and "Configuring [authorization](#page-2548-0) by using LDAP [groups"](#page-2548-0) on page 2537.

4. You can control web users' access to data and resources by assigning permissions to the role that the users are assigned to. For more information, see ["Controlling](#page-2555-0) access to data and resources in the web user [interface"](#page-2555-0) on page 2544.

### <span id="page-2529-0"></span>*Permissions for acting on integration nodes, integration servers, and resources*

Permissions are required for users to act on integration nodes, integration servers, and resources.

Authorization to perform administrative tasks is determined by the permissions that are granted to the role to which the user has been assigned. The following tables show the permissions that are required for the user's assigned role in order for them to carry out specific tasks, depending on whether you are using queue-based, file-based, or LDAP administration security. For information about how to specify an authorization mode, see "Configuring [administration](#page-2534-0) security to use file-based, queue-based, or LDAP [authorization"](#page-2534-0) on page 2523.

If you are using any IBM App Connect Enterprise functions that require access to IBM MQ, you must also set the required permissions for connecting to the queue manager that is specified on the integration node. For information about the permissions that are required for connecting to the queue manager, see ["Permissions](#page-2532-0) for connecting to a queue manager" on page 2521.

| Table<br>78.<br>MQ<br>queue-based<br>permissions<br>required<br>for<br>acting<br>on<br>an<br>integration<br>node |                                   |                                                |                                                                                           |
|------------------------------------------------------------------------------------------------------------------|-----------------------------------|------------------------------------------------|-------------------------------------------------------------------------------------------|
| Action                                                                                                           | Integration<br>node<br>permission | MQ<br>queue-based<br>security:<br>IBM MQ queue | MQ<br>queue-based<br>security: IBM MQ<br>permission<br>(set<br>on<br>setmqaut<br>command) |
| View                                                                                                             | read                              | SYSTEM.BROKER.AUTH                             | +INQ                                                                                      |
| Create                                                                                                           | write                             | SYSTEM.BROKER.AUTH                             | +PUT                                                                                      |
| Delete                                                                                                           | write                             | SYSTEM.BROKER.AUTH                             | +PUT                                                                                      |
| Modify                                                                                                           | write                             | SYSTEM.BROKER.AUTH                             | +PUT                                                                                      |
| Start                                                                                                            | execute                           | SYSTEM.BROKER.AUTH                             | +SET                                                                                      |
| Stop                                                                                                             | execute                           | SYSTEM.BROKER.AUTH                             | +SET                                                                                      |
| Inject                                                                                                           | execute                           | SYSTEM.BROKER.AUTH                             | +SET                                                                                      |

*Table 79. File-based permissions required for acting on an integration node*

| Action | Integration<br>node<br>permission | File-based<br>security:<br>Object flag (set on<br>mqsichangefileauth<br>command) | File-based<br>security:<br>File<br>permission<br>(set<br>on<br>mqsichangefileauth<br>command<br>or<br>in<br>a<br>node.conf.yaml<br>file) |
|--------|-----------------------------------|----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| View   | read                              |                                                                                  | read+                                                                                                                                    |
| Create | write                             |                                                                                  | write+                                                                                                                                   |
| Delete | write                             |                                                                                  | write+                                                                                                                                   |
| Modify | write                             |                                                                                  | write+                                                                                                                                   |
| Start  | execute                           |                                                                                  | execute+                                                                                                                                 |
| Stop   | execute                           |                                                                                  | execute+                                                                                                                                 |
| Inject | execute                           |                                                                                  | execute+                                                                                                                                 |

Where no object flag is specified on the command command, the file-based permissions are set at the level of the integration node.

*Table 80. LDAP permissions required for acting on an integration node*

| Action | Integration<br>node<br>permission | LDAP<br>security:<br>Permission<br>(set<br>in<br>node.conf.yaml<br>configuration<br>file) |
|--------|-----------------------------------|-------------------------------------------------------------------------------------------|
| View   | read                              | 'read+'                                                                                   |
| Create | write                             | write+                                                                                    |
| Delete | write                             | 'write+'                                                                                  |
| Modify | write                             | 'write+'                                                                                  |
| Start  | execute                           | 'execute+'                                                                                |
| Stop   | execute                           | 'execute+'                                                                                |
| Inject | execute                           | 'execute+'                                                                                |

*Table 81. MQ queue-based permissions required for acting on an integration server that is managed by an integration node*

| Action | Integration<br>node<br>permission | MQ<br>queue-based<br>security:<br>IBM MQ queue | MQ<br>queue-based<br>security: IBM MQ<br>permission<br>(set<br>on<br>setmqaut<br>command) |
|--------|-----------------------------------|------------------------------------------------|-------------------------------------------------------------------------------------------|
| View   | read                              | SYSTEM.BROKER.AUTH.integrationServerNam+INQ    | e                                                                                         |
| Create | write                             | SYSTEM.BROKER.AUTH.integrationServerNam+PUT    | e                                                                                         |
| Delete | write                             | SYSTEM.BROKER.AUTH.integrationServerNam+PUT    | e                                                                                         |
| Modify | write                             | SYSTEM.BROKER.AUTH.integrationServerNam+PUT    | e                                                                                         |
| Start  | execute                           | SYSTEM.BROKER.AUTH.integrationServerNam+SET    | e                                                                                         |
| Stop   | execute                           | SYSTEM.BROKER.AUTH.integrationServerNam+SET    | e                                                                                         |

*Table 82. File-based permissions required for acting on an integration server that is managed by an integration node*

| Action | Integration<br>node<br>permission | File-based<br>security:<br>Object flag (set on<br>mqsichangefileauth<br>command) | File-based<br>security:<br>File<br>permission<br>(set<br>on<br>mqsichangefileauth<br>command<br>or<br>in<br>a<br>node.conf.yaml<br>file) |
|--------|-----------------------------------|----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| View   | read                              | -e integration_server                                                            | read+                                                                                                                                    |
| Create | write                             | -e integration_server                                                            | write+                                                                                                                                   |
| Delete | write                             | -e integration_server                                                            | write+                                                                                                                                   |
| Modify | write                             | -e integration_server                                                            | write+                                                                                                                                   |
| Start  | execute                           | -e integration_server                                                            | execute+                                                                                                                                 |
| Stop   | execute                           | -e integration_server                                                            | execute+                                                                                                                                 |

*Table 83. LDAP permissions required for acting on an integration server that is managed by an integration node*

| Action | Integration<br>node<br>permission | LDAP<br>security:<br>Permission<br>(set<br>in<br>the<br>node.conf.yaml<br>configuration<br>file<br>of<br>the<br>integration<br>node<br>that<br>manages<br>the<br>integration<br>server) |
|--------|-----------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| View   | read                              | 'read+'                                                                                                                                                                                 |
| Create | write                             | write+                                                                                                                                                                                  |
| Delete | write                             | 'write+'                                                                                                                                                                                |
| Modify | write                             | 'write+'                                                                                                                                                                                |
| Start  | execute                           | 'execute+'                                                                                                                                                                              |
| Stop   | execute                           | 'execute+'                                                                                                                                                                              |

*Table 84. File-based permissions required for acting on an independent integration server (not managed by an integration node)*

| Action | File-based<br>security:<br>Object<br>flag<br>(set<br>on<br>mqsichangefileauth<br>command) | File-based<br>security:<br>File<br>permission<br>(set<br>on<br>mqsichangefileauth<br>command<br>or<br>in<br>a<br>server.conf.yaml<br>file) |
|--------|-------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| View   | -e integration_server                                                                     | read+                                                                                                                                      |
| Create | -e integration_server                                                                     | write+                                                                                                                                     |
| Delete | -e integration_server                                                                     | write+                                                                                                                                     |
| Modify | -e integration_server                                                                     | write+                                                                                                                                     |
| Start  | -e integration_server                                                                     | execute+                                                                                                                                   |
| Stop   | -e integration_server                                                                     | execute+                                                                                                                                   |
| Inject | -e integration_server                                                                     | execute+                                                                                                                                   |

*Table 85. LDAP permissions required for acting on an independent integration server (not managed by an integration node)*

| Action | LDAP<br>security:<br>Permission<br>(set<br>in<br>server.conf.yaml<br>configuration<br>file) |
|--------|---------------------------------------------------------------------------------------------|
| View   | 'read+'                                                                                     |
| Create | 'write+'                                                                                    |
| Delete | 'write+'                                                                                    |
| Modify | 'write+'                                                                                    |
| Start  | 'execute+'                                                                                  |
| Stop   | 'execute+'                                                                                  |
| Inject | 'execute+'                                                                                  |

| Table<br>86.<br>Permissions<br>required<br>for<br>acting<br>on<br>a<br>data<br>object |                                   |                                             |                                                                                              |                                                                                  |                                                                                            |
|---------------------------------------------------------------------------------------|-----------------------------------|---------------------------------------------|----------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Action                                                                                | Integration<br>node<br>permission | MQ<br>queue-based<br>security: IBM MQ queue | MQ<br>queue<br>based<br>security:<br>IBM MQ<br>permission<br>(set on<br>setmqaut<br>command) | File-based<br>security: Object<br>flag (set on<br>mqsichangefileauth<br>command) | File-based<br>security: File<br>permission<br>(set<br>on<br>mqsichangefileauth<br>command) |
| View                                                                                  | read                              | SYSTEM.BROKER.DC.AUTH+INQ                   |                                                                                              | -o Data                                                                          | read+                                                                                      |
|                                                                                       | read                              | SYSTEM.BROKER.DC.AUTH.+INQ                  | integrationServ-o erNDaamtae                                                                 |                                                                                  | read+                                                                                      |
| Replay                                                                                | execute                           | SYSTEM.BROKER.DC.AUTH.+SET                  | integrationServ-eerName                                                                      | IntegrationServerName<br>-o Data                                                 | execute+                                                                                   |

#### **File-based and LDAP-based permissions:**

When you create an integration server on an integration node for which either file-based or LDAP security has been enabled, you must explicitly set the permissions for the integration server and then restart the integration node for the changes to take effect. For more information, see "Configuring [authorization](#page-2534-1) for an integration node by modifying the [node.conf.yaml](#page-2534-1) file" on page 2523.

#### **Queue-based permissions:**

If the queue-based mode of administration security (*mq* mode) is enabled when you create an integration node, the queue SYSTEM.BROKER.AUTH is created. Read, write, and execute permissions are granted automatically to the user group mqbrkrs on this queue. The SYSTEM.BROKER.AUTH queue is created as a local queue, and is used to define which users are authorized to perform actions on the integration node and the integration node properties.

When you create an integration server on an integration node for which you have enabled queue-based security, the integration server authorization queue SYSTEM.BROKER.AUTH.*integrationServerName* is created, where *integrationServerName* is the name of the integration server. Read, write, and execute permissions are automatically granted to the user group mqbrkrs on this queue.

When you use the **mqsicreatebroker** command to create an integration node with an associated queue manager, the SYSTEM.BROKER.DC.AUTH queue is created automatically. If you create an integration node without specifying a queue manager, you can modify the integration node afterwards to specify a queue manager and enable administration security in mq mode; however, you must also create the SYSTEM.BROKER.DC.AUTH queue. For information about creating the system queues, see ["Creating](#page-110-0) the default system queues on an IBM MQ queue [manager"](#page-110-0) on page 99.

For more information about the creation of authorization queues, see ["Authorization](#page-2512-0) queues for queuebased [administration](#page-2512-0) security" on page 2501.

# <span id="page-2532-0"></span>*Permissions for connecting to a queue manager*

If you are using any IBM App Connect Enterprise functions that require access to IBM MQ, permissions are required for connecting to a queue manager, in addition to the specific permissions that are required for acting on integration nodes and resources.

If you are using any IBM App Connect Enterprise functions that require access to IBM MQ, you must set the required permissions that enable the connection to be made to the queue manager that is specified on the integration node.

The following topics summarize the IBM MQ permissions that are required to connect to the queue manager that is specified on the integration node:

- "Permissions for [administrators"](#page-2533-0) on page 2522
- ["Permissions](#page-2533-1) for users connecting to the integration node" on page 2522

When you have set the required permissions for connecting to the queue manager, you must also set the permissions that are required to enable users to work with the integration node and its resources. For more information about these permissions, see ["Permissions](#page-2529-0) for acting on integration nodes, integration servers, and [resources"](#page-2529-0) on page 2518. You can use either queue-based or file-based permissions, or LDAP authorization to authorize users to access resources; for information about how to select the authorization mode and set the permissions, see the following topics:

- "Configuring [administration](#page-2534-0) security to use file-based, queue-based, or LDAP authorization" on page [2523](#page-2534-0)
- "Setting file-based [permissions"](#page-2541-0) on page 2530
- "Setting [queue-based](#page-2544-0) permissions" on page 2533
- "Configuring [authorization](#page-2548-0) by using LDAP groups" on page 2537

#### <span id="page-2533-0"></span>*Permissions for administrators*

If you are using any IBM App Connect Enterprise functions that require access to IBM MQ, additional permissions are required by administrators.

# **About this task**

When you activate administration security with the authorization mode set to mq, the IBM MQ permissions for inquire, put, and set are granted for the group mqbrkrs for the queue SYSTEM.BROKER.AUTH. These permissions grant read, write, and execute authority on the integration node and its properties to all system user IDs that are members of mqbrkrs, where the system ID is provided by a local command or Toolkit, or corresponds to the configured role for a remote or web user.

If you want additional user IDs to have administrator authorization, either add those IDs to the group mqbrkrs, or add IBM MQ permissions for inquire, put, and set for those user IDs to this queue.

The following table summarizes the IBM MQ permissions that are required in order to connect to the queue manager that is specified on the integration node:

| Object           | Name                                                                                                       | Permissions        |
|------------------|------------------------------------------------------------------------------------------------------------|--------------------|
| Queue<br>manager | The<br>queue<br>manager<br>associated<br>with<br>the<br>integration<br>node;<br>for<br>example,<br>ACEQMGR | Connect<br>Inquire |

For information about the permissions that are required to enable users to act on IBM App Connect Enterprise resources, see ["Permissions](#page-2529-0) for acting on integration nodes, integration servers, and [resources"](#page-2529-0) on page 2518.

<span id="page-2533-1"></span>*Permissions for users connecting to the integration node*

If you are using any IBM App Connect Enterprise functions that require access to IBM MQ, additional permissions are required to enable users to connect to the integration node.

# **About this task**

If a user or application wants to connect to an integration node, you must grant them the appropriate permissions. All applications written to the IBM Integration API, and users of the IBM App Connect Enterprise Toolkit, require permissions based on their expected actions. The following table shows the IBM MQ permissions that are required in order to connect to the queue manager that is specified on the integration node:

| Object           | Name                                                                                                       | Permissions        |
|------------------|------------------------------------------------------------------------------------------------------------|--------------------|
| Queue<br>manager | The<br>queue<br>manager<br>associated<br>with<br>the<br>integration<br>node;<br>for<br>example,<br>ACEQMGR | Connect<br>Inquire |

**Notes:**

1. Users and applications can connect to the integration node without this level of authority, but are unable to request actions against the integration node, including viewing properties.

For information about the permissions that are required to enable users to act on IBM App Connect Enterprise resources, see ["Permissions](#page-2529-0) for acting on integration nodes, integration servers, and [resources"](#page-2529-0) on page 2518.

# <span id="page-2534-0"></span>*Configuring administration security to use file-based, queue-based, or LDAP authorization*

You can enable administration security for an integration node or integration server, either by using the **mqsichangeauthmode** command, or by setting the security properties in the node.conf.yaml or server.conf.yaml configuration file. If you enable administration security for an integration node, you can also choose which authorization mode (file-based, queue-based, or LDAP authorization) will be used for setting permissions. For independent integration servers (which are not managed by an integration node), you can specify file-based authorization, or LDAP authorization.

# **Before you begin**

Read the following topics:

- ["Administration](#page-2508-1) security overview" on page 2497
- "Authorizing users for [administration"](#page-2527-0) on page 2516

# **About this task**

You control access to an integration node (and the integration servers that it manages) by setting filebased, or queue-based permissions, or LDAP authorization. You can set file-based permissions either by using the **mqsichangefileauth** command, or by setting properties in the node.conf.yaml configuration file. You can set queue-based permissions by using IBM MQ authorization queues on the queue manager that is specified on the integration node. You can set LDAP authorization by setting properties in the node.conf.yaml configuration file.

You can control access to an independent integration server (which is not managed by an integration node) by using file-based permissions or LDAP authorization. You can set file-based permissions either by using the **mqsichangefileauth** command or by setting properties in the server.conf.yaml configuration file. You can set LDAP authorization by setting properties in the server.conf.yaml configuration file.

To configure authorization for an integration node or integration server, complete the steps in one of the following topics:

- "Configuring authorization for an integration node by modifying the [node.conf.yaml](#page-2534-1) file" on page 2523
- "Configuring authorization for an integration server by modifying the [server.conf.yaml](#page-2537-0) file" on page 2526
- "Configuring authorization by using the [mqsichangeauthmode](#page-2539-0) command" on page 2528
- "Configuring [authorization](#page-2548-0) by using LDAP groups" on page 2537

<span id="page-2534-1"></span>*Configuring authorization for an integration node by modifying the node.conf.yaml file* You can configure integration nodes (and the integration servers that they manage) to use either filebased authorization, queue-based authorization, or LDAP authorization, by setting the security properties in the node.conf.yaml configuration file.

# **Before you begin**

Read the following topics:

- ["Administration](#page-2508-1) security overview" on page 2497
- "Authorizing users for [administration"](#page-2527-0) on page 2516
- "Configuring [administration](#page-2534-0) security to use file-based, queue-based, or LDAP authorization" on page [2523](#page-2534-0)

Authorization to perform administrative tasks is determined by the permissions that are granted to the role to which the web user has been assigned. When using LDAP authorization, a web user's role is determined by mapping the LDAP groups that they belong to with a predefined role, as described in "Configuring [authorization](#page-2548-0) by using LDAP groups" on page 2537. You can then set file-based permissions for that role. For more information about controlling access by using file-based permissions, see ["Setting](#page-2541-0) file-based [permissions"](#page-2541-0) on page 2530. For information about controlling access by using queue-based permissions, see "Setting [queue-based](#page-2544-0) permissions" on page 2533.

When you enable administration security for an integration node, the default mode of authorization depends on whether a queue manager is specified on the integration node. If a queue manager has been specified, administration security for the integration node is based on IBM MQ queues by default (mq mode), and the required queues used for setting authorization are created automatically when the integration node is created. If you create an integration node without specifying an associated queue manager, file-based administration security is used by default (file mode).

For information about controlling access to an independent integration server, see ["Configuring](#page-2537-0) authorization for an integration server by modifying the [server.conf.yaml](#page-2537-0) file" on page 2526.

You configure authorization for an integration node (and its managed integration servers) by setting properties in the Security section of the integration node's node.conf.yaml file:

# Admin Security # Authentication # If basicAuth enabled, a maximum of authMaxAttempts authentication attempts are allowed for a client within period authAttemptsDuration # If authMaxAttempts is reached without success, the client is locked out for period authBlockedDuration #basicAuth: false # Clients web user name and password will be authenticated when set true webUserPasswordHashAlgorithm: PBKDF2-SHA-512 # Algorithm used to hash the password for webuser accounts. #authMaxAttempts: 5 # Max allowed authentication attempts #authAttemptsDuration: 300 # Authentication attempts period in seconds #authBlockedDuration: 300 # Authentication blocked period in seconds #sessionTimeout: 86400 # Set the timeout in seconds that REST API/Web UI sessions can be inactive before becoming invalid. Default is 86400 seconds (24 hours). #ldapUrl: ldap[s]://server[:port]/baseDN[?[uid\_attr][?[base|sub]]] # ldap authentication url #ldapBindDn: ldap::adminAuthentication # Resource alias or full bind dn #ldapBindPassword: ldap::adminAuthentication # Resource alias or bind password # Authorization #authorizationEnabled: false # Clients web user role will be authorized when set true #authorizationMode: 'file' # Set authorization mode. Choose 1 of : ldap, file or mq #ldapAuthorizeUrl: ldap[s]://server[:port]/baseDN[?[attr\_name][?[base|sub]][?filter\_expr]] # ldap authorization url #ldapCheckServerIdentity : true # Disables hostname verification of ldaps server when set to false Security: #dynamicUpdate: false # If true, changes to security settings will be picked up automatically by the Integration Node, after a few seconds. LdapAuthorizeAttributeToRoleMap: # When 'authorizationMode' is ldap, set the mapping from a matched LDAP authorization attribute, as # configured in 'ldapAuthorizeUrl' to the ACE web user role name # e.g. map the following LDAP group DNs to web user roles 'adminRole', 'viewRole' #'cn=admins,cn=group,ou=ace': 'adminRole' #'cn=monitors,cn=group,ou=ace': 'viewRole' Node: Permissions: # Set Admin Security Authorization file permissions for the Integration Node by web user role using 'read+:write+:execute+' , or 'all+' # '+' grants permission, '-' denies permission # e.g. define the following web user roles 'viewRole' and 'adminRole' #viewRole: 'read+:write-:execute-' #adminRole: 'all+' DataPermissions:

```
 # Set Admin Security Authorization file permissions for Record and Replay web user roles
 using 'read+:write+:execute+' , or 'all+'
 # '+' grants permission, '-' denies permission. Record and Replay roles also require 'read
+' permission to be defined for the
 # Integration Node in the Permissions section above.
 # e.g. define the following web user roles 'dataViewer', 'dataReplayer' and 'adminRole'
 #dataViewer: 'read+:write-:execute-'
 #dataReplayer: 'read+:write-:execute-'
 #adminRole: 'all+'
 Server:
 # Set Admin Security Authorization file permissions for each named Integration Server
 # e.g. define the following web user roles 'viewRole' and 'adminRole' for Integration Server
 'server01'
 #server01:
 #Permissions:
 #viewRole: 'read+:write-:execute-'
 #adminRole: 'all+'
 #DataPermissions:
 # Set Admin Security Authorization file permissions for Record and Replay web user role
 using 'read+:write+:execute+' , or 'all+'
 # '+' grants permission, '-' denies permission.
 # e.g. define the following web user roles 'dataViewer', 'dataReplayer' and 'adminRole'
 #dataViewer: 'read+:write-:execute-'
 #dataReplayer: 'read+:write-:execute+'
 #adminRole: 'all+'
```
You set permissions in the node.conf.yaml file for the integration node and for all the integration servers that it manages. When you have added or modified permissions, ensure that you restart the integration node for the changes to take effect.

# **Procedure**

Configure the authorization mode for an integration node by completing the following steps:

1. Open the node.conf.yaml configuration file for your integration node, by using a YAML editor.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor; however, you must ensure that you do not include any tab characters, because they are not valid in YAML and would cause your configuration to fail. If you are using a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

2. If administration security has not already been enabled, enable it now by setting the **authorizationEnabled** property in the Admin Security section of the node.conf.yaml file to true:

authorizationEnabled: true

3. Specify the authorization mode that you require, by setting the **authorizationMode** property to either file, mq, or ldap.

For example, to configure the integration node to use file-based authorization, set the following value:

authorizationMode: file

4. Assign permissions to the defined roles, by specifying a combination of read, write, and execute, or all, with + to grant permission, and - to deny permission; for example:

```
viewRole: 'read+:write-:execute-'
adminRole: 'all+'
```
where the viewRole has only read permission, and the adminRole has permission for all actions.

- 5. Save the modified node.conf.yaml file.
- 6. Restart the integration node for the changes to take effect, by using the command.

### **What to do next**

For information about specifying the authorization mode for an integration node by using the **mqsichangeauthmode** (instead of modifying the node.conf.yaml file), see "Configuring [authorization](#page-2539-0) by using the [mqsichangeauthmode](#page-2539-0) command" on page 2528. You can then set permissions as described in "Setting file-based [permissions"](#page-2541-0) on page 2530, "Setting [queue-based](#page-2545-0) permissions on Linux, AIX, and Windows [systems"](#page-2545-0) on page 2534or "Setting file-based [permissions"](#page-2541-0) on page 2530.

<span id="page-2537-0"></span>*Configuring authorization for an integration server by modifying the server.conf.yaml file* You can configure integration servers to use file-based authorization, or LDAP authorization, by setting the security properties in the server.conf.yaml configuration file.

# **Before you begin**

Read the following topics:

- ["Administration](#page-2508-1) security overview" on page 2497
- "Authorizing users for [administration"](#page-2527-0) on page 2516

# **About this task**

You can configure authorization for an independent integration server (which is not associated with an integration node) by setting file-based permissions, or LDAP authorization in the Security section of the integration server's server.conf.yaml configuration file:

```
# Admin Security
 # Authentication
 # If basicAuth enabled, a maximum of authMaxAttempts authentication attempts are allowed for
 a client within period authAttemptsDuration
 # If authMaxAttempts is reached without success, the client is locked out for period
 authBlockedDuration
 #basicAuth: false # Clients web user name
 and password will be authenticated when set true
 webUserPasswordHashAlgorithm: PBKDF2-SHA-512 # Algorithm used to hash
 the password for webuser accounts.
 #authMaxAttempts: 5 # Max allowed
 authentication attempts
 #authAttemptsDuration: 300 # Authentication attempts
 period in seconds
 #authBlockedDuration: 300 # Authentication blocked
 period in seconds
 #sessionTimeout: -1 # Client-side expiration
 time in seconds for REST API/Web UI sessions.
 # Negative values or zero
 signify that the session remain active
 # for the lifetime of the
 browser session. Defaults to -1. 
 #serverSessionTimeout: 86400 # Server-side expiration
 time in secods for REST API/Web UI sessions. Can
 # be specified
 independently of the client-side timeout, allowing sessions
 # to be invalidated on the
 server before they are expired by the client. This
 # useful in particular
 when the client-side session lifetime is set to that
 # of the browser session
 ('BROWSER_EXIT' special 
 #serverSessionTimeoutCheckInterval: 3600
 #ldapUrl: ldap[s]://server[:port]/baseDN[?[uid_attr][?[base|sub]]] # ldap authentication url
 #ldapBindDn: ldap::adminAuthentication # Resource alias or full
 bind dn
 #ldapBindPassword: ldap::adminAuthentication # Resource alias or bind
 password
 # Authorization
 #authorizationEnabled: false # Clients web user role will be authorized when set true
 #authorizationMode: 'file' # Set authorization mode. Choose 1 of : ldap, file
 #ldapAuthorizeUrl: ldap[s]://server[:port]/baseDN[?[attr_name][?[base|sub]][?filter_expr]] #
 ldap authorization search url
 #ldapCheckServerIdentity : true # Disables hostname verification of ldaps server when set to
 false
Security:
 LdapAuthorizeAttributeToRoleMap:
 # When 'authorizationMode' is ldap, set the mapping from a matched LDAP authorization
 attribute, as
 # configured in 'ldapAuthorizeUrl' to the ACE web user role name
 # e.g. map the following LDAP group DNs to web user roles 'adminRole', 'viewRole'
 #'cn=admins,cn=group,ou=ace': 'adminRole'
```

```
 #'cn=monitors,cn=group,ou=ace': 'viewRole'
 Permissions:
 # Set Admin Security Authorization file permissions by web user role using 'read+:write
+:execute+' , or 'all+'
 # '+' grants permission, '-' denies permission
 # e.g. define the following web user roles 'viewRole' and 'adminRole'
 #viewRole: 'read+:write-:execute-'
 #adminRole: 'all+'
 DataPermissions:
 # Set Admin Security Authorization file permissions for Record and Replay web user role
 using 'read+:write+:execute+' , or 'all+'
 # '+' grants permission, '-' denies permission. Record and Replay roles also require 'read
+' permission to be defined
 # in the Permissions section above.
 # e.g. define the following web user roles 'dataViewer', 'dataReplayer' and 'adminRole'
 #dataViewer: 'read+:write-:execute-'
 #dataReplayer: 'read+:write-:execute+'
 #adminRole: 'all+'
```
For information about controlling access to an integration node, see "Configuring [authorization](#page-2534-1) for an integration node by modifying the [node.conf.yaml](#page-2534-1) file" on page 2523.

# **Procedure**

Configure the authorization mode for an integration server by completing the following steps:

1. Open the server.conf.yaml configuration file for your integration server, by using a YAML editor.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor; however, you must ensure that you do not include any tab characters, because they are not valid in YAML and would cause your configuration to fail. If you are using a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

2. If administration security has not already been enabled, enable it now by setting the **authorizationEnabled** property in the server.conf.yaml file to true:

authorizationEnabled: true

3. Specify the authorization mode that you require, by setting the **authorizationMode** property to either file, or ldap.

For example, to configure the integration node to use file-based authorization, set the following value:

authorizationMode: file

4. Assign permissions to the defined roles, by specifying a combination of read, write, and execute, or all, with + to grant permission, and - to deny permission; for example:

viewRole: 'read+:write-:execute-' adminRole: 'all+'

where the viewOnly role has only read permission, and the admin role has permission for all actions.

- 5. Save the modified server.conf.yaml file.
- 6. Restart the integration server for the changes to take effect.

### **What to do next**

You can also configure authorization for an integration server by using the **mqsichangeauthmode** command, and then set permissions by using the **mqsichangefileauth** command. For more information, see "Configuring authorization by using the [mqsichangeauthmode](#page-2539-0) command" on page 2528 and "Setting file-based [permissions"](#page-2541-0) on page 2530.

<span id="page-2539-0"></span>*Configuring authorization by using the mqsichangeauthmode command* Use the **mqsichangeauthmode** command to enable administration security for an integration node or integration server.

# **Before you begin**

Read the following topics:

- ["Administration](#page-2508-1) security overview" on page 2497
- "Authorizing users for [administration"](#page-2527-0) on page 2516

# **About this task**

You can use the **mqsichangeauthmode** command to enable administration security for an integration node or integration server, and to configure the authorization mode to be used. If you are configuring administration security for an integration node, you can use the **mqsichangeauthmode** command to configure it to use either a file-based or queue-based mode of authorization. If you are configuring administration security for an independent integration server (which is not managed by an integration node), you can use the **mqsichangeauthmode** command to configure it to use file-based authorization only.

If you want to configure an integration node, or an independent integration server (which is not managed by an integration node) to use LDAP authorization, you can do this only by setting properties in the node.conf.yaml configuration file for the integration node or integration server. For more information, see "Configuring authorization for an integration node by modifying the [node.conf.yaml](#page-2534-1) file" on page 2523, and "Configuring authorization for an integration server by modifying the [server.conf.yaml](#page-2537-0) file" on page [2526](#page-2537-0).

# **Procedure**

- 1. Use the **mqsichangeauthmode** command to enable administration security:
	- a) Enable administration security by specifying either **-s active** to enable both authentication and authorization, or **-b active** to enable authentication only. For example:

**mqsichangeauthmode** -w *myIntegrationServerWorkpath* -b active

This example enables authentication on an independent integration server, whose work path is specified by the **-w** parameter.

- b) Optional: If you enable both authentication and authorization by setting **-s active**, you must also specify the required authorization mode by using the **-m** parameter:
	- For an integration node:
		- Specify **-m file** to use file-based permissions, which are set using the **mqsichangefileauth** command. If you create an integration node without specifying an associated queue manager, file-based administration security is used by default for the integration node.
		- Specify **-m mq** to use IBM MQ queues for setting permissions. You can use queue-based security only if you have installed IBM MQ and specified a queue manager on the integration node. If a queue manager is specified on the integration node, administration security is

queue-based by default, and the required queues used for setting authorization are created automatically when the integration node is created.

For example:

```
mqsichangeauthmode ACE11NODE -s active -m file
```
- For an integration server:
	- Specify **-m file** to use file-based permissions, which are set using the **mqsichangefileauth** command.

For more information, see command and command.

2. Restart the integration node for the changes to take effect.

# **What to do next**

If you want to check which security mode is currently in effect, you can either check the settings in the node.conf.yaml or server.conf.yaml configuration files, or you can run the command, as described in "Checking the [authorization](#page-2540-0) mode" on page 2529.

# <span id="page-2540-0"></span>*Checking the authorization mode*

Use the **mqsireportauthmode** command to display the authorization mode that is currently in effect for the integration node or integration server.

# **Before you begin**

Read the following topics:

- "Authorizing users for [administration"](#page-2527-0) on page 2516
- "Configuring [administration](#page-2534-0) security to use file-based, queue-based, or LDAP authorization" on page [2523](#page-2534-0)

# **About this task**

Administration authority can be controlled by using IBM MQ queues that are owned by a queue manager specified on the integration node, or by file-based permissions that are set using the **mqsichangefileauth** command, or by LDAP authorization that is set by editing the security properties in the node.conf.yaml or server.conf.yamlconfiguration file. You can use the **mqsireportauthmode** command to display the administration security status and authorization mode that are currently in effect for the integration node or server.

# **Procedure**

1. Run the **mqsireportauthmode** command to display the current administration security status and authorization mode.

For example, display the current settings for an integration node called ACE11NODE:

**mqsireportauthmode** ACE11NODE

Alternatively, display the current administration security settings for an independent integration server, whose work path is specified by the **-w** parameter:

**mqsireportauthmode** -w *myIntegrationServerWorkpath*

2. The output from the command shows whether administration security is active or inactive, and whether the current authorization mode is file (file-based), mq (queue-based), or ldap (LDAP authorization).

# <span id="page-2541-0"></span>*Setting file-based permissions*

Grant and revoke administration authority by configuring file-based permissions for working with an integration node and its resources or and integration server and its resources.

# **Before you begin**

Read the following topics:

- ["Administration](#page-2508-1) security overview" on page 2497
- "Authorizing users for [administration"](#page-2527-0) on page 2516
- "Configuring [administration](#page-2534-0) security to use file-based, queue-based, or LDAP authorization" on page [2523](#page-2534-0)

# **About this task**

You can grant and revoke administration authority for an integration node and its managed integration servers, or for an independent integration server, by configuring file-based permissions for specified roles. You can configure these permissions by using the command, or by setting properties in the node.conf.yaml file (for an integration node and its managed integration servers) or in the server.conf.yaml file (for an independent integration server).

You can use file-based permissions for authorization if the file-based or LDAP-based mode of administration security has been specified for the integration node or server. For LDAP authorization, you must associate a role with the LDAP groups to which the user belongs, and then set file-based permissions for that role. For more information, see "Configuring [authorization](#page-2548-0) by using LDAP groups" on page [2537](#page-2548-0).

To specify an authorization mode for an integration node (and its managed integration servers) or an independent integration server, you can either use the command or set the **authorizationEnabled** and **authorizationMode** properties in the node.conf.yaml or server.conf.yaml configuration file.

Three levels of authorization permissions are supported for IBM App Connect Enterprise administration security: read, write, and execute. You can assign permissions to a role by specifying the type of permission followed by a plus (+) to grant permissions, or a minus (-) to revoke permissions:

- *read+/-*
- *write+/-*
- *execute+/-*
- *all+/-*

These permissions can be applied to each role for the following types of objects:

- Integration node resources
- Integration server resources
- Data objects (record-replay and business transaction monitoring)

**Note:** If you grant permissions to a role at the integration node level, those permissions are not applied to the integration servers that are managed by the integration node; you must also set permissions explicitly for individual integration servers.

Set file-based permissions for your integration node or integration server by completing one of the following tasks:

- "Setting permissions in the node.conf.yaml configuration file or [server.conf.yaml](#page-2542-0) configuration file" on page [2531](#page-2542-0)
- "Setting permissions by using the [mqsichangefileauth](#page-2542-1) command" on page 2531

<span id="page-2542-0"></span>*Setting permissions in the node.conf.yaml configuration file or server.conf.yaml configuration file*

# **About this task**

You can configure authorization for an integration node (and its managed integration servers) or for an independent integration server, by setting permissions for roles in the Security section of the node.conf.yaml or server.conf.yaml configuration file.

You can define a role and grant or deny permissions to it, by specifying them in the appropriate .conf.yaml file. In the following example, the role called viewRole has been granted read permission only, and the role called adminRole has been granted permission for all actions.

```
Permissions:
 viewRole: 'read+:write-:execute-'
 adminRole: 'all+'
```
# **Procedure**

Configure the authorization mode for an integration node or server by completing the following steps:

1. Open the node.conf.yaml file (for an integration node and its managed integration servers) or the server.conf.yaml file (for an independent integration server), by using a YAML editor.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor; however, you must ensure that you do not include any tab characters, because they are not valid in YAML and would cause your configuration to fail. If you are using a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

2. If administration security has not already been enabled, activate authentication and authorization by setting the **basicAuth** and **authorizationEnabled** properties to true:

```
basicAuth: true
authorizationEnabled: true
```
3. Specify the file-based authorization mode, by setting the **authorizationMode** property to file:

authorizationMode: file

4. Define the role and set its permissions, by specifying a combination of read, write, and execute, or all, with + to grant permission, and - to deny permission; for example:

```
viewOnly: 'read+:write-:execute-'
aceAdmin: 'all+'
```
where the viewOnly role has only read permission, and the aceAdmin role has permission for all actions.

- 5. Save the modified file.
- 6. Restart the integration node or independent integration server, as appropriate, for the changes to take effect.

<span id="page-2542-1"></span>*Setting permissions by using the mqsichangefileauth command*

# **About this task**

You specify the permissions as a comma-separated list of values. A value can be specified for each permission (*read*, *write*, and *execute*) only once in the list of values. For example, you cannot specify *all-,read+* because it would be attempting to set the *read* permission twice (once explicitly, and once as part of *all*). If *all* is specified, it must be the only value. If you specify *all-*, all permission records in the registry are removed.

# **Procedure**

Follow these steps to set permissions for a role:

- 1. Ensure that administration security has been enabled for the integration node. For more information, see "Enabling [administration](#page-2515-1) security" on page 2504.
- 2. Use the **mqsichangefileauth** command to change the permissions that are assigned to a role. For example, the following command shows how to set permissions on an integration server that is associated with an integration node:

**mqsichangefileauth** ACE11NODE -r aceAdmins -e default -p read+,execute+

In this example, the role aceAdmins is granted execute and read permission on ACE11NODE.default (the default integration server on the ACE11NODE integration node). If this role did not previously exist, the write permission is disabled.

The following example shows how to set permissions on an independent integration server (which is not managed by an integration node):

**mqsichangefileauth** -w *server\_workpath* -r aceAdmins -e default -p read+,execute+

The **mqsichangefileauth** command saves the permissions to the node.conf.yaml or server.conf.yaml overrides file.

3. Restart the integration node or independent integration server for the changes to take effect.

# **What to do next**

For information about authentication, see ["Authenticating](#page-2518-0) users for administration" on page 2507.

#### *Checking file-based permissions*

Use the **mqsireportfileauth** command or YAML configuration files to view the file-based administration security permissions that are in effect for the specified integration node.

# **Before you begin**

Read the following topics:

- ["Administration](#page-2508-1) security overview" on page 2497
- "Authorizing users for [administration"](#page-2527-0) on page 2516
- "Configuring [administration](#page-2534-0) security to use file-based, queue-based, or LDAP authorization" on page [2523](#page-2534-0)

# **About this task**

You can display the file-based administration security permissions for the specified integration node by using the **mqsireportfileauth** command or you can view the properties in the node.conf.yaml file (for an integration node and its managed integration servers) or the server.conf.yaml file (for an independent integration server).

Three levels of authorization are supported for IBM App Connect Enterprise administration security: read, write, and execute. These permissions can be applied to the following types of objects for each role (system user):

- Integration node resources
- Integration server resources
- Data capture objects (record-replay)

# **Procedure**

1. Ensure that the user running the command is a member of the group mqbrkrs.

2. Use the **mqsireportfileauth** command to display the administration security permissions that have been set for a specified role on the integration node.

For example, display the permissions that are currently in effect for the role iibAdmins on the integration node IB10NODE:

**mqsireportfileauth** IB10NODE -r iibAdmins

The output from the command has a format similar to that shown in the following example:

BIP8931I: Role = 'iibAdmins', Resource = '', Permissions = 'read+,write+,execute+'

3. You can also use the **mqsireportfileauth** command to display all the administration security permissions that have been set for all roles on the integration node. Roles are reported only if they have positive permissions set; any roles that have no permissions set are not reported in the output of this command.

For example, display all roles for which permissions have been set on the integration node IB10NODE:

**mqsireportfileauth** IB10NODE -l

The output from the command has a format similar to that shown in the following example:

BIP8931I: Role = 'iibAdmins' Resource = '' Permissions = 'read+,write+,execute+' BIP8931I: Role = 'iibGuests' Resource = '' Permissions = 'read+,write-,execute-'

You can also display roles for which permissions have been set on a specified integration server in the integration node; for example:

**mqsireportfileauth** IB10NODE -e is01 -l

The output from the command has a format similar to that shown in the following example:

BIP8931I: Role = 'iibAdmins', Resource = 'is01', Permissions = 'read+,write+,execute+' BIP8931I: Role = 'iibGuests', Resource = 'is01', Permissions = 'read+,write-,execute-'

### <span id="page-2544-0"></span>*Setting queue-based permissions*

You can use IBM MQ queues to authorize users to complete specific tasks against an integration node and its resources.

#### **Before you begin**

- Ensure that IBM MQ is installed and that a queue manager is specified on the integration node.
- Read the following topics:
	- "Enabling [administration](#page-2515-1) security" on page 2504
	- "Authorizing users for [administration"](#page-2527-0) on page 2516

#### **About this task**

When you have enabled administration security and specified the queue-based (MQ) authorization mode, you can set the required permissions for users to act on the integration node and its resources. You set the permissions on the following authorization queues:

- SYSTEM.BROKER.AUTH
- SYSTEM.BROKER.AUTH.*EG* (where *EG* is the name of the integration server)
- SYSTEM.BROKER.DC.AUTH

The queue SYSTEM.BROKER.AUTH is created when you use the **mqsichangeauthmode** command to enable queue-based administration security (mq mode) on the integration node. When you create an integration server on an integration node for which you have enabled queue-based administration security, the integration server authorization queue SYSTEM.BROKER.AUTH.*EG* is created (if it did not already exist), where *EG* is the name of the integration server.

The SYSTEM.BROKER.DC.AUTH queue is created when you use the **mqsicreatebroker** command to create an integration node with an associated queue manager. For more information about these authorization queues, see "Authorization queues for queue-based [administration](#page-2512-0) security" on page 2501.

You can set permissions to individual principals (user IDs), to groups of users, or both, on all platforms:

- If you grant a group or a user ID permissions at the integration node level (on queue SYSTEM.BROKER.AUTH), it does not inherit permissions for integration servers. You must explicitly set permissions for individual integration servers, or for all integration servers.
- On Linux and UNIX, you can authorize both principals and groups. However, when authorizing a principal, IBM App Connect Enterprise additionally authorizes the primary group of that principal. If there are many users who belong to that primary group, they become authorized at the same time. Consider using groups instead of primary groups for authorization, because variants of UNIX use primary groups in different ways.
- If a user ID is a member of the IBM MQ security group mqm, it automatically has permissions to act on all IBM MQ objects.
- On Windows, if a user ID is a member of the security group Administrators, it automatically has permissions to act on all IBM MQ objects.

When you change permissions on a queue, the integration node accesses the updated values the next time that a request is processed. You do not have to stop and restart the integration node.

If you update user ID or group membership by using the operating system facilities on the platform on which the integration node queue manager is running, you must ensure that the queue manager is aware of these changes. Select the option **Refresh Authorization Service** in the IBM MQ Explorer to notify the queue manager of the updated status.

# **Procedure**

1. Ensure that administration security is enabled for the integration node and that the queue-based authorization mode has been set.

For information about how to enable administration security and set the authorization mode, see "Enabling [administration](#page-2515-1) security" on page 2504. For more information about changing the authorization mode, see "Configuring [administration](#page-2534-0) security to use file-based, queue-based, or LDAP [authorization"](#page-2534-0) on page 2523

- 2. Follow the steps in one of the following tasks, depending on your platform:
	- "Setting [queue-based](#page-2545-0) permissions on Linux, AIX, and Windows systems" on page 2534

<span id="page-2545-0"></span>*Setting queue-based permissions on Linux, AIX, and Windows systems* Use queue-based administration security to grant users permissions to complete specific tasks against an integration node or integration server running on Linux, AIX, or Windows.

# **Before you begin**

Use the command to activate administration security and to specify the queue-based mode of administration security for the integration node or integration server.

# **About this task**

For security reasons, it is important that permissions are set correctly. You can use IBM MQ commands to set up and manage your required security levels. Use the **setmqaut** command to set the required permissions, and the **dspmqaut** command to check which permissions have been set.

The following permissions are required for users to act on the integration node and its resources:

| Table<br>87.<br>Permissions<br>required<br>for<br>acting<br>on<br>an<br>integration<br>node |                                   |                    |                                                      |
|---------------------------------------------------------------------------------------------|-----------------------------------|--------------------|------------------------------------------------------|
| Action                                                                                      | Integration<br>node<br>permission | Queue              | IBM MQ<br>permission<br>(set on setmqaut<br>command) |
| View                                                                                        | read                              | SYSTEM.BROKER.AUTH | +INQ                                                 |
| Create                                                                                      | write                             | SYSTEM.BROKER.AUTH | +PUT                                                 |
| Delete                                                                                      | write                             | SYSTEM.BROKER.AUTH | +PUT                                                 |
| Modify                                                                                      | write                             | SYSTEM.BROKER.AUTH | +PUT                                                 |
| Start                                                                                       | execute                           | SYSTEM.BROKER.AUTH | +SET                                                 |
| Stop                                                                                        | execute                           | SYSTEM.BROKER.AUTH | +SET                                                 |

| Table<br>88.<br>Permissions<br>required<br>for<br>acting<br>on<br>an<br>integration<br>server |                                     |                       |                                                      |
|-----------------------------------------------------------------------------------------------|-------------------------------------|-----------------------|------------------------------------------------------|
| Action                                                                                        | Integration<br>server<br>permission | Queue                 | IBM MQ<br>permission<br>(set on setmqaut<br>command) |
| View                                                                                          | read                                | SYSTEM.BROKER.AUTH.EG | +INQ                                                 |
| Create                                                                                        | write                               | SYSTEM.BROKER.AUTH.EG | +PUT                                                 |
| Delete                                                                                        | write                               | SYSTEM.BROKER.AUTH.EG | +PUT                                                 |
| Modify                                                                                        | write                               | SYSTEM.BROKER.AUTH.EG | +PUT                                                 |
| Start                                                                                         | execute                             | SYSTEM.BROKER.AUTH.EG | +SET                                                 |
| Stop                                                                                          | execute                             | SYSTEM.BROKER.AUTH.EG | +SET                                                 |

| Table<br>89.<br>Permissions<br>required<br>for<br>acting<br>on<br>a<br>record<br>replay<br>and<br>business<br>transaction<br>monitoring<br>object |                                                              |                                              |                                                      |
|---------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|----------------------------------------------|------------------------------------------------------|
| Action                                                                                                                                            | Integration<br>node /<br>integration<br>server<br>permission | Queue                                        | IBM MQ<br>permission<br>(set on setmqaut<br>command) |
| View                                                                                                                                              | read                                                         | SYSTEM.BROKER.DC.AUTH                        | +INQ                                                 |
|                                                                                                                                                   | read                                                         | SYSTEM.BROKER.DC.AUTH.integrationServerN+INQ | ame                                                  |
| Replay                                                                                                                                            | execute                                                      | SYSTEM.BROKER.DC.AUTH.integrationServerN+SET | ame                                                  |

The **setmqaut** command grants and revokes permissions cumulatively. To avoid retaining unwanted permissions that have been set previously, set them explicitly on each **setmqaut** command by specifying -all to remove all existing permissions, followed by the permissions that you want to set.

The following command grants execute permission and retains any permissions that were already set:

**setmqaut** -m test -t queue -n SYSTEM.BROKER.AUTH -g group1 +set

The following command grants execute permission and does not retain any existing permissions:

**setmqaut** -m test -t queue -n SYSTEM.BROKER.AUTH -g group1 -all +set

You can also set multiple permissions at the same time. For example, the following command removes any existing permissions and then grants execute and write permissions:

**setmqaut** -m test -t queue -n SYSTEM.BROKER.AUTH -g group1 -all +set +put

Use the **dspmqaut** command after each **setmqaut** command, to check that the permissions have been set correctly.

For further information about the commands shown in the following examples, and for details of the parameters, see the IBM MQ product [documentation](https://www.ibm.com/support/knowledgecenter/SSFKSJ/com.ibm.mq.helphome.doc/product_welcome_wmq.htm) online.

#### **Examples**

All the examples shown here are for an integration node that is associated with the queue manager test.

Grant only execute permission to the integration node to the user IDs that are defined in the group group1:

**setmqaut** -m test -t queue -n SYSTEM.BROKER.AUTH -g group1 -all +set **dspmqaut** -m test -t queue -n SYSTEM.BROKER.AUTH -g group1

Grant only execute and write permission to the integration node to the user IDs that are defined in the group group2:

**setmqaut** -m test -t queue -n SYSTEM.BROKER.AUTH -g group2 -all +set +put **dspmqaut** -m test -t queue -n SYSTEM.BROKER.AUTH -g group2

Revoke execute permission from the user IDs that are defined in the group group2:

**setmqaut** -m test -t queue -n SYSTEM.BROKER.AUTH -g group2 -set **dspmqaut** -m test -t queue -n SYSTEM.BROKER.AUTH -g group2

Using a generic IBM MQ profile on a Linux system, grant only write permission for all integration servers for the user IDs that are defined in the group group3:

**setmqaut** -m test -t queue -n "SYSTEM.BROKER.AUTH.\*\*" -g group3 -all +put **dspmqaut** -m test -t queue -n "SYSTEM.BROKER.AUTH.\*\*" -g group3

**Note:** You enclose generic profile names in quotes on AIX and Linux systems. For more information see the IBM MQ product [documentation](https://www.ibm.com/support/knowledgecenter/SSFKSJ/com.ibm.mq.helphome.doc/product_welcome_wmq.htm) online and search for the "Using OAM generic profiles on UNIX systems and Windows" topic.

Using a generic IBM MQ revoke write permission on a Linux system for all integration servers for the user IDs that are defined in the group group3:

**setmqaut** -m test -t queue -n "SYSTEM.BROKER.AUTH.\*\*" -g group3 -all -put **dspmqaut** -m test -t queue -n "SYSTEM.BROKER.AUTH.\*\*" -g group3

Grant only read permission for a specific integration server called default for group group4:

**setmqaut** -m test -t queue -n SYSTEM.BROKER.AUTH.default -g group4 -all +inq **dspmqaut** -m test -t queue -n SYSTEM.BROKER.AUTH.default -g group4

Revoke execute and write permission for a specific integration server called default for group group5:

**setmqaut** -m test -t queue -n SYSTEM.BROKER.AUTH.default -g group5 -set -put **dspmqaut** -m test -t queue -n SYSTEM.BROKER.AUTH.default -g group5

Using a generic IBM MQ on a non-Linux system, dump all IBM MQ permissions for all integration servers:

**dmpmqaut** -m test -t queue -n SYSTEM.BROKER.AUTH.\*\*

# <span id="page-2548-0"></span>*Configuring authorization by using LDAP groups*

Authorize roles in App Connect Enterprise against a Lightweight Directory Access Protocol (LDAP) or Secure LDAP (LDAPS) server.

# **Before you begin**

Read the following topics:

- ["Administration](#page-2508-1) security overview" on page 2497
- "Authorizing users for [administration"](#page-2527-0) on page 2516
- "Configuring [administration](#page-2534-0) security to use file-based, queue-based, or LDAP authorization" on page [2523](#page-2534-0)

# **About this task**

You can grant and revoke administration authority for an integration node and for each of its managed integration servers. You can also grant and revoke administration authority for an independent integration server that is not managed by an integration node. You can do these tasks by configuring LDAP authorization for specified groups or attributes in LDAP to specified roles in App Connect Enterprise. You can configure the authorization by setting properties in the node.conf.yaml file for the integration node, or the server.conf.yaml file for the integration server.

LDAP authorization can be applied only to LDAP authenticated users. LDAP users must belong to one or more LDAP groups, or have one or more LDAP attributes that map to roles in App Connect Enterprise, with appropriate access to the admin REST API. Roles in App Connect Enterprise are granted read, write, or execute permissions for objects in integration nodes or independent integration servers (which are not managed by an integration node). For more information, see ["Role-based](#page-2514-0) security" on page 2503. LDAP users can belong to a single LDAP group that can be mapped to a single role in App Connect Enterprise, or multiple LDAP groups that can be mapped to multiple roles in App Connect Enterprise. An LDAP authenticated user's LDAP attributes can also be used to map to roles in App Connect Enterprise.

Configure LDAP authorization by completing the following steps.

# **Procedure**

- 1. LDAP authorization can be applied only to LDAP authenticated users. If LDAP authentication is not enabled, enable it now as described in "Enabling LDAP [authentication"](#page-2522-0) on page 2511.
- 2. Open the node.conf.yaml file for the integration node, or the server.conf.yaml file for the integration server by using a YAML editor.

If you are not able to access a YAML editor, you can edit the file by using a plain text editor. You must ensure that you do not include any tab characters. Tab characters are not valid in YAML and would cause your configuration to fail. If you are using a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

If you run commands that modify settings for an integration node, or an integration server that is managed by an integration node, the modified settings are saved in a .conf.yaml file. The .conf.yaml file is located in the overrides directory. For example, C:\ProgramData\IBM\MQSI \components\acev11node\overrides\node.conf.yaml for an integration node, and C: \ProgramData\IBM\MQSI\components\acev11node\servers\myNodeServer\overrides \server.conf.yaml for an integration server managed by an integration node. If a property is set in the integration node's base node.conf.yaml file, and also in the overrides directory (\overrides\node.conf.yaml), the property value that is set in the overrides directory is used. For more information, see "Configuring an integration node by modifying the [node.conf.yaml](#page-129-0) file" on [page](#page-129-0) 118.

If you have previously run commands that modify the independent integration server, those modified settings are saved in a .conf.yaml file in the overrides directory, for example, <work directory>/overrides/server.conf.yaml. If a property is set in the integration server's

server.conf.yaml file, and also in the overrides directory (/overrides/server.conf.yaml), the property value that is set in the overrides directory is used. For more information, see "Configuring an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172.

3. Enable authorization by setting the **authorizationEnabled** property value to true in the .yaml configuration file:

 # Authorization authorizationEnabled: true # Clients web user role will be authorized when set true

4. Set the **authorizationMode** property to 'ldap' in the .yaml configuration file:

authorizationMode: 'ldap' # Set authorization mode. Choose 1 of : ldap, file or mq

<span id="page-2549-0"></span>5. Optional: Create roles in App Connect Enterprise by configuring the .yaml configuration files.

The roles **viewRole** and **adminRole** are supplied by default in the .yaml configuration file. The node.conf.yaml and server.conf.yaml files allow free-form names for roles that are not predefined in App Connect Enterprise. In the following example, the roles **supportRole**, **manager**, **administrator** and **developer** are created.

```
Permissions: 
 # Set Admin Security Authorization file permissions by web user role using 'read+:write
+:execute+' , or 'all+'
 # '+' grants permission, '-' denies permission
 # e.g. define the following web user roles 'viewRole' and 'adminRole'
 viewRole: 'read+:write-:execute-'
 adminRole: 'all+'

 supportRole:'read+:write-:execute+' 
 manager: 'read+:write-:execute-' 
 administrator:'all+' 
 developer: 'read+:write-:execute+'
```
<span id="page-2549-1"></span>6. Set admin security authorization file permissions for roles in the .yaml configuration file, by specifying a combination of read, write, and execute, or all, with + to grant permission, and - to deny permission, for example:

```
Permissions: 
 # Set Admin Security Authorization file permissions by web user role using 'read+:write
+:execute+' , or 'all+'
 # '+' grants permission, '-' denies permission
 # e.g. define the following web user roles 'viewRole' and 'adminRole'
 viewRole: 'read+:write-:execute-'
 adminRole: 'all+'
```
In this example, users with the role viewRole are granted read permission only, and users with the role adminRole have permission for all actions.

This step is identical whether you are using LDAP authorization or file-based authorization. For more information, see "Setting file-based [permissions"](#page-2541-0) on page 2530.

<span id="page-2549-2"></span>7. Optional: Set admin security authorization file permissions for roles in the .yaml configuration file for each named integration server managed by an integration node. Specify a combination of read, write, and execute, or all, with + to grant permission, and - to deny permission, for example:

```
Server:
 # Set Admin Security Authorization file permissions for each named Integration Server
 #server01:
 #Permissions:
 viewRole: 'read+:write-:execute-'
 adminRole: 'all+'
 #server02:
 #Permissions:
 viewRole: 'read+:write-:execute+'
```
adminRole: 'all+'

In this example, users with the role adminRole have permission for all actions on server01 and server02. Users with the role viewRole are granted read permission only on server01, and read and execute permission on server02.

This step is identical whether you are using LDAP authorization or file-based authorization. For more information, see "Setting file-based [permissions"](#page-2541-0) on page 2530. By default, integration servers that are managed by an integration node inherit permissions from the integration node.

<span id="page-2550-0"></span>8. Optional: Map values of LDAP attributes on LDAP objects to names of roles in App Connect Enterprise by configuring the .yaml configuration file, as shown in the following example:

```
Security:
 LdapAuthorizeAttributeToRoleMap:
 'graham': 'adminRole' # (user mapped to role)
 'martin': 'viewRole' # (user mapped to role)
 'DB_ADMIN':'adminRole' # (field mapped to role)
 'NETWORK_ADMIN':'viewRole' # (field mapped to role)
 'o=AceViewersGroup,o=groups,ou=ace': 'viewRole' # (group mapped to role)
 'o=AceAdminsGroup,o=groups,ou=ace': 'viewRole' # (group mapped to role)
```
If you have existing LDAP attributes and existing roles in App Connect Enterprise with different names, you must map from one to the other. If LDAP objects have attribute names that do not match names of defined roles in App Connect Enterprise, access is denied. You do not need to map in the following cases:

- If values of LDAP group attributes match the names of roles in App Connect Enterprise.
- If you configure LDAP attribute values to match names of existing roles in App Connect Enterprise.
- If you create roles in App Connect Enterprise with names identical to values of LDAP attributes.

The node.conf.yaml and server.conf.yaml files allow free-form names for roles that are not predefined in App Connect Enterprise.

LDAP allows free-form names for values of attributes. The names of values of attributes are not predefined in LDAP.

#### **Note:**

In LDAP, roles in App Connect Enterprise are derived from LDAP group search attributes. For example, cn, dn, email, location.

Multiple group membership gives the user multiple roles in App Connect Enterprise. For example, AceAdmin, AceViewer, AceDeveloper. When a user tries to perform an action, all roles are tried until permission is granted.

Template syntax allows LDAP to use information about the authenticated user to search for groups. In the **ldapAuthorizeUrl** parameters in the .yaml configuration file, you can use {{dn}} to substitute the users distinguished name, and {{username}} to substitute the username.

```
#ldapAuthorizeUrl: ldap[s]://server[:port]/baseDN[?[attr_name][?[base|sub]][?filter_expr]] 
 # ldap authorization search url
```
#### **ldap:**

(Required) An LDAP URL begins with the protocol prefix "ldap." The protocol prefix "ldap" indicates an entry or entries accessible from the LDAP server that is running on the specified hostname at the specified port number.

#### **s:**

(Optional) Specifies whether SSL is used. Default is not to use SSL.

#### **server:**

(Required) The name or IP address of the LDAP server to contact. You must use the same server that you used for authentication.

#### **port:**

(Required) The port to connect to. Default is 389 (non-SSL). For LDAP servers with SSL enabled, the port is typically 636.

#### **baseDN**

(Required) The LDAP Distinguished Name. It identifies the base object of the LDAP search.

#### **attr\_name:**

(Optional) String used to indicate which attributes are returned from the entry. For example, uid, cn, or email address. Default is *uid*.

#### **base|sub:**

(Optional) Specifies the scope of the search to run in the specified LDAP server. The allowable scopes are "base" for a base object search, or "sub" for a subtree search. If base is defined, the authentication is faster because the DN of the user can be constructed from the *attr\_name*, and *baseDN* values. If *sub* is selected, a search must be run before the DN can be resolved. Default is *sub*.

#### **filter\_expr:**

(Optional) A valid LDAP filter expression that can use template syntax to substitute the details of the authenticated user; for example:

- {{dn}} is replaced with the user's distinguished name.
- {{username}} is replaced with the user's username attribute value.

Therefore, you can use filters like the following examples.

- (member={{dn}}) matches groups where the authenticated user's distinguished name is set as a *member* attribute value.
- (cn={{username}}) matches an entry where the authenticated user's username is set as the *cn* attribute value.

You now have options on how to configure LDAP authorization.

- Authorize a single LDAP group to have a role in App Connect Enterprise. See step "9" on page [2540.](#page-2551-0)
- Authorize multiple LDAP groups to have roles in App Connect Enterprise. See step "10" on page [2541.](#page-2552-0)
- <span id="page-2551-0"></span>• Authorize an LDAP authenticated user's LDAP attributes to have a role in App Connect Enterprise. See step "11" on page [2542](#page-2553-0).
	- 9. Optional: Authorize a single LDAP group to have a role in IBM App Connect Enterprise by setting values for **ldapAuthorizeUrl** in the .yaml configuration file.

Before you do this step, ensure that you set admin security authorization file permissions as required for roles in App Connect Enterprise. Also, ensure that you complete any required mapping of LDAP

attribute names to names of roles in App Connect Enterprise.See step "5" on page [2538,](#page-2549-0) step ["6" on](#page-2549-1) page [2538](#page-2549-1), step "7" on page [2538,](#page-2549-2) and step "8" on page [2539.](#page-2550-0)

In the following example, an LDAP authenticated user, graham , is a member of a single group in LDAP, which has the distinguished name (dn) cn=administrator,ou=groups,o=ace , as shown in the following LDAP configurations:

```
 ObjectClass: Person
 dn: cn=graham,ou=users,o=ace
 cn: graham
 ObjectClass: groupOfNames
 dn: cn=administrator,ou=groups,o=ace
 cn: administrator
 Member: cn=graham,ou=users,o=ace
 Member: cn=martin,ou=users,o=ace
```
To authorize the single LDAP group with distinguished name (dn)

cn=administrator,ou=groups,o=ace to have the role adminRole in IBM App Connect Enterprise, set the values for **ldapAuthorizeUrl** in the .yaml configuration file as shown in the following example:

- localhost is the server
- :10389 is the port
- o=groups,ou=ace is the baseDN (Distinguished name)
- ?cn is the attr\_name
- ?sub indicates that a subset of the LDAP tree structure is to be searched
- ?(member={{dn}}) is the filter\_expr

ldapAuthorizeUrl: 'ldap://localhost:10389/o=groups,ou=ace?cn?sub?(member={{dn}})' # ldap authorization search url'

When the LDAP-authenticated user graham attempts to complete an action on the integration node or integration server, a search confirms that the LDAP distinguished name (dn) cn=administrator,ou=groups,o=ace is authorized to have the role adminRole in App Connect Enterprise. The LDAP-authenticated user graham is a member of the LDAP group cn=administrator,ou=groups,o=ace, so permission to complete the action is granted.

For more information about the parameters in **ldapAuthorizeUrl**, see step "8" on page [2539.](#page-2550-0)

<span id="page-2552-0"></span>10. Optional: Authorize multiple LDAP groups to roles in App Connect Enterprise by setting values for **ldapAuthorizeUrl** in the .yaml configuration file.

Before you do this step, ensure that you set admin security authorization file permissions as required for roles in App Connect Enterprise. Also, ensure that you complete any required mapping of LDAP attribute names to names of roles in App Connect Enterprise. See step "5" on page [2538](#page-2549-0), step ["6" on](#page-2549-1) page [2538](#page-2549-1), step "7" on page [2538,](#page-2549-2) and step "8" on page [2539.](#page-2550-0)

In the following example, the LDAP-authenticated user, martin, is a member of two groups in LDAP, with the distinguished names (dn) cn=administrator,ou=groups,o=ace, and cn=viewer,ou=groups,o=ace, as shown in the following LDAP configurations:

```
 ObjectClass: Person
 dn: cn=martin,ou=users,o=ace
 cn: martin
 ObjectClass: groupOfNames
 dn: cn=administrator,ou=groups,o=ace
 cn: administrator
 Member: cn=graham,ou=users,o=ace
 Member: cn=martin,ou=users,o=ace
 ObjectClass: groupOfNames
 dn: cn=viewer,ou=groups,o=ace
```

```
 cn: viewer
 Member: cn=graham,ou=users,o=ace
 Member: cn=martin,ou=users,o=ace
```
To authorize the LDAP group with distinguished name (dn) cn=administrator,ou=groups,o=ace to have the role adminRole in App Connect Enterprise, and authorize the LDAP group with distinguished name (dn) cn=viewer,ou=groups,o=ace to have the role, viewRole in App Connect Enterprise, configure the .conf.yaml file with the values in the following example:

- localhost is the server
- :10389 is the port
- o=groups,ou=ace is the baseDN (Distinguished name)
- ?cn is the attr\_name
- ?sub indicates that a subset of the LDAP tree structure is to be searched
- ?(member={{dn}}) is the filter\_expr

ldapAuthorizeUrl: 'ldapAuthorizeUrl: 'ldap://localhost:10389/o=groups,ou=ace?cn?sub? (member={{dn}})' # ldap authorization search url'

When the LDAP-authenticated user martin attempts to complete an action on the integration node or integration server, a search confirms that the LDAP distinguished name (dn) cn=viewer,ou=groups,o=ace is authorized to have the role viewRole in App Connect Enterprise. The LDAP-authenticated user martin is a member of the LDAP group cn=viewer,ou=groups,o=ace. Therefore, the user martin is granted the permissions that are set for the role viewRole in the .yaml configuration file of the integration server or integration node. See step "6" on page [2538](#page-2549-1) and step "7" on page [2538](#page-2549-2). Each role is checked until permission is either granted or rejected. The LDAP-authenticated user martin is also a member of the LDAP group cn=administrator,ou=groups,o=ace. Therefore, the user martin is granted the permissions that are set for the role adminRole in the .yaml configuration file of the integration server or integration node.

For more information about the parameters in **ldapAuthorizeUrl**, see step "8" on page [2539.](#page-2550-0)

<span id="page-2553-0"></span>11. Optional: Authorize an authenticated user's LDAP attributes to have a role in App Connect Enterprise by setting values for **ldapAuthorizeUrl** in the .yaml configuration file.

Before you do this step, set admin security authorization file permissions as required for roles in App Connect Enterprise. Also, complete any required mapping of LDAP attribute names to names of roles in App Connect Enterprise.See step "5" on page [2538](#page-2549-0), step "6" on page [2538,](#page-2549-1) step "7" on [page](#page-2549-2) [2538,](#page-2549-2) and step "8" on page [2539.](#page-2550-0)

In the following example, the LDAP attribute job has the value administrator as shown in the following LDAP configuration:

```
 ObjectClass: Person
 dn: cn=graham,ou=users,o=ace
 cn: graham
```

```
 job:administrator
```
To authorize the LDAP attribute job with the value administrator to have the role adminRole in App Connect Enterprise, configure the .conf.yaml file with the values that are shown in the following example:

- localhost is the server
- :10389 is the port
- o=users,ou=ace is the baseDN (Distinguished name)
- ?job is the attr\_name
- ?sub indicates that a subset of the LDAP tree structure is to be searched
- cn={{username}} is the filter\_expr

```
ldapAuthorizeUrl: 'ldap://localhost:10389/o=users,ou=ace?job?sub?(cn={{username}}) # ldap
 authorization search url'
```
The LDAP-authenticated user graham attempts to complete an action on the integration node or integration server. A search confirms that the LDAP attribute name job, with the value administrator is authorized to have the role adminRole in App Connect Enterprise. The LDAP-authenticated user graham has an LDAP attribute job with the value, administrator, so permission to complete the action is granted.

For more information about the parameters in **ldapAuthorizeUrl**, see step "8" on page [2539.](#page-2550-0)

- 12. Save the modified file.
- 13. Restart the integration node or integration server for the changes to take effect.

#### **Example**

The following example shows a .conf.yaml file that is configured to enable LDAP authentication and LDAP authorization. It demonstrates the use of free-form names that are allowed by LDAP and App Connect Enterprise. In the section LdapAuthorizeAttributeToRoleMap, the LDAP group developers is mapped to the role supportRole in App Connect Enterprise. The section Permissions includes some further examples of roles that are defined in App Connect Enterprise. For example, the role manager is defined with read permission.

```
# Admin Security
 # Authentication
 basicAuth: true 
 ldapUrl: 'ldap://localhost:10389/ou=users,o=ace?cn?sub' 
 #ldapBindDn: ldap::adminAuthentication 
 #ldapBindPassword: ldap::adminAuthentication 
 # Authorization
 authorizationEnabled: true # Clients web user role will be authorized when set true
 authorizationMode: 'ldap' # Set authorization mode. Choose 1 of : ldap, file or mq 

 ldapAuthorizeUrl: 'ldap://localhost:10389/o=users,ou=ace?description?sub?(member={{dn}})' 
 #ldapAuthorizeUrl: 'ldap://localhost:10389/o=groups,ou=ace?employeeType?sub?(cn={{username}})'

Security:
 LdapAuthorizeAttributeToRoleMap:
 'graham': 'adminRole' # (user mapped to role)
 'martin': 'viewRole' # (user mapped to role)
 'DB_ADMIN':'adminRole' # (field mapped to role)
 'NETWORK_ADMIN':'viewRole' # (field mapped to role)
 'o=AceViewersGroup',o=groups,ou=ace': 'viewRole' # (group mapped to role)
 'o=AceAdminsGroup',o=groups,ou=ace': 'viewRole' # (group mapped to role)

 'administrators':'adminRole'
 'developers': 'supportRole'
 'managers': 'viewRole' 

 Permissions:
 # Set Admin Security Authorization file permissions by web user role using 'read+:write
+:execute+' , or 'all+'
 # '+' grants permission, '-' denies permission
```

```
 # e.g. define the following web user roles 'viewRole' and 'adminRole'
 viewRole: 'read+:write-:execute-'
 adminRole: 'all+'
 supportRole:'read+:write-:execute+' 
 #manager: 'read+:write-:execute-' 
 #administrator:'all+' 
 #developer: 'read+:write-:execute+' 
Server:
 # Set Admin Security Authorization file permissions for each named Integration Server
 #server01:
 #Permissions:
 viewRole: 'read+:write-:execute-'
 adminRole: 'all+'
 #server02:
 #Permissions:
 viewRole: 'read+:write-:execute+'
 adminRole: 'all+'
```
# <span id="page-2555-0"></span>*Controlling access to data and resources in the web user interface*

Integration administrators can control web users' access to data and integration node resources by assigning permissions to users based on their role.

# **Before you begin**

- Read the following topics:
	- web user interface
	- ["Role-based](#page-2514-0) security" on page 2503
- Ensure that the web user interface has been configured. For more information, see ["Configuring](#page-98-0) the IBM App Connect [Enterprise](#page-98-0) web user interface" on page 87.

# **About this task**

Integration administrators can restrict web users' access to data and integration node resources only if administration security is enabled. If administration security is not enabled, web users can interact with the web user interface without logging on, which means that they can access the web user interface as the 'default' user and have access to all data and integration node resources.

To perform any administrative task from the web user interface when administration security is enabled, you must have permission to view properties on the integration node. For a full list administrative tasks and the permissions required, see Tasks and authorizations for administration security.

With administration security enabled, REST users can view only the URIs for which they are authorized. If administration security is disabled, all REST requests are unrestricted.

**Note:** When queue-based security is enabled, a check is made on all SYSTEM.BROKER.AUTH queues to establish the permissions that the user has. As a result of this check, AMQ8077 messages might be seen.

As an integration administrator, you can set permissions to restrict users' access based on the tasks that they are required to perform. Some example tasks and their associated permissions are shown in the following table:

| Example<br>access<br>and<br>actions                                                                                                                                                                                       | IBM MQ<br>queue-based<br>permissions<br>(set<br>on<br>the<br>setmqaut<br>command)                                            | File-based<br>permissions<br>(set<br>on<br>the<br>mqsichangefileauth<br>command)                                                      |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| Allow<br>data<br>technicians<br>to<br>view<br>record<br>and<br>replay<br>data<br>stores<br>under Data<br>tab<br>of<br>the<br>integration<br>node<br>or<br>integration<br>server<br>in<br>the<br>web<br>user<br>interface. | •<br>+inq<br>permission<br>on<br>SYSTEM.BROKER.DC.AUTH<br>queue<br>•<br>+inq<br>permission<br>on<br>SYSTEM.BROKER.AUTH queue | •<br>read+<br>permission<br>on<br>the<br>integration node<br>•<br>read+<br>permission<br>on<br>the<br>Integration Node Data<br>object |

| Example<br>access<br>and<br>actions                                                                                                                                            | IBM MQ<br>queue-based<br>permissions<br>(set<br>on<br>the<br>setmqaut<br>command)                                                                                                                                                                                                                                                                         | File-based<br>permissions<br>(set<br>on<br>the<br>mqsichangefileauth<br>command)                                                                                                                                                                                                  |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Allow<br>web<br>users<br>to<br>view<br>and<br>download<br>recorded<br>messages<br>in<br>an<br>integration<br>server's<br>record<br>and<br>replay<br>store.                     | •<br>+inq<br>permission<br>on<br>SYSTEM.BROKER.DC.AUTH<br>queue<br>•<br>+inq<br>permission<br>on<br>SYSTEM.BROKER.DC.AUTH.integrationServerName<br>queue<br>•<br>+inq<br>permission<br>on<br>SYSTEM.BROKER.AUTH queue                                                                                                                                     | •<br>read+<br>permission<br>on<br>the<br>integration node<br>•<br>read+<br>permission<br>on<br>the<br>Integration Node Data<br>object<br>•<br>read+<br>permission<br>on<br>the<br>Integration Server Data<br>object                                                               |
| Allow<br>web<br>users<br>to<br>view,<br>download<br>and<br>replay<br>recorded<br>messages<br>in<br>an<br>integration<br>server's<br>record<br>and<br>replay<br>data<br>store.  | •<br>+inq<br>permissions<br>on<br>SYSTEM.BROKER.AUTH queue<br>•<br>+inq<br>permission<br>on<br>the<br>SYSTEM.BROKER.DC.AUTH<br>queue<br>•<br>+inq + set<br>permission<br>on<br>SYSTEM.BROKER.DC.AUTH.integrationServerName<br>queue                                                                                                                       | •<br>read+<br>permission<br>on<br>the<br>integration node<br>•<br>read+<br>permission<br>on<br>the<br>Integration Node Data<br>object<br>•<br>read+, execute+<br>permission<br>on the Integration Server<br>Data object                                                           |
| Allow<br>REST<br>users<br>to<br>request<br>information<br>about<br>messages<br>recorded<br>under<br>an<br>integration<br>server's<br>record<br>and<br>replay<br>data<br>store. | •<br>+inq<br>permission<br>on<br>SYSTEM.BROKER.DC.AUTH.integrationServerName<br>queue                                                                                                                                                                                                                                                                     | read+<br>permission<br>on<br>the<br>Integration Server Data<br>object                                                                                                                                                                                                             |
| Allow<br>REST<br>users<br>to<br>view<br>and<br>replay<br>messages.                                                                                                             | •<br>+inq<br>permission<br>on<br>SYSTEM.BROKER.DC.AUTH.integrationServerName<br>queue<br>to<br>view<br>•<br>+ set<br>permission<br>on<br>SYSTEM.BROKER.DC.AUTH.integrationServerName<br>queue<br>to<br>replay                                                                                                                                             | •<br>read+<br>permission<br>on<br>the<br>Integration Server Data<br>object<br>to<br>view.<br>•<br>execute+<br>permission<br>on<br>the<br>Integration Server Data<br>object<br>to<br>replay.                                                                                       |
| Allow<br>web<br>users<br>to<br>view<br>business<br>transactions<br>on<br>the<br>Business<br>Transactions<br>Monitor<br>tab                                                     | •<br>+inq<br>permission<br>on<br>SYSTEM.BROKER.AUTH queue<br>•<br>+inq<br>permission<br>on<br>SYSTEM.BROKER.AUTH.integrationServerName<br>queue,<br>where<br>integrationServerName is<br>the<br>integration<br>server<br>that<br>hosts<br>the<br>business<br>transaction<br>definition<br>•<br>+inq<br>permission<br>on<br>SYSTEM.BROKER.DC.AUTH<br>queue | •<br>read+<br>permission<br>on<br>the<br>integration<br>node<br>•<br>read+<br>permission<br>on<br>the<br>integration<br>server<br>that<br>hosts<br>the<br>business<br>transaction<br>definition<br>•<br>read+<br>permission<br>on<br>the<br>integration<br>node<br>data<br>object |

| Example<br>access<br>and<br>actions                                                                                                                                                                                            | IBM MQ<br>queue-based<br>permissions<br>(set<br>on<br>the<br>setmqaut<br>command)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | File-based<br>permissions<br>(set<br>on<br>the<br>mqsichangefileauth<br>command)                                                                                                                                                                                                                                                                                                                                                                                                                                      |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Allow<br>web<br>users<br>to<br>view<br>business<br>transaction<br>definitions<br>on<br>the<br>Business<br>Transactions<br>Configure<br>tab                                                                                     | •<br>+inq<br>permission<br>on<br>SYSTEM.BROKER.AUTH queue<br>•<br>permission<br>on<br>+inq<br>SYSTEM.BROKER.AUTH.integrationServerName<br>queue,<br>where<br>integrationServerName is<br>the<br>integration<br>server<br>that<br>hosts<br>the<br>business<br>transaction<br>definition<br>•<br>+inq<br>permission<br>on<br>SYSTEM.BROKER.DC.AUTH<br>queue                                                                                                                                                                                                                                                                                                                                   | •<br>read+<br>permission<br>on<br>the<br>integration<br>node<br>•<br>permission<br>on<br>the<br>read+<br>integration<br>server<br>that<br>hosts<br>the<br>business<br>transaction<br>definition<br>•<br>read+<br>permission<br>on<br>the<br>integration<br>node<br>data<br>object                                                                                                                                                                                                                                     |
| Allow<br>web<br>users<br>to<br>start<br>and<br>stop<br>recording<br>for<br>a<br>business<br>transaction<br>definition<br>on<br>the<br>Business<br>Transactions<br>Configure<br>tab.                                            | •<br>+inq<br>permission<br>on<br>SYSTEM.BROKER.AUTH queue<br>•<br>permission<br>on<br>+inq +set<br>SYSTEM.BROKER.AUTH.integrationServerName<br>queue,<br>where<br>integrationServerName is<br>the<br>integration<br>server<br>that<br>hosts<br>the<br>business<br>transaction<br>definition<br>•<br>+inq<br>permission<br>on<br>SYSTEM.BROKER.DC.AUTH<br>queue                                                                                                                                                                                                                                                                                                                              | •<br>read+<br>permission<br>on<br>the<br>integration<br>node<br>•<br>permission<br>read+ execute+<br>on<br>the<br>integration<br>server<br>that<br>hosts<br>the<br>business<br>transaction<br>definition<br>•<br>read+<br>permission<br>on<br>the<br>integration<br>node<br>data<br>object                                                                                                                                                                                                                            |
| Allow<br>web<br>users<br>to<br>create<br>or<br>update<br>a<br>business<br>transaction<br>definition<br>or<br>a<br>business<br>transaction<br>policy<br>on<br>the<br>Business<br>Transaction<br>Monitoring<br>Configure<br>tab. | •<br>+inq<br>permission<br>on<br>SYSTEM.BROKER.AUTH queue<br>•<br>permission<br>on<br>+inq +put<br>SYSTEM.BROKER.AUTH.integrationServerName<br>queue,<br>where<br>integrationServerName is the<br>integration<br>server<br>where<br>the<br>business<br>transaction<br>definition<br>is being defined<br>•<br>+inq<br>permission<br>on<br>SYSTEM.BROKER.AUTH.integrationServerName<br>queue,<br>where<br>integrationServerName is the<br>integration<br>server<br>from<br>which<br>you<br>want<br>to<br>select<br>business<br>monitoring<br>events<br>to<br>include<br>in<br>the<br>business<br>transaction<br>definition<br>•<br>+inq<br>permission<br>on<br>SYSTEM.BROKER.DC.AUTH<br>queue | •<br>read+<br>permission<br>on<br>the<br>integration<br>node<br>•<br>permission<br>on<br>read+ write+<br>the<br>integration<br>server<br>where<br>the<br>business<br>transaction<br>definition is defined<br>•<br>read+ permission<br>on<br>the<br>integration<br>server<br>from<br>which<br>you<br>want<br>to<br>select<br>business<br>monitoring<br>events<br>to<br>include<br>in<br>the<br>business<br>transaction<br>definition<br>•<br>read+<br>permission<br>on<br>the<br>integration<br>node<br>data<br>object |

| Example<br>access<br>and<br>actions                                                             | IBM MQ<br>queue-based<br>permissions<br>(set<br>on<br>the<br>setmqaut<br>command)                                                                                                                                                 | File-based<br>permissions<br>(set<br>on<br>the<br>mqsichangefileauth<br>command)                                                                                                                                            |
|-------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Allow<br>web<br>users<br>to<br>delete<br>a<br>stopped<br>business<br>transaction<br>definition. | •<br>+inq<br>permission<br>on<br>SYSTEM.BROKER.AUTH queue                                                                                                                                                                         | •<br>read+<br>permission<br>on<br>the<br>integration<br>node                                                                                                                                                                |
|                                                                                                 | •<br>permission<br>on<br>+inq +put<br>SYSTEM.BROKER.AUTH.integrationServerName<br>queue,<br>where<br>integrationServerName is the<br>integration<br>server<br>where<br>the<br>business<br>transaction<br>definition<br>is defined | •<br>permission<br>on<br>read+ write+<br>the<br>integration<br>server<br>where<br>the<br>business<br>transaction<br>definition is defined<br>•<br>read+<br>permission<br>on<br>the<br>integration<br>node<br>data<br>object |
|                                                                                                 | •<br>+inq<br>permission<br>on<br>SYSTEM.BROKER.DC.AUTH<br>queue                                                                                                                                                                   |                                                                                                                                                                                                                             |

Integration administrators can also allow web users to start and stop integration servers, applications, and message flows from the web user interface, by granting permissions to the roles with which the web users are associated.

For more information about role-based access, see ["Role-based](#page-2514-0) security" on page 2503 and ["Managing](#page-2521-0) web user [accounts"](#page-2521-0) on page 2510.

# **Procedure**

1. Enable administration security and configure the integration node to use either file-based or queuebased authorization.

For more information, see "Enabling [administration](#page-2515-1) security" on page 2504.

- 2. Define the roles and their associated permissions. You can assign permissions to each role that you have identified; for example, you might decide that your web users can be categorized into two main roles: web administrators and web users. Define a role for each of these groups of users (for example, iibUsers and iibAdmins) with permissions that allow them to perform the required tasks, such as viewing or modifying resources:
	- If the integration node is configured to use file-based authorization (**file** mode), you define the roles and associated permissions on the integration node, by using the **mqsichangefileauth** command. For information about setting permissions for file-based authorization, see ["Setting](#page-2541-0) filebased [permissions"](#page-2541-0) on page 2530.
	- If the integration node is configured to use queue-based authorization (**mq** mode), you must create a system user ID on the operating system for each role that you have identified. You must then assign permissions to the system user ID, which is then used as a role. For information about setting permissions for queue-based authorization, see "Setting [queue-based](#page-2544-0) permissions" on page [2533.](#page-2544-0)
	- If the integration node is configured to use LDAP authorization, you define the roles and associated permissions on the integration node, by setting properties in the node.conf.yaml for the integration node. For information about setting permissions for LDAP authorization, see "Configuring [authorization](#page-2548-0) by using LDAP groups" on page 2537.

For more information about setting the appropriate permissions, see ["Authorizing](#page-2527-0) users for [administration"](#page-2527-0) on page 2516.

3. Use the **mqsiwebuseradmin** command to create your web user accounts and assign them to the appropriate roles.

For more information, see command. For more information about roles, see ["Role-based](#page-2514-0) security" on page [2503](#page-2514-0).

# <span id="page-2559-0"></span>**Configuring HTTP basic authentication for an integration node or server**

You configure HTTP basic authentication for your IBM App Connect Enterprise integration node or server by modifying properties in a node.conf.yaml or server.conf.yaml configuration file. .

# **Before you begin**

• Start an instance of the IBM App Connect Enterprise command console. You can use the console to create a username and password by issuing the **mqsiwebuseradmin** command.

# **Procedure**

1. Use a YAML editor to open the .yaml configuration file for your integration node or server.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor; however, you must ensure that you do not include any tab characters, which are not accepted in YAML and would cause your configuration to fail. If choose to use a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

For more information about working with YAML, see [http://www.yaml.org/start.html.](http://www.yaml.org/start.html)

2. Uncomment the following line in the .yaml file:

#basicAuth: true # Clients require a web username and password

3. Save the .yaml file.

The properties that you set in the .yaml file take effect when the integration node or server is started. If you modify these properties again, you must also restart the integration node or server.

4. In the IBM App Connect Enterprise command console, create a username and password by issuing the **mqsiwebuseradmin** command.

For example:

**mqsiwebuseradmin** -w c:\workdir\ACEServ1 -u admin -a password -c

You can create multiple users; the permissions are identical for all users.

5. Restart the integration node or server for the changes to take effect.

# **What to do next**

When you manage your integration node or server, or the resources that are deployed to it, by using either the IBM App Connect Enterprise Toolkit or web user interface, you are prompted to enter the username and password that you have created in this task in addition to the host name and port number of the integration node or server. When you use the IBM App Connect Enterprise Toolkit to create a connection to the integration node or server, you can optionally save the password to the Eclipse Secure Storage by selecting the **Save Password** check box in the Create connection wizard.

# <span id="page-2559-1"></span>**Configuring SSL or TLS for an integration node or server**

You configure SSL or TLS for your IBM App Connect Enterprise integration node or server by modifying properties in a .yaml configuration file. You also use the **mqsisetdbparms** command to set a password.

# **Before you begin**

• Start an instance of the IBM App Connect Enterprise command console. You can use the console to create a username and password by issuing the **mqsisetdbparms** command.

1. Use a YAML editor to open the .yaml configuration file for your integration node or server.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor; however, you must ensure that you do not include any tab characters, which are not accepted in YAML and would cause your configuration to fail. If choose to use a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

For more information about working with YAML, see [http://www.yaml.org/start.html.](http://www.yaml.org/start.html)

2. Uncomment the following lines in the .yaml file:

```
#sslCertificate: '/path/to/serverPKCS.p12' ...
#sslPassword: 'adminRestApi::sslpwd' ...
```
Where adminRestApi::sslpwd is the default resource name to be specified on the **mqsisetdbparms** command.

You can specify values inside or without single quotes [2](#page-2560-0) . Also note the comments in the .yaml file about values to specify for the type of server certificate that you want to use.

3. In the line that starts SslCertificate, specify the file path to the server certificate on your system. For example, to use a p12 certificate:

sslCertificate: '/Work/ACEv11/certificates/ssl/key.p12' # See comment below

4. To use a pem certificate, in the line that starts SslPassword specify the file path to the pem file. For example:

```
sslPassword: '/Work/ACEv11/certificates/ssl/cakey.pem' # See comment below
```
5. Save the .yaml file.

The properties that you set in the .yaml file take effect when the integration node or server is started. If you modify these properties again, you must also restart the integration node or server.

- 6. To use a p12/pfx certificate, run the **mqsisetdbparms** command to specify the password for your server certificate.
	- Ensure that you specify the resource name on the **-n** parameter as adminRestApi::sslpwd to match the sslPassword value in the .yaml file.
	- The -u (username) value is ignored.

For example:

**mqsisetdbparms** -w c:\workdir\ACEServ1 -n adminRestApi::sslpwd -u dummy -p password

7. Restart the integration node or server for the changes to take effect.

#### **What to do next**

When you use the IBM App Connect Enterprise Toolkit to create a connection to the integration node or server, ensure that you select the **Use HTTPS** check box in the Create connection wizard.

# **Disabling administration security**

Disable administration security to remove control over an integration node and its resources.

# **About this task**

You can disable administration security for an integration node by updating the **authorizationEnabled** property in the node.conf.yaml configuration file.

<span id="page-2560-0"></span><sup>2</sup> To be more explicit about the string values, you should put the values inside quotes.

1. Open the node.conf.yaml configuration file for your integration node, by using a YAML editor.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor; however, you must ensure that you do not include any tab characters, which are invalid characters in YAML and will cause your integration node configuration to fail. If you are using a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

2. In the node.conf.yaml file, set the **authorizationEnabled** property to false:

For example:

authorizationEnabled: false

- 3. Save the modified node.conf.yaml file.
- 4. Restart the integration node by using the web user interface or the command.

# **Results**

When this command completes, all users are able to complete tasks against the integration node. They can also complete all tasks against all integration servers that have been defined, and that are defined in the future, on this integration node.

# <span id="page-2561-0"></span>**Message flow security**

Control access to individual messages in a message flow, using the identity of the messages.

The following topics introduce the concepts that you need to understand before you can configure message flow security, and they explain the steps involved in setting up security for your message flows:

- "Message flow security [overview"](#page-2561-1) on page 2550
- "Setting up message flow [security"](#page-2594-0) on page 2583

# <span id="page-2561-1"></span>**Message flow security overview**

IBM App Connect Enterprise provides a security manager to control access to individual messages in a message flow, by using the identity of the message.

You can configure an integration server for processing end-to-end an identity that is carried in a message through a message flow by using a security profile. By creating a security profile, you can configure security for a message flow to control access based on the identity that is associated with the message and provide a security mechanism that is independent of both the transport type and message format.

Only a subset of the connectors available in IBM App Connect Enterprise use security profiles to control and vary the identity that is used when the connector interacts with an external system. For other connectors, a fixed identity can be specified, which is used to authorize access to the external system. For those connectors, the integration server has its own repository of identities, which can be updated by using the **mqsivault** and **mqsicredentials** commands.

If you do not enable message flow security, the default security facilities that are in IBM App Connect Enterprise are based on the security facilities that are provided by the transport mechanism. In this case, the integration server processes all messages that are delivered to it, using the integration server service identity as a proxy identity for all message instances. Any identity that is present in the incoming message is ignored.

The security functions that are associated with a message flow are controlled by using ["Security](#page-2563-0) profiles" on page [2552,](#page-2563-0) which are created by the App Connect Enterprise administrator and accessed by the security manager at runtime.

The security manager enables the integration server to:

• Extract the identity from an inbound message

- Authenticate the identity, by using either an external security provider (such as LDAP) or a locally stored identity in the integration server vault
- Map the identity to an alternative identity, by using an external security provider
- Check that either the alternative identity or the original identity is authorized to access the message flow, by using an external security provider
- Propagate either the alternative identity or the original identity with an outbound message.

The following external security providers (also known as Policy Decision Points or PDPs) are supported:

- Tivoli Federated Identity Manager (TFIM) V6.1 for authentication, mapping, and authorization
- WS-Trust V1.3 compliant Security Token Service (including TFIM V6.2) for authentication, mapping, and authorization
- Lightweight Directory Access Protocol (LDAP) for authentication and authorization
- Windows Domain Controllers for authentication
- Kerberos KDCs for authentication

As an alternative to using an external security provider to authenticate an identity, you can use an identity stored locally in the integration server vault. For more information, see ["Authenticating](#page-2608-0) incoming requests by using [credentials](#page-2608-0) stored in the vault" on page 2597.

You can invoke message flow security by configuring either a security enabled input node or a SecurityPEP node. You can use the SecurityPEP node to invoke the message flow security manager at any point in the message flow between an input node and an output (or request) node.

For an overview of the sequence of events that occur when the message flow security manager is invoked by using either a security enabled input node or a SecurityPEP node, see the following topics:

- ["Invoking](#page-2576-0) message flow security using a security enabled input node" on page 2565
- "Invoking message flow security using a [SecurityPEP](#page-2580-0) node" on page 2569

The input nodes that support message flow security are:

- MQInput
- HTTPInput
- SOAPInput

The support for treating security exceptions as normal exceptions is provided by only the MQInput and HTTPInput nodes; it is not available in the SOAPInput node.

The output nodes that support identity propagation are:

- CICSRequest
- HTTPRequest
- HTTPAsyncRequest
- IMSRequest
- MQOutput
- MQReply
- RESTRequest
- RESTAsyncRequest
- SAPRequest
- SiebelRequest
- SOAPRequest
- SOAPAsyncRequest
- SOAPReply
- SecurityPEP

If the message flow is a web service that is implemented by using the "SOAP [nodes"](#page-822-1) on page 811, the identity can be taken from the ["WS-Security"](#page-2661-0) on page 2650 header tokens that are defined through appropriate ["Policy](#page-2673-0) sets" on page 2662 and bindings.

To improve performance, the security manager uses a security cache. Entries are created in the security cache when a message flow with a security profile performs authentication, mapping, or authorization. The entries are valid for the length of time that is specified by the cacheTimeout property of the securitycache component after which the entries are marked as expired. When an entry is marked as expired, it must be reauthenticated, mapped, or reauthorized with the security provider before it can be reused, and its expiry time is reset. For information about specifying a value for the cacheTimeout property, see ["Configuring](#page-2590-0) the security cache" on page 2579. You can use the **mqsireloadsecurity** command to force the immediate expiry of some or all of the entries in the security cache.

For a SOAPRequest and SOAPAsyncRequest node, an appropriate policy set and bindings can be defined to specify how the token is placed in the WS-Security header (rather than the underlying transport headers). For more information, see ["Policy](#page-2673-0) sets" on page 2662.

The following topics in this section provide more detailed information about message flow security:

- ["Identity"](#page-2565-0) on page 2554
- ["Security](#page-2563-0) profiles" on page 2552
- ["Authentication](#page-2572-0) and validation" on page 2561
- ["Authorization"](#page-2573-0) on page 2562
- "Identity [mapping"](#page-2575-0) on page 2564
- "Identity and security token [propagation"](#page-2591-0) on page 2580
- "Security identities for the integration server [connecting](#page-2593-0) to external systems" on page 2582
- ["Invoking](#page-2576-0) message flow security using a security enabled input node" on page 2565
- "Invoking message flow security using a [SecurityPEP](#page-2580-0) node" on page 2569
- ["Authentication,](#page-2585-0) mapping, and authorization with TFIM V6.2 and TAM" on page 2574
- ["Authentication,](#page-2583-0) mapping, and authorization with TFIM V6.1 and TAM" on page 2572
- ["Configuring](#page-2590-0) the security cache" on page 2579
- "Security exception [processing"](#page-2593-1) on page 2582

# <span id="page-2563-0"></span>**Security profiles**

A security profile defines the security operations that are to be performed in a message flow at SecurityPEP nodes and security enabled input and output nodes.

Security profiles are configured by the integration administrator before deploying a message flow, and are accessed by the security manager at run time.

A security profile allows an integration administrator to specify whether authentication, authorization, mapping, and propagation are to be performed on the identity or security tokens associated with messages in the message flow. You can create a security profile for use with an external security provider (also known as a Policy Decision Point or PDP) to provide security enforcement and mapping. IBM Tivoli Federated Identity Manager (TFIM) V6.1 and WS-Trust v1.3 compliant Security Token Service (including TFIM V6.2) are supported for authentication, authorization, and mapping. Lightweight Directory Access Protocol (LDAP) is supported for authentication and authorization. As an alternative to using an external security provider for authentication, you can create a security profile for authenticating against credentials that are held locally in the integration server's vault, as described in ["Authenticating](#page-2608-0) incoming requests by using [credentials](#page-2608-0) stored in the vault" on page 2597.

Security profiles apply to the following security-enabled message flow nodes:

- CICSRequest
- HTTPInput
- HTTPRequest
- HTTPAsyncRequest
- IMSRequest
- MQInput
- MQOutput
- MQReply
- RESTRequest
- RESTAsyncRequest
- SAPRequest
- SecurityPEP
- SiebelRequest
- SOAPInput
- SOAPReply
- SOAPRequest
- SOAPAsyncRequest

These nodes have a **Security Profile** property, in which you can specify the name of the security profile that determines the type of security that is configured for the node. If the named security profile does not exist at run time, the message flow fails to deploy. If a specified external security provider does not support the type of token configured on the node for the security operation, an error is reported and the message flow fails to deploy. If the security profile specifies local authentication, but the credentials have not been created or the alias name is not matching, the deployed message flow will fail to start. For more information, see ["Authenticating](#page-2608-0) incoming requests by using credentials stored in the vault" on page [2597](#page-2608-0).

Security profiles can be configured by the administrator at deployment time in the BAR file editor. The security-enabled nodes have a **Security Profile** property in the BARfile editor, which can be left blank, set to *No Security*, or set to a specific security profile name. Set *No Security* to explicitly turn off security for the message flow node. If the **Security Profile** property is blank, the node inherits the **Security Profile** property that is set at the message flow level. If the **Security Profile** property is left blank at both levels, security is turned off for the message flow node.

The security profile also specifies whether propagation is required. A pre-configured profile that specifies propagation is provided for use by output and request nodes. This profile is the *Default Propagation* security profile. This profile can also be used on an input node to extract tokens and put them into the message tree ready for propagation or processing in a SecurityPEP node.

Security profiles contain values for the following properties:

#### **alternateServers**

Defines the comma-separated list of LDAP servers to failover when the primary server is not available. The list has the following format:

ldap[s]://host1:[port1], ldap[s]://host2:[port2], ldap[s]://host3:[port3]

After failover, the newly connected LDAP server becomes the primary server.

#### **authentication**

Defines the type of authentication that is performed on the source identity. For more information, see ["Authentication](#page-2572-0) and validation" on page 2561.

#### **authenticationConfig**

Defines the information that the integration server needs to authenticate the identity, and can be one of the following values:

• The configured alias name of the locally stored credentials in the integration server's vault. These credentials are used for basic authentication when the **Authentication** type is Local. For more information, see ["Authenticating](#page-2608-0) incoming requests by using credentials stored in the vault" on page [2597.](#page-2608-0)

• The information that the integration server needs to connect to the external security provider and look up identity tokens. This property is in the form of a provider-specific configuration string.

#### **mapping**

Defines the type of mapping that is performed on the source identity. For more information, see "Identity [mapping"](#page-2575-0) on page 2564.

#### **mappingConfig**

Defines how the integration node connects to the provider, and contains additional information required to look up the mapping routine. It is a provider-specific configuration string.

#### **authorization**

Defines the types of authorization checks that are performed on the mapped or source identity. For more information, see ["Authorization"](#page-2573-0) on page 2562.

#### **authorizationConfig**

Defines how the integration node connects to the provider, and contains additional information that can be used to check access (for example, a group that can be checked for membership). It is a provider-specific configuration string.

#### **passwordValue**

Defines how passwords are treated when they enter a message flow. If *PLAIN* is selected, the password appears in the Properties folder in plain text. If *OBFUSCATE* is selected, the password appears in the Properties folder in base64 encoding. If *MASK* is selected, the password appears in the Properties folder as four asterisks (\*\*\*\*).

#### **propagation**

Enables or disables identity propagation on output and request nodes. On the security enabled input nodes, you can choose to select only identity propagation, without specifying any other security operations, to make the extracted incoming identity or security token available for use in the other nodes in the message flow, such as output or request nodes. For more information, see ["Identity](#page-2591-0) and security token [propagation"](#page-2591-0) on page 2580.

#### **idToPropagateToTransport**

Enables the use of a specific security identity for propagation. Set the value to STATIC ID, and set the security identity by using the **transportPropagationConfig** parameter.

#### **transportPropagationConfig**

Provides a specific security identity to propagate when **idToPropagateToTransport** is set to STATIC ID. Set the value to the name that you associate with the static user name and password identity when you run the **mqsisetdbparms**. For more information, see ["Configuring](#page-2624-0) a message flow for identity [propagation"](#page-2624-0) on page 2613.

For information about configuring settings for the security profile, see ["Creating](#page-2595-0) a security profile" on page [2584](#page-2595-0).

# <span id="page-2565-0"></span>**Identity**

In IBM App Connect Enterprise, an identity is a security token that uniquely identifies an individual, or that provides a set of assertions that can be validated.

When a SecurityPEP node or a supported input node is configured with a security profile, the extracted identity is held in the integration node as eight properties in the Properties folder of the message tree structure. These properties define two identities in the integration node: source and mapped. For both the source and mapped identities, values are held for **Type**, **Token**, **Password**, and **IssuedBy** properties:

![](_page_2566_Figure_0.jpeg)

The **Identity token type** property on the security-enabled input nodes can be set to a value of *Transport Default*, which causes the token type to be created from the default identity header or fields of the transport. For WebSphere MQ, *Transport Default* provides an identity type of *Username*. For HTTP, *Transport Default* provides an identity type of *Username and Password*. The Identity token type property on the SecurityPEP node can be set to *Current Token*, which enables it to use the identity in the Properties folder fields instead of extracting a new identity from the message.

The following table shows the support that is provided (by the message flow security manager and external security providers) for the extraction of different types of security token. For information about the token types that are supported for identity propagation, see "Identity and security token [propagation"](#page-2591-0) on page [2580.](#page-2591-0)

| Table<br>90.<br>Support<br>for<br>security<br>token<br>types<br>-<br>token<br>extraction |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Token<br>type<br>(format)                                                                | Integration<br>node<br>security<br>manager<br>support<br>for<br>token<br>extraction                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | External<br>security<br>provider<br>support                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Username                                                                                 | Username<br>tokens<br>are<br>supported                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | LDAP:<br>Authorization                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|                                                                                          | for<br>extraction<br>by<br>the<br>following<br>message<br>flow<br>nodes:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | WS-Trust<br>V1.3<br>STS<br>(including<br>TFIM V6.2):                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|                                                                                          | •<br>HTTPInput                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | •<br>Authentication                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
|                                                                                          | •<br>MQInput                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | •<br>Mapping                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
|                                                                                          | •<br>SecurityPEP                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | •<br>Authorization                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|                                                                                          | •<br>SOAPInput                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|                                                                                          | The<br>token<br>is<br>obtained<br>from<br>one<br>of<br>the<br>following<br>transport<br>headers:<br>•<br>MQ<br>–<br>From<br>MQMD<br>user<br>ID<br>•<br>HTTP<br>–<br>From<br>HTTP<br>BasicAuth<br>header<br>containing<br>only<br>a<br>username<br>part<br>•<br>SOAP<br>–<br>From<br>a<br>WS-Security<br>UsernameToken<br>header.<br>The policy set and binding<br>(associated<br>with<br>the<br>SOAP<br>node)<br>must<br>define<br>a<br>username<br>profile,<br>and<br>the<br>wsse:UsernameToken<br>must<br>contain<br>only<br>a<br>wsse:Username element.<br>–<br>From<br>the<br>Kerberos<br>subject<br>in<br>a<br>WS-Security<br>header.<br>The policy set and binding<br>(associated<br>with<br>the<br>SOAP<br>node)<br>must<br>define<br>a | Note: To<br>prevent<br>the<br>use<br>of<br>a<br>username<br>token<br>(rather<br>than<br>a<br>username<br>and<br>password<br>token)<br>with<br>these<br>security<br>providers,<br>consider<br>setting<br>the<br>Reject<br>Empty Password security<br>profile<br>property<br>to<br>TRUE. The<br>security<br>manager<br>then<br>rejects<br>a<br>user name during authentication<br>if<br>the<br>user<br>name<br>has<br>an<br>empty<br>password<br>token,<br>and<br>the<br>user<br>name<br>is<br>not<br>authenticated<br>with<br>the<br>external<br>security<br>provider. |
|                                                                                          | Kerberos<br>profile.<br>–<br>From<br>the<br>HTTP<br>BasicAuth<br>header<br>containing<br>only<br>a<br>username<br>part<br>if<br>no<br>policy<br>set<br>is<br>defined<br>on<br>the<br>SOAP<br>node.<br>Alternatively,<br>the<br>token<br>can<br>be<br>taken<br>from<br>any<br>part<br>of<br>the<br>message<br>tree<br>when<br>the<br>token                                                                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|                                                                                          | location is specified (on the<br>node)<br>using<br>an<br>XPath<br>expression<br>or ESQL field path.<br>The<br>literal<br>string<br>value<br>used<br>by<br>the<br>integration<br>node<br>(and<br>which<br>you<br>can<br>use<br>to<br>specify<br>the<br>token<br>type in an ESQL or Java<br>program)<br>is username.                                                                                                                                                                                                                                                                                                                                                                                                                             |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |

| Table<br>90.<br>Support<br>for<br>security<br>token<br>types<br>-<br>token<br>extraction<br>(continued) |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |                                                                                                                                                                        |
|---------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Token<br>type<br>(format)                                                                               | Integration<br>node<br>security<br>manager<br>support<br>for<br>token<br>extraction                                                                                                                                                                                                                                                                                                                                                                                                                                     | External<br>security<br>provider<br>support                                                                                                                            |
| Username<br>and<br>password<br>or<br>Username and RACF<br>PassTicket                                    | Username<br>and<br>password<br>tokens<br>are<br>supported<br>for<br>extraction<br>by<br>the<br>following<br>message<br>flow<br>nodes:                                                                                                                                                                                                                                                                                                                                                                                   | LDAP:<br>•<br>Authentication<br>•<br>Authorization                                                                                                                     |
|                                                                                                         | •<br>HTTPInput<br>•<br>MQInput<br>•<br>SecurityPEP<br>•<br>SOAPInput<br>The<br>token<br>is<br>obtained<br>from<br>one<br>of<br>the<br>following<br>transport<br>headers:<br>•<br>HTTP<br>–<br>From<br>HTTP<br>BasicAuth                                                                                                                                                                                                                                                                                                 | TFIM V6.1:<br>•<br>Authentication<br>•<br>Mapping<br>•<br>Authorization<br>WS-Trust<br>V1.3<br>STS<br>(including<br>TFIM V6.2):<br>•<br>Authentication<br>•<br>Mapping |
|                                                                                                         | header<br>containing<br>both<br>a<br>username<br>and<br>password<br>part<br>•<br>SOAP<br>–<br>From<br>a<br>WS-Security<br>UsernameToken<br>header.<br>The policy set and binding<br>(associated<br>with<br>the<br>SOAP<br>node)<br>must<br>define<br>a<br>username<br>profile<br>and<br>the<br>wsse:UsernameToken<br>must<br>contain<br>both<br>wsse:Username and<br>wsse:Password<br>elements.<br>–<br>From<br>the<br>HTTP<br>BasicAuth<br>header<br>containing<br>only<br>a<br>username<br>part<br>if<br>no<br>policy | •<br>Authorization<br>IWA:<br>•<br>Authentication                                                                                                                      |
|                                                                                                         | set<br>is<br>defined<br>on<br>the<br>SOAP<br>node<br>Alternatively,<br>the<br>token<br>can<br>be<br>obtained<br>from<br>any<br>part<br>of<br>the<br>message<br>tree<br>when<br>the<br>token<br>location is specified (on the<br>node)<br>using<br>an<br>XPath<br>expression<br>or ESQL path.                                                                                                                                                                                                                            |                                                                                                                                                                        |
|                                                                                                         | The<br>password<br>token<br>can<br>carry<br>either<br>a<br>clear<br>text<br>password<br>or a RACF<br>PassTicket.<br>If<br>you<br>are<br>using<br>a<br>WS-Trust<br>V1.3<br>STS<br>(such<br>as<br>TFIM<br>V6.2),<br>you<br>can<br>use<br>it<br>to<br>map<br>(issue)<br>or<br>validate<br>RACF<br>PassTickets,<br>by<br>specifying<br>the<br>token<br>type<br>as<br>Username<br>and<br>password.<br>This<br>support<br>is<br>available<br>with<br>security<br>enabled<br>input nodes and SecurityPEP<br>nodes.             |                                                                                                                                                                        |
|                                                                                                         | The<br>literal<br>string<br>value<br>used<br>by<br>the<br>integration<br>node<br>(and<br>which<br>you<br>can<br>use<br>to<br>specify<br>the<br>token                                                                                                                                                                                                                                                                                                                                                                    | Chapter<br>8. Security  2557                                                                                                                                           |

type in an ESQL or Java program) is *usernameAndPassword*.

| External<br>security<br>provider<br>support                                                        |
|----------------------------------------------------------------------------------------------------|
| WS-Trust<br>V1.3<br>STS<br>(including<br>TFIM V6.2):<br>Authentication<br>Mapping<br>Authorization |
|                                                                                                    |

| Table<br>90.<br>Support<br>for<br>security<br>token<br>types<br>-<br>token<br>extraction<br>(continued) |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |                                                                                                                   |  |
|---------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|--|
| Token<br>type<br>(format)                                                                               | Integration<br>node<br>security<br>manager<br>support<br>for<br>token<br>extraction                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | External<br>security<br>provider<br>support                                                                       |  |
| Kerberos<br>GSS<br>v5<br>AP_REQ                                                                         | Kerberos<br>tickets<br>are<br>supported<br>for<br>processing<br>by<br>the<br>message<br>flow<br>security<br>manager<br>from<br>the SecurityPEP<br>node.<br>A<br>WS<br>Security<br>Kerberos<br>token<br>profile<br>is<br>supported<br>by<br>the<br>following<br>SOAP<br>nodes,<br>but<br>in<br>this<br>case,<br>the<br>Kerberos<br>Key<br>Distribution<br>Center<br>is<br>communicated<br>with<br>directly,<br>and<br>the<br>properties<br>folder<br>is<br>populated<br>with<br>a<br>Username<br>token<br>representing<br>the<br>Kerberos<br>subject:<br>•<br>SOAPInput<br>The<br>token<br>is<br>obtained<br>from<br>any<br>part<br>of<br>the<br>message<br>tree<br>at<br>a<br>SecurityPEP<br>node,<br>if<br>the<br>token<br>location is specified using an<br>XPath<br>expression<br>or<br>ESQL<br>path.<br>The<br>literal<br>string<br>value<br>used<br>by<br>the<br>integration<br>node<br>(and<br>which<br>you<br>can<br>use<br>to<br>specify<br>the<br>token<br>type in an ESQL or Java<br>program)<br>is kerberosTicket. | WS-Trust<br>V1.3<br>STS<br>(including<br>TFIM V6.2):<br>•<br>Authentication<br>•<br>Mapping<br>•<br>Authorization |  |
| LTPA<br>v2<br>token                                                                                     | LTPA<br>tokens<br>are<br>supported<br>for<br>extraction<br>by<br>the<br>following<br>nodes:<br>•<br>SecurityPEP<br>•<br>SOAPInput<br>The<br>token<br>is<br>obtained<br>from<br>any<br>part<br>of<br>the<br>message<br>tree<br>at<br>a<br>SecurityPEP<br>node,<br>if<br>the<br>token<br>location is specified using an<br>XPath<br>expression<br>or<br>ESQL<br>path.<br>The<br>literal<br>string<br>value<br>used<br>by<br>the<br>integration<br>node<br>(and<br>which<br>you<br>can<br>use<br>to<br>specify<br>the<br>token<br>type in an ESQL or Java<br>program)<br>is LTPA.                                                                                                                                                                                                                                                                                                                                                                                                                                                | WS-Trust<br>V1.3<br>STS<br>(including<br>TFIM V6.2):<br>•<br>Authentication<br>•<br>Mapping<br>•<br>Authorization |  |

| Table<br>90.<br>Support<br>for<br>security<br>token<br>types<br>-<br>token<br>extraction<br>(continued) |                                                                                                                                                                                                                                |                                                                                                                                           |  |
|---------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|--|
| Token<br>type<br>(format)                                                                               | Integration<br>node<br>security<br>manager<br>support<br>for<br>token<br>extraction                                                                                                                                            | External<br>security<br>provider<br>support                                                                                               |  |
| X.509<br>Certificate                                                                                    | X.509<br>tokens<br>are<br>supported<br>for<br>extraction<br>by<br>the<br>following<br>message<br>flow<br>nodes:                                                                                                                | TFIM V6.1:<br>•<br>Authentication<br>•<br>Mapping                                                                                         |  |
|                                                                                                         | •<br>SecurityPEP<br>•<br>MQInput<br>•<br>HTTPInput<br>•<br>SOAPInput<br>The<br>token<br>is<br>obtained<br>from<br>one<br>of<br>the<br>following<br>places:<br>•<br>SOAP                                                        | •<br>Authorization.<br>WS-Trust<br>V1.3<br>STS<br>(including<br>TFIM V6.2):<br>•<br>Authentication<br>•<br>Mapping<br>•<br>Authorization. |  |
|                                                                                                         | –<br>From<br>a<br>WS-Security<br>header.<br>The policy set and binding<br>(associated<br>with<br>the<br>SOAP<br>node)<br>must<br>define<br>an<br>X.509<br>profile.                                                             |                                                                                                                                           |  |
|                                                                                                         | •<br>Any<br>part<br>of<br>the<br>message<br>tree<br>when<br>the<br>token<br>location<br>is<br>specified<br>using<br>an<br>XPath<br>expression<br>or<br>ESQL<br>path.                                                           |                                                                                                                                           |  |
|                                                                                                         | The<br>literal<br>string<br>value<br>used<br>by<br>the<br>integration<br>node<br>(and<br>which<br>you<br>can<br>use<br>to<br>specify<br>the<br>token<br>type in an ESQL or Java<br>program)<br>is X.509.                       |                                                                                                                                           |  |
| Universal<br>WSSE<br>token                                                                              | Universal<br>WSSE<br>tokens<br>are<br>supported<br>for<br>extraction<br>by<br>the<br>SecurityPEP<br>node<br>only.                                                                                                              | WS-Trust<br>V1.3<br>STS<br>(including<br>TFIM V6.2):<br>•<br>Authentication                                                               |  |
|                                                                                                         | The<br>token<br>is<br>obtained<br>from<br>any<br>part<br>of<br>the<br>message<br>tree<br>at<br>a<br>SecurityPEP<br>node,<br>if<br>the<br>token<br>location is specified using an<br>XPath<br>expression<br>or<br>ESQL<br>path. | •<br>Mapping<br>•<br>Authorization.                                                                                                       |  |
|                                                                                                         | The<br>literal<br>string<br>value<br>used<br>by<br>the<br>integration<br>node<br>(and<br>which<br>you<br>can<br>use<br>to<br>specify<br>the<br>token<br>type in an ESQL or Java<br>program)<br>is UniversalWsse.               |                                                                                                                                           |  |

The source identity is set by the SecurityPEP or input node only if a security profile is associated with the node. The information to complete these fields is typically found in the headers of a message but can also be located in the body (provided that the node has been configured with an ESQL Path or XPath reference for the various properties). If multiple identities are available (for example, if you are using message aggregation), the first identity is used. The token extraction is transport specific and can be performed only using transports that support the flow of identities. These transports are: Websphere MQ, HTTP(S), and SOAP. See node and node for more information.

You can modify the values in the properties (for example, from ESQL), but do not write to the *IdentitySource\** values. For example, you can create a custom identity mapping routine in ESQL or Java by using the *IdentitySource\** values to create custom *IdentityMapped\** values.

SAML and Universal WSSE tokens are stored in the Properties tree IdentitySourceToken or IdentityMappedToken field as a character bit stream. To access this data as a message tree, parse it into a suitable parser, such as XMLNSC:

```
-- Parse the mapped SAML2.0 token in the properties folder and set it in the message body
 CREATE LASTCHILD OF OutputRoot DOMAIN('XMLNSC')
 PARSE(InputRoot.Properties.IdentityMappedToken, 
 InputProperties.Encoding, InputProperties.CodedCharSetId);
```
To set either SAML or Universal WSSE tokens into the properties fields, you must obtain the bit stream of a tree; for example, by using the ESQL ASBITSTREAM function.

# <span id="page-2572-0"></span>**Authentication and validation**

Authentication is the process of establishing the identity of a user or system and verifying that the identity is valid. Applying authentication to a SAML security token involves validating the assertions that it carries and confirming that it is being processed within its validity period.

In IBM App Connect Enterprise message flow security, authentication involves the security manager either passing the identity type and token to an external security provider or checking the identity by using credentials stored locally in the integration server's vault. For more information about security tokens, see ["Identity"](#page-2565-0) on page 2554.

#### **Authentication by an external security provider:**

![](_page_2572_Figure_8.jpeg)

The following external security providers (also known as Policy Decision Points) are supported for authentication:

- Lightweight Directory Access Protocol (LDAP)
- Tivoli Federated Identity Manager (TFIM) V6.1
- WS-Trust V1.3 Security Token Service (STS), including TFIM V6.2
- Windows domain controller and Kerberos Key Distribution Center

The external security provider checks the identities and returns a value to confirm whether the identity is authentic. If the identity is not authentic, a security exception is raised.

Consider setting the **Reject Empty Password** property to TRUE to specify that you want the security manager to reject a user name during authentication if the user name has an empty password token, without authenticating the user name with the configured provider.

Some identity providers support only a single type of authentication token. If a token of another type is passed into the message flow, an exception is raised. For example, LDAP supports only a *Username and password* token.

You can use an LDAP provider for the authentication of an incoming identity token. The LDAP server must be LDAP Version 3 compliant.

Alternatively, you can use a WS-Trust v1.3 STS provider (for example, TFIM Version 6.2) for the authentication of an incoming identity or security token. The security manager invokes the WS-Trust v1.3 provider once, even if it is set for additional security operations (such as mapping or authorization). As a result, when you are using TFIM, you must configure a single module chain to perform all the required authentication, mapping, and authorization operations.

For more information about using TFIM V6.2 for authentication, see ["Authentication,](#page-2585-0) mapping, and [authorization](#page-2585-0) with TFIM V6.2 and TAM" on page 2574.

TFIM V6.1 is also supported, for compatibility with previous versions of IBM App Connect Enterprise. For more information about using TFIM V6.1 for authentication, see ["Authentication,](#page-2583-0) mapping, and [authorization](#page-2583-0) with TFIM V6.1 and TAM" on page 2572.

#### **Authentication using locally stored credentials:**

As an alternative to using an external security provider, you can implement basic authentication on incoming requests by using credentials stored locally in an independent integration server's vault. For information about using locally stored credentials, see ["Authenticating](#page-2608-0) incoming requests by using [credentials](#page-2608-0) stored in the vault" on page 2597.

# <span id="page-2573-0"></span>**Authorization**

Authorization is the process of verifying that an identity token has permission to access a message flow.

If authentication and mapping are configured, they are used to verify the identity before it is authorized.

![](_page_2574_Figure_0.jpeg)

If a mapped identity exists, authorization is applied to the mapped identity. If a mapped identity does not exist, the source identity is used.

If you specify LDAP as the provider for authorization, the security manager queries the configured LDAP server (which must be LDAP Version 3 compliant), to validate that the identity is a member of the LDAP group that is configured in the security profile.

If you specify *WS-Trust v1.3 STS* as the provider for authorization, the security manager invokes the Security Token Service (STS), such as Tivoli Federated Identity Manager (TFIM) V6.2, to validate that the identity token provided has permission to access the message flow. If you are using TFIM V6.1 rather than TFIM V6.2, you can specify *TFIM* as the provider for authorization.

For more information about using TFIM V6.2 for authorization, see ["Authentication,](#page-2585-0) mapping, and [authorization](#page-2585-0) with TFIM V6.2 and TAM" on page 2574.

For information about using TFIM V6.1 for authorization, see ["Authentication,](#page-2583-0) mapping, and authorization with TFIM V6.1 and [TAM"](#page-2583-0) on page 2572.

# <span id="page-2575-0"></span>**Identity mapping**

Identity mapping is the transformation of a security token from one format to another format, or the federation of an identity from one realm to an equivalent identity in another realm.

![](_page_2575_Figure_2.jpeg)

IBM App Connect Enterprise provides support for identity mapping (also known as identity federation) and token issuance and exchange. Identity mapping is the process of mapping an identity in one realm to another identity in a different realm. For example, you might map *User001* from the eSellers realm to *eSellerUser01* in the eShipping realm. Token issuance and exchange involves the mapping of a token of one type to a token of a different type. For example, an incoming Username and Password token from a client over MQ might be mapped into an equivalent SAML assertion, to be propagated to a web services call. Alternatively, you might exchange a SAML 1.1 assertion from a client application for an equivalent SAML 2.0 assertion for an updated backend server.

# **Mapping using a WS-Trust provider**

The IBM App Connect Enterprise security manager supports mapping operations through a WS-Trust V1.3 compliant Security Token Service (STS), such as IBM Tivoli Federated Identity Manager (TFIM) V6.2. Mapping is performed for SecurityPEP nodes and input nodes that have an associated security profile that includes a mapping operation configured with a WS-Trust V1.3 STS.

WS-Trust V1.3 (TFIM V6.2) can also be selected for authentication and authorization in the profile. However, if more than one security operation is associated with the security profile, only one WS-Trust request is issued to the STS. As a result, the STS must be configured to perform all the required operations. For example, if a TFIM V 6.2 server is specified, the TFIM module chain that is invoked must include the appropriate validate, authorize, and issue modules. If you require each operation to be performed through a separate WS-Trust call, you must use a series of SecurityPEP nodes, each associated with a different security profile that is configured for only one security operation (authentication, authorization, or mapping).

If the security profile specifies only mapping with WS-Trust v1.3 STS, the request is sent with a request type of *Issue*, whereas a mixed set of security operations sends a request type of *Validate*. When mapping is included, the STS must return a token in its response, even if it is the original token; otherwise, an error occurs.

To provide compatibility with previous versions of IBM App Connect Enterprise, support is also provided for TFIM V6.1.

In the integration node, identity mapping is performed at the input node or SecurityPEP node, after authentication but before authorization. The source identity is passed to an identity mapper for processing. If both mapping and authorization are configured, the authorization operation uses the mapped output token rather than the source token, which means that the authorization is performed on the federated identity.

Mapping is not performed in output nodes, even if the output node has been configured with a security profile.

IBM App Connect Enterprise supports mapping between any type of security token that is supported by the configured security provider. For more information about the support provided, see ["Identity"](#page-2565-0) on page [2554](#page-2565-0).

When mapping from an X.509 certificate, TFIM can validate the certificate but cannot verify the identity of the original sender. However, if it is required, this verification integrity check can be performed by the SOAPInput node.

For more information about using TFIM V6.2 for mapping, see ["Authentication,](#page-2585-0) mapping, and [authorization](#page-2585-0) with TFIM V6.2 and TAM" on page 2574.

For information about using TFIM V6.1, see ["Authentication,](#page-2583-0) mapping, and authorization with TFIM V6.1 and [TAM"](#page-2583-0) on page 2572.

# **User-defined mapping**

When you develop a message flow, you can implement a custom token mapping to be used for identity propagation. For example, you can implement a custom token mapping using a compute node (which can be a Compute or JavaCompute node) following the input node. In the compute node, you can read the source identity values from the Properties folder, process them, then write the new identity values to the mapped identity fields. If there is no identity provided in the message, you can still use a compute node to insert some identity credentials into the mapped identity fields. The mapped identity fields are then used in place of the source identity fields by subsequent nodes. Any security operations that are configured on the input node are performed using the source identity, before you can create a new identity in the mapped identity fields (by using the compute node). However, you can include a SecurityPEP node after your compute node has created a new mapped identity.

# <span id="page-2576-0"></span>**Invoking message flow security using a security enabled input node**

You can invoke the message flow security manager by configuring a security enabled input node.

The following diagram shows an example message flow and gives an overview of the sequence of events that occur when an input message is received by a security enabled input node in the message flow:

![](_page_2577_Figure_0.jpeg)

For information about the security-enabled message flow nodes, see "Message flow security [overview"](#page-2561-1) on page [2550.](#page-2561-1)

The following steps explain the sequence of events that occur when a message arrives at a security enabled input node in the message flow. The numbers correspond to those in the preceding diagram:

1. When a message arrives at a security enabled input node (MQ, HTTP, or SOAP), the presence of a security profile associated with the node indicates whether message flow security is configured.

SOAP nodes can implement some WS-Security capabilities without using the integration node's security manager; for more information, see ["Implementing](#page-2663-0) WS-Security" on page 2652. The integration server's security manager is called to read the profile, which specifies the combination of propagation, authentication, authorization, and mapping to be performed with the identity of the message. If an external security provider (Policy Decision Point or PDP) is to be used for one or more of these functions, the security profile specifies details of the provider to be used. If locally-stored credentials are to be used for authentication, the profile sets Local authentication and specifies the local credentials alias for the credentials in the independent integration server's vault. For more information, see ["Authenticating](#page-2608-0) incoming requests by using credentials stored in the vault" on page [2597.](#page-2608-0)

You can create security profiles by using the Policy editor, as described in ["Creating](#page-338-0) policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on page 327. You then deploy the policy to the integration server where your associated message flows are deployed.

2. If a security profile is associated with the node or message flow, the security enabled input node extracts the identity information from the input message (based on the configuration on the node's **Security** properties page) and sets the Source Identity elements in the Properties folder. If the security tokens cannot be successfully extracted, a security exception is raised.

If you require a SOAPInput node to use the identity in the WS-Security header (rather than an underlying transport identity), you must also define and specify an appropriate policy set and bindings for the relevant token profile. For more information, see ["Policy](#page-2673-0) sets" on page 2662.

For HTTP and MQ input nodes, the **Security** properties page is used to configure the extraction of the identity. This defaults to *Transport Default*. For example, an HTTPInput node extracts a username and password from the HTTP BasicAuth header. The **Security** properties page allows the Identity token type and its location to be explicitly configured to control the extraction. This source identity information can be in a message header, the message body, or both.

For information about the tokens that are supported by each node, see ["Identity"](#page-2565-0) on page 2554.

3. If authentication is specified in the security profile, the security manager either calls the configured security provider to authenticate the identity, or, if Local authentication has been configured, it authenticates the identity against the credentials that are held in the integration server's vault. A failure results in a security exception being returned to the node. The security providers that are supported by IBM Integration for authentication are LDAP, a WS-Trust v1.3 compliant Security Token Service (such as TFIM V6.2) and TFIM V6.1.

A security cache is provided for the authentication result, which enables subsequent messages (with the same credentials) arriving at the message flow to be completed with the cached result, provided that it has not expired.

For information about configuring an independent integration server to enforce authentication on all HTTP and SOAP input nodes, see "Configuring [authentication](#page-2609-0) for all HTTP and SOAP input nodes in an [independent](#page-2609-0) integration server" on page 2598.

4. If identity mapping is specified in the security profile, the security manager calls the configured security provider to map the identity to an alternative identity. A failure results in a security exception being returned to the node. Otherwise, the mapped identity information is set in the Mapped Identity elements in the Properties folder.

The security providers that are supported by IBM Integration for identity mapping are a WS-Trust V1.3 compliant Security Token Service (such as TFIM V6.2) and TFIM V6.1.

A security cache is provided for the result of the identity mapping.

Alternatively, you can use a SecurityPEP node at any point in the message flow to map the identity that was authenticated at the security enabled input node. For more information, see ["Invoking](#page-2580-0) message flow security using a [SecurityPEP](#page-2580-0) node" on page 2569.

5. If authorization is specified in the security profile, the security manager calls the configured security provider to authorize that the identity (either mapped or source) has access to this message flow. A failure results in a security exception being returned to the node.

The security providers that are supported by IBM Integration for authorization are LDAP, a WS-Trust V1.3 compliant Security Token Service (such as TFIM V6.2) and TFIM V6.1.

A security cache is provided for the authorization result.

Alternatively, you can use a SecurityPEP node at any point in the message flow to authorize the identity that was authenticated at the security enabled input node. For more information, see "Invoking message flow security using a [SecurityPEP](#page-2580-0) node" on page 2569.

6. When all security processing is complete, or when a security exception is raised by the message flow security manager, control returns to the input node.

When a security exception is returned to the security enabled input node, it performs the appropriate transport handling and ends the message flow transaction. For example, an HTTPInput node returns an HTTP header with a 401 HTTP response code, without propagating to an output terminal. A SOAPInput node returns a SOAP Fault, reporting the security exception. Alternatively, if the Treat security exceptions as normal property is set on the security enabled input node, a security exception is propagated to the node's Failure terminal. The security enabled input node propagates to its Out terminal only if all the configured operations in the associated security profile complete successfully.

- 7. The message, including the Properties folder and its source and mapped identity information, is propagated down the message flow.
- 8. At subsequent nodes in the message flow an identity might be required to access a resource such as a database. The identity used to access such a resource is a proxy identity, an identity configured for the specific resource by using the **mqsisetdbparms** command.
- 9. When you are developing a message flow you can use the identity fields in the Properties folder for application processing (for example, identity-based routing or content building based on identity). Also, as an alternative to invoking mapping through a WS-Trust V1.3 enabled STS (such as TFIM V6.2) or TFIM V6.1, you can set the mapped identity fields in a compute node, such as a Compute, JavaCompute, or Mapping node.
- 10. When the message reaches a security enabled output or request node (MQOutput, HTTPRequest, SOAPRequest, or SOAPAsyncRequest), a security profile (with propagation enabled) associated with the node indicates that the current identity token is to be propagated when the message is sent.

If the security profile indicates that propagation is required, the mapped identity is used. If the mapped identity is not set, or if it has a token type that is not supported by the node, the source identity is used. If no identity is set, or if neither the mapped nor source identity has a token type that is supported by the node, a security exception is returned to the node.

SOAP nodes also require the appropriate policy set and bindings for the token profile to be associated with the node.

If you want to include a security token in the message that is issued at an output node, and if the output node is not able to propagate that type of token, you can use a compute node (before the output node) to put the token from the properties tree into the relevant message location.

For information about the tokens that are supported by each node, see ["Identity](#page-2591-0) and security token [propagation"](#page-2591-0) on page 2580.

11. The propagated identity is included in the appropriate message header when it is sent.

# <span id="page-2580-0"></span>**Invoking message flow security using a SecurityPEP node**

You can invoke the message flow security manager at any point in a message flow, between an input node and an output or request node, by using a SecurityPEP node.

The following diagram shows an example message flow and gives an overview of the sequence of events that occur when an input message is received by an input node that is not security enabled (or that has no associated security profile) and is later processed by a SecurityPEP node in the message flow:

![](_page_2581_Figure_0.jpeg)

The following steps explain the sequence of events that occur when a message arrives at an input node that is not security enabled (or that has no associated security profile). The numbers correspond to those in the preceding diagram:

- 1. You can use a SecurityPEP node at any point in a message flow between an input and an output or request node. The SecurityPEP node enables security to be applied in a message flow in the following situations:
	- When the message flow input node is not security enabled (for example, FileInput, TCPIPClientInput, SAPInput, and JMSInput nodes).
	- When the message flow input node is security enabled and might be configured to perform authentication operations, but the message flow is required to perform some routing or filtering before the business function being invoked is known; as a result, authorization needs to be performed later in the message flow logic.
	- When the message flow includes multiple output or request nodes, which require a specific identity mapping to be performed before each node, to obtain the appropriate security tokens for propagation.

The message tree that is propagated into the SecurityPEP node includes the properties tree identity fields. These fields are empty, unless a security enabled input node (or a prior SecurityPEP node) has already extracted identity tokens, and possibly performed some security operations.

2. When a message arrives at a SecurityPEP node, the presence of a security profile associated with the node indicates whether message flow security is configured. The integration server's security manager is called to read the profile, which specifies the combination of propagation, authentication, authorization, and mapping to be performed with the identity of the message. If an external security provider (Policy Decision Point or PDP) is to be used for one or more of these functions, the security profile specifies details of the provider to be used. If locally-stored credentials are to be used for authentication, the profile sets Local authentication and specifies the local credentials alias for the credentials in the independent integration server's vault. For more information, see ["Authenticating](#page-2608-0) incoming requests by using [credentials](#page-2608-0) stored in the vault" on page 2597.

You can create security profiles by using the Policy editor, as described in ["Creating](#page-338-0) policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on page 327. You then deploy the policy to the integration server where your associated message flows are running.

- 3. If a security profile is associated with the SecurityPEP node or message flow, the node extracts the identity information from the message tree based on the node configuration and sets the Source Identity elements in the Properties folder. If the node sets a token type of *Current token*, the existing identity tokens in the Mapped Identity properties fields are used (if they exist); if there are no identity tokens in the Mapped Identity properties fields, the tokens in the Source Identity properties fields are used. If the security tokens cannot be successfully extracted, a security exception is raised and propagated to the failure terminal (if wired).
- 4. If authentication is specified in the security profile, the security manager either calls the configured security provider to authenticate the identity, or, if Local authentication has been configured, it authenticates the identity against the credentials that are held in the integration server's vault. A failure results in a security exception being returned to the node. The external security providers that are supported by IBM App Connect Enterprise for authentication are a LDAP, WS-Trust v1.3 compliant Security Token Service (such as TFIM V6.2), and TFIM V6.1.

A security cache is provided for the authentication result, which enables subsequent messages (with the same credentials) arriving at the message flow to be completed with the cached result, provided that it has not expired.

5. If identity mapping is specified in the security profile, the security manager calls the configured security provider to map the identity to an alternative identity. A failure results in a security exception being returned to the node. Otherwise, the mapped identity information is set in the Mapped Identity elements in the Properties folder.

The security providers that are supported by IBM App Connect Enterprise for identity mapping are a WS-Trust V1.3 compliant Security Token Service (such as TFIM V6.2) and TFIM V6.1.

A security cache is provided for the result of the identity mapping.

6. If authorization is specified in the security profile, the security manager calls the configured security provider to authorize that the identity (either mapped or source) has access to this message flow. A failure results in a security exception being returned to the node.

The security providers that are supported by IBM App Connect Enterprise for authorization are LDAP, a WS-Trust V1.3 compliant Security Token Service (such as TFIM V6.2) and TFIM V6.1.

A security cache is provided for the authorization result.

7. When all security processing is complete, or when a security exception is raised by the message flow security manager, control returns to the SecurityPEP node.

When a security exception is returned to the SecurityPEP node, the exception is either propagated to the failure terminal if it is connected, or returned to the preceding node as a recoverable exception. The SecurityPEP node propagates to its Out terminal only if all the configured operations in the associated security profile complete successfully.

- 8. The message, including the populated Properties folder and its source and mapped identity information, is propagated down the message flow.
- 9. When you are developing a message flow, you can use the identity fields in the Properties folder for application processing (for example, identity-based routing or content building based on identity). If the identity is to be propagated in an outbound message from an output or request node that does not support propagation of the token, you can use a compute node (including a Compute, JavaCompute, or Mapping node), to move the identity token into the required transport header or message body location.
- 10. When the message reaches an output node, a security profile associated with the node can indicate whether an identity is to be taken from the Properties folder and propagated when the message is sent. Only specific transport nodes can propagate tokens that are the default for the transport; any other token type must be handled by a compute node, as described above.

# <span id="page-2583-0"></span>**Authentication, mapping, and authorization with TFIM V6.1 and TAM**

Use IBM App Connect Enterprise, Tivoli Federated Identity Manager (TFIM) V6.1, and Tivoli Access Manager (TAM) to control authentication, mapping, and authorization.

**Note:** Support for TFIM V6.1 is included for compatibility with previous versions of IBM App Connect Enterprise. If possible, upgrade to TFIM V6.2 and refer to the information in ["Authentication,](#page-2585-0) mapping, and [authorization](#page-2585-0) with TFIM V6.2 and TAM" on page 2574.

IBM App Connect Enterprise makes a single TFIM WS-Trust call for an input node that is configured with a TFIM security profile, which means that a single module chain must be configured to perform all the required authentication, mapping, and authorization operations.

The following diagram shows the configuration of IBM App Connect Enterprise, TFIM, and TAM to enable authentication, mapping, and authorization of an identity in a message flow:

![](_page_2584_Figure_0.jpeg)

The numbers in the preceding diagram correspond to the following sequence of events:

- 1. A message enters a message flow.
- 2. A WS-Trust request is issued by the integration node, with these properties:
	- RequestType = Validate
	- Identity = Token(s) from input message
	- Issuer = Issuer from input message
	- AppliesTo Address = *"Broker.IntegrationServer.FlowName"*
	- PortType = *"FlowName"*
	- Operation = "MessageFlowAccess"
- 3. TFIM selects a module chain to process the WS-Trust request, based on the AppliesTo Address and Issuer properties of the request.
- 4. A module chain can perform authentication if it includes a module (such as a UsernameTokenSTSModule or X509STSModule) in validate mode.
- 5. A module chain can perform mapping by using an XSLTransformationModule in mapping mode to manipulate the identity information.
- 6. A module chain can perform authorization by using an AuthorizationSTSModule in other mode. The module chain must be configured with a *Protected Object Root* value.
- 7. The AuthorizationSTSModule performs the authorization check by making a request to TAM with these properties:
	- Action = "i" (invoke)
	- Action Group = "WebService"
	- Protected Object = "*ProtectedObjectRoot.FlowName.MessageFlowAccess"*

where *"i"* and *"WebService"* are default values used by an AuthorizationSTSModule; and *FlowName* and *MessageFlowAccess* are the WS-Trust request PortType and Operation values.

- 8. TAM processes the authorization request by:
	- a. Finding the Access Control Lists (ACLs) associated with protected object *"<ProtectedObjectRoot>.<FlowName>.MessageFlowAccess"*.
	- b. Checking whether or not the ACLs grant action "i" on action group "WebService" to the user (with the user either named directly, or by membership of a named group).
- 9. The WS-Trust reply is returned to the integration node. If this action is the result of a mapping request, the WS-Trust reply contains the mapped identity token.

# <span id="page-2585-0"></span>**Authentication, mapping, and authorization with TFIM V6.2 and TAM**

You can use IBM App Connect Enterprise, Tivoli Federated Identity Manager (TFIM) V6.2, and Tivoli Access Manager (TAM) to control authentication, mapping, and authorization.

IBM App Connect Enterprise makes a single TFIM WS-Trust call for an input node or SecurityPEP node that is configured with a WS-Trust V1.3 STS security profile. As a result, a single module chain must be configured to perform all the required authentication, mapping, and authorization operations.

When you use a WS-Trust v1.3 STS for authentication, authorization, or mapping, a request is made to the trust service with the following parameters, which control the STS processing. If you are using TFIM V6.2, these parameters are used in the selection of the TFIM module chain:

| Parameter   | Value                                                                                                                                                                                                                                                                                                                 |
|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| RequestType | The<br>type<br>of<br>request<br>issued<br>to<br>the<br>trust<br>service.<br>Valid<br>values<br>are:                                                                                                                                                                                                                   |
|             | Issue<br>This<br>value<br>can<br>be<br>specified<br>when<br>mapping<br>is<br>the<br>only<br>operation<br>that<br>is<br>set<br>to<br>WS<br>in<br>the<br>security<br>profile.<br>It<br>is<br>not<br>valid<br>if<br>WS-Trust V1.3 STS is<br>Trust V1.3 STS<br>specified<br>for<br>authentication<br>or<br>authorization. |
|             | The<br>namespace<br>qualified<br>value<br>is<br>http://docs.oasis-open.org/ws-sx/ws<br>trust/200512/Issue,<br>which<br>shows<br>in<br>TFIM<br>V6.2<br>as<br>Issue<br>Oasis<br>URI.                                                                                                                                    |
|             | Validate<br>This<br>value<br>must<br>be<br>set<br>when<br>the<br>security<br>profile<br>also<br>includes<br>authentication<br>or<br>authorization<br>(in<br>addition<br>to<br>mapping)<br>for<br>the<br>same<br>WS-Trust V1.3 STS<br>provider.                                                                        |
|             | The<br>namespace<br>qualified<br>value<br>is<br>http://docs.oasis-open.org/ws-sx/ws<br>trust/200512/Validate,<br>which<br>shows<br>in<br>TFIM<br>V6.2<br>as<br>Validate<br>Oasis<br>URI.                                                                                                                              |
| Issuer      | This<br>value<br>is<br>determined<br>by<br>the<br>effective<br>setting<br>of<br>the<br>IssuedBy<br>property<br>on<br>the<br>Basic<br>tab<br>of<br>the<br>SecurityPEP node or the Security<br>tab<br>of<br>the<br>input<br>node.                                                                                       |

| Parameter | Value                                                                                                                                                                                                                                                                                                                                                                                                                     |
|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| AppliesTo | This<br>value<br>is<br>determined<br>by<br>the<br>type<br>of<br>node:                                                                                                                                                                                                                                                                                                                                                     |
|           | MQInput node with MQ binding:<br>The<br>IBM<br>MQ<br>IRI<br>of<br>the<br>node's<br>input<br>queue;<br>for<br>example:                                                                                                                                                                                                                                                                                                     |
|           | wmq://msg/queue/queue_name@queue_manager_name                                                                                                                                                                                                                                                                                                                                                                             |
|           | HTTPInput,<br>SOAPInput,<br>or<br>SOAPAsyncResponse<br>node<br>with<br>HTTP<br>binding:<br>The<br>endpoint<br>URL;<br>for<br>example:                                                                                                                                                                                                                                                                                     |
|           | http://myflow/myInputNodePath                                                                                                                                                                                                                                                                                                                                                                                             |
|           | SecurityPEP<br>node<br>with<br>a<br>default<br>(blank)<br>WS-Trust<br>AppliesTo<br>address:<br>The<br>URN<br>for<br>the<br>message<br>flow<br>that<br>contains<br>the<br>node;<br>for<br>example:                                                                                                                                                                                                                         |
|           | urn:/integrationNodeName.integrationServerName.flowName                                                                                                                                                                                                                                                                                                                                                                   |
|           | SecurityPEP<br>node<br>with<br>WS-Trust<br>AppliesTo<br>address<br>set<br>on<br>the<br>Advanced<br>tab<br>of<br>the                                                                                                                                                                                                                                                                                                       |
|           | node:<br>The<br>URI<br>value<br>configured<br>in<br>the<br>property.<br>This<br>value<br>is<br>typically<br>the<br>URL<br>of<br>the<br>target<br>service<br>that<br>is<br>used<br>when<br>you<br>invoke<br>a<br>mapping<br>operation<br>to<br>obtain<br>the<br>required<br>token<br>for<br>the<br>following<br>request<br>node;<br>for<br>example:                                                                        |
|           | http://remotehost.ibm.com:9080/targetservice                                                                                                                                                                                                                                                                                                                                                                              |
|           | You<br>can<br>also<br>set<br>the<br>AppliesTo service name and AppliesTo port type<br>properties<br>on<br>the<br>tab<br>of<br>the<br>node.<br>The<br>WS-Trust<br>request<br>includes<br>these<br>Advanced<br>optional<br>elements<br>only<br>when<br>they<br>are<br>configured.<br>These<br>values<br>are<br>typically<br>valid<br>QNames;<br>for<br>example:                                                             |
|           | http://myservice.mycom.com:myservicename                                                                                                                                                                                                                                                                                                                                                                                  |
|           | When<br>you<br>set<br>these<br>properties<br>in<br>the<br>SecurityPEP<br>node,<br>you<br>must<br>configure<br>them<br>in<br>the TFIM module chain:                                                                                                                                                                                                                                                                        |
|           | •<br>In<br>the<br>service<br>name<br>and<br>port<br>type<br>TFIM<br>properties,<br>the<br>information<br>to<br>the<br>left<br>of<br>the<br>colon<br>must<br>match<br>the<br>namespace<br>URI<br>of<br>the<br>WS-Addressing<br>namespace<br>that<br>is<br>used<br>for<br>the<br>PortType<br>and<br>ServiceName<br>elements<br>in<br>the<br>WS-Trust<br>request<br>set<br>by<br>the<br>integration<br>node,<br>which<br>is: |
|           | http://www.w3.org/2005/08/addressing                                                                                                                                                                                                                                                                                                                                                                                      |
|           | •<br>The<br>information<br>to<br>the<br>right<br>of<br>the<br>colon<br>in<br>the<br>service<br>name<br>and<br>port<br>type<br>TFIM<br>properties<br>must<br>match<br>the<br>value<br>configured<br>on<br>the<br>SecurityPEP<br>node.<br>You<br>can<br>also<br>configure<br>a<br>regular<br>expression<br>in<br>TFIM<br>to<br>specify<br>a<br>match.                                                                       |

This section describes an authorization configuration that you can use to perform the authorization operation with TFIM V6.2 and TAM.

In the security profile, set the TFIM V6.2 endpoint for the authorization operation. When you create a module chain to be used by a security enabled input node or SecurityPEP node, and resolved by *AppliesTo* information, you must include the TFIM TAMAuthorizationSTModule to invoke TAM authorization.

The TAMAuthorizationSTSModule requires the following TFIM STS universal user context attributes:

#### **PrincipalName**

The username to be authorized. This username must exist in your TAM user repository.

#### **ObjectName**

The TAM object name of the resource on which an authorization check is to be made. Typically this is derived from the *AppliesTo* information that is passed by the message flow security manager from the security enabled input node or SecurityPEP node.

#### **Action**

The TAM action to be authorized; for example, *x* (eXecute).

The TAM Access Control List (ACL), which determines the authorization decision, is located in the TAM protected object space using the path that is set on the *ObjectName* attribute of the TFIM STS universal user context input to the TAMAuthorizationSTSModule module.

The following diagram shows the configuration of IBM App Connect Enterprise, TFIM V6.2, and TAM to enable authentication, mapping, and authorization of an identity in a message flow:

![](_page_2589_Figure_0.jpeg)

The numbers in the preceding diagram correspond to the following sequence of events:

1. A message enters a message flow.

- 2. A WS-Trust request is issued by the integration node, with the *RequestType*, *Issuer*, and *AppliesTo* properties set.
- 3. TFIM selects a module chain to process the WS-Trust request, based on the *RequestType*, *Issuer*, and *AppliesTo* properties of the request.
- 4. A module chain can perform authentication if it includes a module in *Validate* mode that is appropriate to the token type that is being passed in the request from the message flow input message. For example, a Username and Password token can be authenticated using a UsernameTokenSTSModule .
- 5. The module chain must perform some mapping by using an XSLTransformationModule in mapping mode to manipulate the identity information and to provide the required context attributes in the TFIM stsuser object for use by subsequent modules.
- 6. A module chain can perform authorization in TAM by using the TAMAuthorizationSTSModule.
- 7. The TAMAuthorizationSTSModule performs the authorization check by making a request to TAM with these properties:
	- Action = *a* (where *a* is the stsuser context action attribute). For example, *x* for eXecute could be set using the following code:

```
<stsuuser:ContextAttributes>
 <!-- Action -->
 <stsuuser:Attribute name="Action" type="urn:ibm:names:ITFIM:stsmodule:tamazn">
 <stsuuser:Value>x</stsuuser:Value>
 </stsuuser:Attribute>
 </stsuuser:ContextAttributes>
```
- Action Group = *WebService*
- Protected Object = *ProtectedObjectName* (where *ProtectedObjectName* is the stsuser context action attribute). For example, *x* for eXecute could be set using the following code:

```
<stsuuser:ContextAttributes>
 <!-- ObjectName -->
 <stsuuser:Attribute name="ObjectName" type="urn:ibm:names:ITFIM:stsmodule:tamazn">
 <stsuuser:Value>ProtectedObjectName</stsuuser:Value>
 </stsuuser:Attribute>
 </stsuuser:ContextAttributes>
```
Typically, *ProtectedObjectName* is set conditionally from the *AppliesTo* information in the request.

- 8. TAM processes the authorization request by:
	- a. Finding the Access Control Lists (ACLs) associated with protected object *ProtectedObjectName*
	- b. Checking whether the ACLs grant action *a* on action group *WebService* to the user (the user is named either directly or indirectly, through membership of a named group).
- 9. The WS-Trust reply is returned to the integration node. If this action is the result of a mapping request, the WS-Trust reply contains the mapped identity token.

# <span id="page-2590-0"></span>**Configuring the security cache**

You can configure the security cache by specifying a value for the **cacheTimeout** property for an independent integration server by updating the server.conf.yaml configuration file or, for on an integration node, by using the **mqsichangeproperties** command.

# **About this task**

To improve performance, the security manager uses a security cache. Entries are created in the security cache when a message flow with a security profile performs authentication, mapping, or authorization. The entries are valid for the length of time that is specified by the cacheTimeout property of the SecurityCache component after which the entries are marked as expired.

- For an independent integration server:
	- a) Open the configuration file for your integration server (server.conf.yaml) by using a YAML editor.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor; however, you must ensure that you do not include any tab characters, which are invalid characters in YAML and would cause your configuration to fail. If you are using a plain text editor, ensure that you use a YAML validation tool to validate the content of your file. For more information about configuring an integration server, see ["Configuring](#page-183-0) an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172.

b) Set the security cache timeout property, **cacheTimeout**, in the **SecurityCache** section of the server.conf.yaml configuration file.

The default value is 60 seconds.

c) When you have modified and saved the server.conf.yaml file, restart the integration server for the changes to take effect.

For information about how to start an integration server, see "Starting an [integration](#page-261-0) server" on [page](#page-261-0) 250.

- For an integration node:
	- a) Use the **mqsichangeproperties** command.

For example, to change the value of the security cache timeout parameter, **cacheTimeout**, to 200 seconds, use the following command:

**mqsichangeproperties** INODE -b SecurityCache -n cacheTimeout -v 200

b) Restart the integration node for the change to take effect.

# <span id="page-2591-0"></span>**Identity and security token propagation**

Identity and security token propagation enables the identity and security tokens (associated with each message) to be propagated throughout a message flow, and on to target applications through output or request nodes.

In an enterprise system, you can use different physical identities or security tokens (such as user names, certificates, and SAML assertions) to represent a single logical identity through different parts of the enterprise. The propagation of an identity or security token ensures that the logical identity is kept throughout the system by mapping between the various physical forms as necessary. For example, a message might enter the system using a certificate, but a user name token might be required for server processing of the message. Identity mapping is used to convert from the certificate to the Username token, and identity propagation ensures that the mapped identity is placed in the correct place for the outbound transport.

When an output or request node propagates an identity, the mapped identity is used. If the mapped identity is not set, or if it has a token type that is not supported by the node, the source identity is used. You can also configure a fixed identity by using the **mqsisetdbparms** command; see ["Configuring](#page-2624-0) a message flow for identity [propagation"](#page-2624-0) on page 2613. If no identity is set, or if neither the mapped nor source identity has a token type that is supported by the node, a security exception is thrown by the node.

The following output nodes support identity propagation:

- CICSRequest
- HTTPRequest
- IMSRequest
- MQOutput
- SAPRequest
- SOAPAsyncRequest
- SOAPRequest
- SiebelRequest
- RESTRequest
- RESTAsyncRequest

The following table shows the support that is provided by the message flow security manager for the propagation of the different types of security token. For more information about these security tokens, see ["Identity"](#page-2565-0) on page 2554.

| Table<br>91.<br>Support<br>for<br>security<br>token<br>types<br>-<br>token<br>propagation |                                                                                                                                                                                                                                                                 |                                                                                                                                                                                                                                              |  |  |
|-------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|--|
| Token<br>type<br>(format)                                                                 | Integration<br>node<br>security<br>manager<br>support                                                                                                                                                                                                           | Token<br>propagated<br>in                                                                                                                                                                                                                    |  |  |
| Username                                                                                  | Username<br>tokens<br>are<br>supported<br>for<br>propagation<br>by<br>the<br>following<br>nodes:                                                                                                                                                                | CICS<br>The<br>request<br>security<br>credentials                                                                                                                                                                                            |  |  |
|                                                                                           | •<br>CICSRequest                                                                                                                                                                                                                                                | HTTP                                                                                                                                                                                                                                         |  |  |
|                                                                                           | •<br>HTTPRequest                                                                                                                                                                                                                                                | BasicAuth<br>header                                                                                                                                                                                                                          |  |  |
|                                                                                           | •<br>IMSRequest                                                                                                                                                                                                                                                 | IMS                                                                                                                                                                                                                                          |  |  |
|                                                                                           | •<br>MQOutput                                                                                                                                                                                                                                                   | The<br>request<br>security<br>credentials                                                                                                                                                                                                    |  |  |
|                                                                                           | •<br>RESTAsyncRequest                                                                                                                                                                                                                                           | IWA<br>The<br>request<br>security<br>credentials                                                                                                                                                                                             |  |  |
|                                                                                           | •<br>RESTRequest                                                                                                                                                                                                                                                | MQ                                                                                                                                                                                                                                           |  |  |
|                                                                                           | •<br>SOAPRequest                                                                                                                                                                                                                                                | MQMD.UserIdentifier<br>transport<br>header                                                                                                                                                                                                   |  |  |
| Username and<br>password                                                                  | Username<br>and<br>password<br>tokens<br>are<br>supported<br>for<br>propagation<br>by<br>the<br>following<br>nodes:<br>•<br>CICSRequest<br>•<br>HTTPRequest<br>•<br>IMSRequest<br>•<br>MQOutput<br>•<br>RESTAsyncRequest<br>•<br>RESTRequest<br>•<br>SAPRequest | CICS<br>The<br>request<br>security<br>credentials<br>HTTP<br>BasicAuth<br>header<br>IMS<br>The<br>request<br>security<br>credentials<br>IWA<br>The<br>request<br>security<br>credentials<br>MQ<br>MQMD.UserIdentifier<br>transport<br>header |  |  |
|                                                                                           | •<br>SOAPAsyncRequest                                                                                                                                                                                                                                           | SAP<br>The<br>request<br>security<br>credentials                                                                                                                                                                                             |  |  |
|                                                                                           | •<br>SOAPRequest                                                                                                                                                                                                                                                | SOAP                                                                                                                                                                                                                                         |  |  |
|                                                                                           | •<br>SiebelRequest                                                                                                                                                                                                                                              | •<br>BasicAuth<br>header,<br>if<br>there<br>is<br>no<br>policy set and binding                                                                                                                                                               |  |  |
|                                                                                           |                                                                                                                                                                                                                                                                 | •<br>SOAP<br>header,<br>if<br>a<br>policy<br>set<br>and<br>binding<br>sets<br>the<br>Username<br>token<br>profile                                                                                                                            |  |  |
|                                                                                           |                                                                                                                                                                                                                                                                 | •<br>Kerberos<br>client<br>credentials,<br>if<br>a<br>policy set and binding sets the<br>Kerberos<br>token<br>profile                                                                                                                        |  |  |
|                                                                                           |                                                                                                                                                                                                                                                                 | SIEBEL<br>The<br>request<br>security<br>credentials                                                                                                                                                                                          |  |  |

| Table<br>91.<br>Support<br>for<br>security<br>token<br>types<br>-<br>token<br>propagation<br>(continued) |                                                                                                                                                 |                                                                                                                      |  |  |
|----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|--|--|
| Token<br>type<br>(format)                                                                                | Integration<br>node<br>security<br>manager<br>support                                                                                           | Token<br>propagated<br>in                                                                                            |  |  |
| SAML<br>assertion                                                                                        | SAML<br>tokens<br>are<br>supported<br>for<br>propagation<br>by<br>the<br>following<br>nodes:<br>•<br>SOAPRequest<br>•<br>SOAPAsyncRequest       | SOAP<br>header<br>when<br>a<br>policy<br>set<br>and<br>binding<br>sets<br>the<br>SAML<br>token<br>profile            |  |  |
| X.509<br>certificate                                                                                     | X.509<br>tokens<br>are<br>supported<br>for<br>propagation<br>by<br>the<br>following<br>nodes:<br>•<br>SOAPRequest<br>•<br>SOAPAsyncRequest      | SOAP<br>header<br>when<br>a<br>policy<br>set<br>and<br>binding<br>sets<br>the<br>X.509<br>binary<br>token<br>profile |  |  |
| LTPA<br>v2<br>token                                                                                      | LTPA<br>v2<br>tokens<br>are<br>supported<br>for<br>propagation<br>by<br>the<br>following<br>nodes:<br>•<br>SOAPRequest<br>•<br>SOAPAsyncRequest | SOAP<br>header<br>when<br>a<br>policy<br>set<br>and<br>binding<br>sets<br>the<br>LTPA<br>token<br>profile            |  |  |
| Universal<br>WSSE<br>token                                                                               | Universal<br>WSSE<br>tokens<br>are<br>not<br>supported<br>for<br>propagation<br>by<br>any<br>node.                                              |                                                                                                                      |  |  |

For information about how to configure a message flow to propagate a message identity, see ["Configuring](#page-2624-0) a message flow for identity [propagation"](#page-2624-0) on page 2613. For more information about how one physical identity is converted to another, see "Identity [mapping"](#page-2575-0) on page 2564.

# <span id="page-2593-0"></span>**Security identities for the integration server connecting to external systems**

You can access external systems from the message flows that you deploy to your integration server, and you must therefore consider the steps that you might want to take to secure that access.

You can set a user ID and password that you want the integration server to use for access to an external system or database by using the **mqsisetdbparms** command on a policy .

After you have defined user IDs, you must authorize those IDs so that the integration server can access your databases from deployed message flows. See the documentation for your database provider to authorize your integration node user ID.

To see how to set security authorization for a message flow node, refer to the table of properties for that specific node.

IBM App Connect Enterprise does not provide special commands to administer databases. Discuss your database security requirements with the database administrator for the database manager that you are using, or refer to the documentation provided by your database supplier.

# <span id="page-2593-1"></span>**Security exception processing**

A security exception is raised when a message flow security failure occurs during security processing in an input node or SecurityPEP node.

Security exceptions are processed in a different way from other errors on the input node. An error is typically caught on the input node and routed down the Failure terminal for error processing, but security exceptions are not processed in the same way. By default, the integration node does not allow security exceptions to be caught within the message flow, but backs the message out or returns an error (as in the case of HTTP). Security exceptions in input nodes are managed in this way to prevent a security denial of service attack filling the logs and destabilizing the system.

However, security exceptions in SecurityPEP nodes are managed in a different way. If a security operation fails in a SecurityPEP node, a security exception is raised, wrapped in a normal recoverable exception, which invokes the error handling that is provided by the message flow.

If you have designed the message flow to be in a secure area and you want to explicitly perform processing of security exceptions, you can select the **Treat Security Exceptions as normal exceptions** property on the MQInput or HTTPInput nodes. This property causes security exceptions to be processed in the same way as other exceptions in the message flow.

If you associate the Default Propagation security profile with an output or request node, the token type of the mapped or source security token must be the same as the transport default for that node; otherwise, a security exception occurs. For example, for an MQOutput node, the token type must be *Username*, for an HTTPRequest node, the token type must be *Username + Password*, and for a SOAPRequest node, the token type must be the type that is defined in either the policy set and binding or the transport binding.

For information on how to diagnose the causes of security exceptions, see ["Diagnosing security](#page-2641-1) [problems"](#page-2641-1) on page 2630.

# <span id="page-2594-0"></span>**Setting up message flow security**

Set up security on a message flow to control access based on the identity of a message passing through the message flow.

# **About this task**

You can configure the integration server to perform end-to-end processing of an identity carried in a message through a message flow. Administrators can configure security at message flow level, controlling access based on the identity flowed in a message. This security mechanism is independent of both the transport and the message format.

To set up security for a message flow, perform the tasks described in the following topics:

# **Procedure**

- 1. ["Creating](#page-2595-0) a security profile" on page 2584
- 2. ["Configuring](#page-2601-0) the extraction of an identity or security token" on page 2590
- 3. "Configuring identity [authentication](#page-2604-0) and security token validation" on page 2593
- 4. ["Configuring](#page-2614-0) identity mapping" on page 2603
- 5. "Configuring [authorization"](#page-2616-0) on page 2605
- 6. "Configuring a message flow for identity [propagation"](#page-2624-0) on page 2613
- 7. [Securing](#page-2593-0) access to external systems
- 8. ["Diagnosing](#page-2641-1) security problems" on page 2630

# **What to do next**

If the message flow is a web service implemented by using the "SOAP [nodes"](#page-822-1) on page 811, and the identity is to be taken from the ["WS-Security"](#page-2661-0) on page 2650 header tokens, you must also create appropriate ["Policy](#page-2673-0) sets" on page 2662 and bindings, then configure them on the relevant SOAP nodes (in addition to the security profile). See ["Associating](#page-2683-0) policy sets and bindings with message flows and nodes" on page [2672.](#page-2683-0)

To work with an identity, you must configure the policy sets and bindings for the relevant capabilities:

• To work with a Username and Password identity, configure the policy sets and bindings for ["Username](#page-2686-0) token [capabilities"](#page-2686-0) on page 2675.

• To work with an X.509 Certificate identity, configure the policy sets and bindings for "X.509 [certificate](#page-2688-0) token [capabilities"](#page-2688-0) on page 2677.

In the policy set binding, the Certificates mode of the X.509 certificate authentication token must be set as Trust Any (rather than Trust Store), so that the certificate is passed to the security provider defined by the security profile. Setting *Trust Store* causes the certificate to be validated in the local trust store.

- To work with a SAML assertion, configure the policy sets and bindings for "SAML token [capabilities"](#page-2691-0) on page [2680.](#page-2691-0)
- To work with an LTPA token, configure the policy sets and bindings for "LTPA token [capabilities"](#page-2695-0) on page [2684.](#page-2695-0)
- To work with a Kerberos ticket, configure the policy sets and bindings for "Kerberos token [capabilities"](#page-2693-0) on page [2682](#page-2693-0).

For more information, see Policy Sets and Policy Set Bindings editor: Authentication and Protection Tokens panel.

# <span id="page-2595-0"></span>**Creating a security profile**

You can create a security profile for use with an external security provider such as Lightweight Directory Access Protocol (LDAP) or a WS-Trust V1.3 compliant Security Token Service (STS), such as Tivoli Federated Identity Manager (TFIM) V6.2. Support is also provided for TFIM V6.1, for compatibility with previous versions of IBM App Connect Enterprise. You can also create a security profile for authenticating against credentials that are held locally in the integration server's vault.

# **About this task**

Before you can enable security on a node or a message flow, you need to create a security profile that defines the security operations that you want to perform.

You can create a security profile for use with external security providers to provide the required security enforcement and mapping. You can configure the security profile to use different security providers for different security functions; for example, you might use LDAP for authentication and WS-Trust V1.3 STS for mapping and authorization. You can also create a security profile for authenticating against credentials that are held locally in the integration server's vault, as described in ["Authenticating](#page-2608-0) incoming requests by using [credentials](#page-2608-0) stored in the vault" on page 2597.

You can create the security profile by using the Policy editor (see Security Profiles policy (SecurityProfiles)).

If you want to extract and propagate an identity without security enforcement or mapping, you can use the supplied security profile called Default Propagation. The Default Propagation profile is a predefined profile that requests only identity propagation.

To create a security profile, see:

- ["Creating](#page-2595-1) a security profile for LDAP" on page 2584
- ["Creating](#page-2599-0) a security profile for WS-Trust V1.3 (TFIM V6.2)" on page 2588
- ["Creating](#page-2600-0) a security profile for TFIM V6.1" on page 2589
- "Creating a security profile for using [locally-stored](#page-2601-1) credentials" on page 2590

# <span id="page-2595-1"></span>*Creating a security profile for LDAP*

Create a security profile for use with Lightweight Directory Access Protocol (LDAP) or Secure LDAP (LDAPS), by using the Policy editor.

# **Before you begin**

Ensure that you have an LDAP server that is LDAP Version 3 compliant, for example:

• IBM Tivoli Directory Server

- Microsoft Active Directory
- OpenLDAP.

If your LDAP directory does not permit login by unrecognized user IDs, and does not grant search access rights on the subtree, you must also set up a separate authorized login ID that the integration node can use for the search. For information on how to do this, see "Configuring [authorization](#page-2617-0) with LDAP" on page [2606](#page-2617-0) or ["Authenticating](#page-2604-1) incoming requests with LDAP" on page 2593.

*Creating a security profile*

# **About this task**

You can create a Security Profiles policy that uses LDAP for authentication, authorization, or both. The security profile ensures that each message has an authenticated ID and is authorized for the message flow.

# **Procedure**

- 1. Create a policy and choose the Security Profiles type (see ["Creating](#page-338-0) policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on page 327).
- 2. Set appropriate values for the properties (see Security Profiles policy (SecurityProfiles)).

You must enclose the LDAP URL (which contains commas) with escaped double quotation marks (\" and \") so that the URL commas are not confused with the comma separator of the value parameter.

If the LDAP URL includes an element name with a space, in this case cn=All Sales, the set of values after the -v flag must be enclosed by double quotation marks, (")

You can define the security-specific parts of the command in the following way:

a) Set the **authentication** to *LDAP*.

This ensures that the incoming identity is validated.

b) Set the **authenticationConfig** using the following syntax:

**ldap**[s]**://***server***[:***port***]/***baseDN***[?[***uid\_attr***][?[base|sub]]]**

For example:

ldap://ldap.acme.com:389/ou=sales,o=acme.com

#### **ldap:**

(Required) Fixed protocol string.

#### **s:**

(Optional) Specifies whether SSL should be used. Default is not to use SSL.

# **server:**

(Required) The name or IP address of the LDAP server to contact.

#### **port:**

(Optional) The port to connect to. Default is 389 (non-SSL). For LDAP servers with SSL enabled, the port is typically 636.

#### **baseDN**

(Required) String defining the base distinguished name (DN) of all users in the directory. If users exist in different subtrees, specify a common subtree under which a search on the username uniquely resolves to the required user entry, and set the *sub* attribute.

#### **uid\_attr:**

(Optional) String defining the attribute to which the incoming username maps, typically uid, CN, or email address. Default is *uid*.

#### **base|sub:**

(Optional) Defines whether to perform a base or subtree search. If base is defined, the authentication is faster because the DN of the user can be constructed from the *uid\_att*, *username*, and *baseDN* values. If *sub* is selected, a search must be performed before the DN can be resolved. Default is *sub*.

c) (Optional) To specify that you want the security manager to reject a user name during authentication if the user name has an empty password token, set **rejectBlankpassword** to TRUE.

The default is FALSE, which means that a user name is authenticated against the LDAP server even if it has an empty password token.

d) (Optional) To specify the way that the password is displayed in the properties folder, set **passwordValue** to one of the following values:

#### **PLAIN**

The password is displayed in the Properties folder as plain text.

#### **OBFUSCATE**

The password is displayed in the Properties folder as base64 encoding.

#### **MASK**

The password is displayed in the Properties folder as four asterisks (\*\*\*\*).

#### e) Set **authorization** to *LDAP*.

This ensures that the incoming identity is checked for group membership in LDAP.

f) Set **authorizationConfig** using the following syntax:

#### **ldap**[s]**://server[:port]/groupDN[?[member\_attr] [?[base|sub][?**[x-userBaseDN=**baseDN**, x-uid\_attr=**uid\_attr**]]]]

For example:

ldap://ldap.acme.com:389/cn=All Sales,ou=acmegroups, o=acme.com?uniquemember?sub?x-userBaseDN=ou=sales%2co=ibm.com,

#### **ldap:**

(Required) Fixed protocol string

**s:**

(Optional) Specifies whether SSL is used. Default is not to use SSL.

**server:**

(Required) The name or IP address of the LDAP server to contact.

**port:**

(Optional) The port to connect to. Default is 389 (non-SSL). For LDAP servers with SSL enabled, the port is typically 636.

#### **groupDN**

•

(Required) Fully defined distinguished name (DN) of the group in which users must be members to be granted access.

You can specify multiple group DNs by using the following formats:

|(groupDN1)(groupDN2)(groupDN3)...(groupDNn)

Authorization succeeds if the user is a member of any of the groups that are specified. For example:

ldap://ldap.acme.com:389/|(cn=UK Sales,ou=acmegroups,o=acme.com)(cn=US Sales,ou=acmegroups,o=acme.com)?uniquemember?sub?x-userBaseDN=ou=sales %2co=ibm.com,x-uid\_attr=emailaddress

• &(groupDN1)(groupDN2)(groupDN3)...(groupDNn)

Authorization succeeds if the user is a member of all the groups that are specified. For example:

```
ldap://ldap.acme.com:389/&(cn=UK Sales,ou=acmegroups,o=acme.com)(cn=US
 Sales,ou=acmegroups,o=acme.com)?uniquemember?sub?x-userBaseDN=ou=sales
%2co=ibm.com,x-uid_attr=emailaddress
```
The UNIX command line interprets the | and & characters as special characters. You must enclose multiple group DNs in double quotation marks, as shown in the following example:

```
ldap://ldap.acme.com:389/"|(cn=UK Sales,ou=acmegroups,o=acme.com)(cn=US
 Sales,ou=acmegroups,o=acme.com)"?uniquemember?sub?x-userBaseDN=ou=sales
%2co=ibm.com,x-uid_attr=emailaddress
```
#### **member\_attr:**

•

(Optional) The attribute of the group used to filter the search. Default is to look for both **member** and **uniquemember** attributes.

The following options are required only if authentication has not preceded the authorization, and if the authentication configuration string has not been specified. If the authentication configuration

string has been specified, the following parameters are ignored and those provided by the **baseDN**, **uid\_attr**, and **[base|sub]** for authentication are used instead:

#### **base|sub:**

Defines whether to perform a base or subtree search. If base is defined, the authentication is faster because the DN of the user can be constructed from uid\_att + username + baseDN. If sub is selected, a search must be performed before the DN can be resolved. Default is sub.

#### **baseDN**

String defining the base distinguished name of all users in the directory. Must be preceded by the string x-userBaseDN. Any commas in the BaseDN must be rendered as %2c.

#### **x-uid\_attr:**

String defining the attribute to which the incoming username should map, typically uid, CN, or email address. Default is uid. Must be preceded by the string x-uid\_attr.

When you submit the command from a batch (.bat) file or command (.cmd) file, if the LDAP URL includes an extension with LDAP URL "percent hex hex" escaped characters (for example, a comma replaced by %2c, or a space replaced by %20), the percent signs must be escaped from the batch interpreter with an extra percent sign (%%).

The selected group must be defined on the LDAP server, and all of the required users must be members of the group.

### <span id="page-2599-0"></span>*Creating a security profile for WS-Trust V1.3 (TFIM V6.2)*

You can create a security profile for a WS-Trust V1.3 compliant Security Token Service (STS), for example, Tivoli Federated Identity Manager (TFIM) V6.2, for any combination of the following security operations: authentication, authorization, and mapping.

*Creating a profile*

# **About this task**

To create a security profile that uses a WS-Trust V1.3 compliant STS, set the configuration parameter of a Security Profiles policy to the full URL of the STS. The URL must consist of the transport scheme, host name, port, and path. For TFIM V6.2 WS-Trust V1.3 endpoint, the path is /TrustServerWST13/ services/RequestSecurityToken. For example:

http://stsserver.mycompany.com:9080/TrustServerWST13/services/RequestSecurityToken

### **Procedure**

- 1. Create a policy and choose the Security Profiles policy type (see ["Creating](#page-338-0) policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on page 327).
- 2. Set the Mapping property to WS-Trust v1.3 STS.
- 3. Set the Mapping configuration property to the full URL of the STS.

To specify that you want the security manager to reject a user name during authentication if the user name has an empty password token, set **rejectBlankpassword** to TRUE. The default is FALSE,

which means that a user name is authenticated against the WS-Trust server even if it has an empty password token.

To specify the way that the password is displayed in the properties folder, set **passwordValue** to one of the following values:

#### **PLAIN**

The password is displayed in the Properties folder as plain text.

#### **OBFUSCATE**

The password is displayed in the Properties folder as base64 encoding.

#### **MASK**

The password is displayed in the Properties folder as four asterisks (\*\*\*\*).

If the URL specifies an address beginning with https://, an SSL secured connection is used for requests to the WS-Trust v1.3 server.

In addition to specifying the security profile URL as an address beginning with https://, you can configure the following advanced parameters, by setting integration node environment variables:

#### **MQSI\_STS\_SSL\_PROTOCOL**

The version of the SSL protocol to be used. Valid values are:

- SSL
- SSLv3

**Note:** SSLv3 is disabled by default in IBM App Connect Enterprise 12.0, because SSLv3 is no longer considered secure.

• TLS

The initial value is TLS.

#### **MQSI\_STS\_SSL\_ALLOWED\_CIPHERS**

A space-separated list of the encryption ciphers that can be used. For a list of all the cipher suites that are supported by IBM App Connect Enterprise, see the Java product information for your operating system. For operating systems that use IBM Java, see Appendix A of the IBM JSSE2 Guide: http://www.ibm.com/developerworks/java/jdk/security/60/secguides/jsse2Docs/ JSSE2RefGuide.html

#### **MQSI\_STS\_REQUEST\_TIMEOUT**

The STS request timeout, specified in seconds. The initial value is 100. For information about providing environment variables to the integration node, see "Setting up a command [environment"](#page-75-1) on [page](#page-75-1) 64.

#### **MQSI\_STS\_REQUEST\_ONBEHALFOF**

If you set this environment variable to enabled, the WS-trust requests include the optional field wst:OnBehalfOf. This field is required when the STS server is secured and needs credentials/ authentication tokens before it process the request.

If WS-Trust v1.3 STS is selected for more than one operation (for example, for authentication and mapping), the WS-Trust v1.3 server URL must be identical for all the operations, and is therefore specified only once.

#### <span id="page-2600-0"></span>*Creating a security profile for TFIM V6.1*

You can create a security profile for Tivoli Federated Identity Manager (TFIM) V6.1 for any combination of the following functions: authentication, authorization, and mapping.

### **About this task**

**Note:** Support for TFIM V6.1 is included for compatibility with previous versions of IBM App Connect Enterprise. If possible, upgrade to TFIM V6.2 and follow the instructions in ["Creating](#page-2599-0) a security profile for [WS-Trust](#page-2599-0) V1.3 (TFIM V6.2)" on page 2588.

Create a Security Profiles policy that uses TFIM V6.1, and set the configuration parameter to the URL of the TFIM server. For example: http://tfimserver.mycompany.com:9080

# **Procedure**

- 1. Create a policy and choose the Security Profiles type (see ["Creating](#page-338-0) policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on page 327).
- 2. Set the Mapping property to TFIM.
- 3. Set the Mapping configuration property to the URL of the provider, for example http:// tfimserver.mycompany.com:9080.

If the URL specifies an address beginning with https://, an SSL secured connection is used for requests to the TFIM server.

If TFIM is selected for more than one operation (for example, for authentication and mapping), the TFIM server URL must be identical for all the operations, and is therefore specified only once.

# <span id="page-2601-1"></span>*Creating a security profile for using locally-stored credentials*

You can create a security profile for authentication against credentials stored locally in the integration server's vault.

# **About this task**

Create a Security Profiles policy that uses locally-stored credentials for authentication, by completing the following steps:

# **Procedure**

- 1. Create a Security Profiles policy in a policy project (for example, SecPolicy/ BasicAuthLocal.policyxml), as described in ["Creating](#page-338-0) policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on page 327.
- 2. Set the **Authentication** property to Local.
- 3. Set the **AuthenticationConfiguration** property to the local credential alias of the credential that is stored in the integration server's vault. For example:

```
<?xml version="1.0" encoding="UTF-8"?>
<policies>
 <policy policyType="SecurityProfiles" policyName="LocalAuth"
 policyTemplate="SecurityProfiles">
 <authentication>Local</authentication>
 <authenticationConfig>LocalCredentialsAlias</authenticationConfig>
 </policy>
</policies>
```
# <span id="page-2601-0"></span>**Configuring the extraction of an identity or security token**

You can configure the SecurityPEP node or security enabled input nodes to extract the identity or security token from a message and store it in the properties tree identity fields, enabling it to be processed throughout the message flow and propagated at output or request nodes.

# **Before you begin**

Check that an appropriate security profile exists or create a new security profile. See ["Creating](#page-2595-0) a security [profile"](#page-2595-0) on page 2584.

If an input node or SecurityPEP node is associated with a profile that specifies a security operation (authentication, mapping, or authorization), or specifies propagation as enabled, the node can retrieve an identity or security token from the message bit stream.

- An MQInput node, with the Identity token type security property set to Transport default, retrieves the UserIdentifier element from the message descriptor (MQMD) and puts it into the Identity Source Token element of the Properties folder. At the same time, it sets the Identity Source Type element to username and the Identity Source Issued By element to MQMD.PutApplName (the put application name).
- An HTTPInput node, with the Identity token type security property set to Transport default, retrieves the BasicAuth header from the HTTP request, decodes it, and puts it into the Identity Source Token and Password elements in the Properties folder. At the same time, it sets the Identity Source Type element to username + Password and the Identity Source Issued By element to the HTTP header UserAgent property.
- A SOAPInput node retrieves the appropriate tokens as defined by the configured WS-Security policy sets and bindings, or (if they are not set), the transport binding determines the token type; for example, HTTP transport is BasicAuth. The SOAPInput node then populates the identity source fields in the Properties folder with the retrieved tokens. With a Kerberos policy set and bindings, the token type is a Username containing the Service Principal Name (SPN) from the Kerberos ticket.
- A SecurityPEP node, with the Identity token type property set to Current token, can use the token that has been extracted by an upstream input or SecurityPEP node and stored in the Properties folder.

In some cases, the information extracted from the transport headers is not set or is insufficient to perform authentication or authorization. For example, for authentication to occur, a Username + Password type token is required; however, with WebSphere MQ, only a username is available, which means that the incoming identity has to be trusted. However, you can increase security by applying transport-level security using WebSphere MQ Extended Security Edition.

If the transport header cannot provide the required identity credentials, the information must be provided as part of the body of the incoming message. To enable the identity information to be taken from the body of the message, you must specify the location of the information by using either the **Security** tab on the HTTP, MQ, and SCA input nodes or the **Basic** tab on the SecurityPEP node, or by configuring the required policy set and bindings WS-Security profile on the SOAP node. A SOAP node with a Kerberos policy set and bindings extracts a Username token containing the Service Principal Name (SPN) of the Kerberos ticket.

1. In **Identity Token Type**, specify the type of identity token that is in the message.

The type can have one of the following values:

- Transport Default (on the security enabled input nodes)
- Current token (on the SecurityPEP node)
- Username
- Username and password
- X.509 Certificate
- SAML assertion
- Kerberos GSS v5 AP\_REQ (on the SecurityPEP node)
- LTPA v2 token (on the SecurityPEP node)
- Universal WSSE token (on the SecurityPEP node)

On the security enabled input nodes, the default value is *Transport Default*. On the SecurityPEP node, the default value is *Current token*, which means that the token type that exists in the identity mapped or source field in the Properties folder is used.

2. In **Identity Token Location**, specify the location in the message where the identity is specified.

This string is in the form of an ESQL field reference, XPath expression, or string literal, and must resolve to a token with the type Username, Username and password, SAML assertion, Kerberos GSS v5 AP\_REQ, LTPA v2 token, or X.509 Certificate. If you use a string literal, it must be enclosed in single quotes and must not contain a period (.).

3. In **Identity Password Location**, enter the location in the message where the password is specified.

This string is in the form of an ESQL field reference, XPath expression, or string literal, and must resolve to a string containing a password. If you use a string literal, it must be enclosed in single quotes and must not contain a period (.). This option can be set only if the **Identity Token Type** is set to Username and password.

4. In **Identity IssuedBy Location**, specify a string or path expression to show where (in the message) information about the issuer of the identity is held.

This string is in the form of an ESQL field reference, XPath expression, or string literal, defining where the identity was defined. If you use a string literal, it must be enclosed in single quotes and must not contain a period (.).

If you leave this property blank on the security enabled input nodes, the transport header value is used (if there is one). For example, for MQ the MQMD.PutApplName value is used. If you leave this property blank on the SecurityPEP node, the WS-Trust request is sent to the STS without the optional Issuer element in the WS-Trust message.

5. (Optional) Ensure that all input nodes share the same information by promoting the properties to the message flow.

# **What to do next**

To enable the extraction of an identity in a security enabled input node or SecurityPEP node, select a security profile that has at least one security operation configured (authentication, mapping, or authorization) or propagation enabled:

- 1. In the IBM App Connect Enterprise Toolkit, right-click the BAR file, then click **Open with** > **BAR Editor**.
- 2. Click the **Manage and Configure** tab.
- 3. Click the flow or node on which you want to set the security profile. The properties that you can configure for the message flow or for the node are displayed in the **Properties** view.
- 4. In the **Security Profile Name** field, select a security profile.
- 5. Save the BAR file.

Alternatively, you can set a security profile on the flow or the input node by using the **mqsiapplybaroverride** command. For example:

```
mqsiapplybaroverride -b barFileName -k applicationName -m 
flowName#nodeName.securityProfileName=securityProfileName
```
For more information, see command.

# <span id="page-2604-0"></span>**Configuring identity authentication and security token validation**

You can configure a message flow to perform identity authentication or security token validation by using Lightweight Directory Access Protocol (LDAP), a WS-Trust V1.3 compliant Security Token Service (STS) such as Tivoli Federated Identity Manager (TFIM) Version 6.2, or HTTP requests. Support for TFIM V6.1 is also provided, for compatibility with previous versions of IBM App Connect Enterprise. Alternatively, you can configure a message flow or integration server to authenticate requests against credentials that are stored locally in the integration server's vault.

# **Before you begin**

Check that an appropriate security profile exists, or create a new security profile. See ["Creating](#page-2595-0) a security [profile"](#page-2595-0) on page 2584.

# **About this task**

For information about configuring authentication, see:

- ["Authenticating](#page-2604-1) incoming requests with LDAP" on page 2593
- ["Authenticating](#page-2606-0) incoming requests with WS-Trust v1.3 STS (TFIM V6.2)" on page 2595
- ["Authenticating](#page-2607-0) incoming requests with TFIM V6.1" on page 2596
- ["Authenticating](#page-2608-0) incoming requests by using credentials stored in the vault" on page 2597
- "Configuring [authentication](#page-2609-0) for all HTTP and SOAP input nodes in an independent integration server" on page [2598](#page-2609-0)
- "Providing [credentials](#page-2610-0) in HTTP requests" on page 2599

# <span id="page-2604-1"></span>*Authenticating incoming requests with LDAP*

Configure a message flow to perform identity authentication using Lightweight Directory Access Protocol (LDAP).

# **Before you begin**

Before you can configure a message flow to perform identity authentication using LDAP, you need to check that an appropriate security profile exists, or create a new security profile. See ["Creating](#page-2595-1) a security profile for [LDAP"](#page-2595-1) on page 2584.

# **About this task**

To authenticate the identity of a user or system, the integration server attempts to connect to the LDAP server using the username and password associated with the identity. To do this, the integration server needs the following information:

- To resolve the username to an LDAP entry, the integration server needs to know the base distinguished name (base DN) of the accepted login IDs. This is required to enable the integration server to differentiate between different entries with the same name.
- If the identities do not all have a common base DN, but can be uniquely resolved from a subtree, the DN can be specified in the integration server configuration. When a subtree search has been specified, the integration server must first connect to the LDAP server and search for the given username in order to obtain the full username distinguished name (DN) to be used for authentication. If your LDAP directory does not permit login of unrecognized IDs, and does not grant search access rights on the subtree, you

must set up a separate authorized login ID that the integration server can use for the search. Use the **mqsisetdbparms** command to specify a username and password. For example:

mqsisetdbparms -w *workDir*-n ldap::LDAP -u username -p password

or

mqsisetdbparms -w *workDir* -n ldap::*<servername>* -u username -p password

where *<servername>* is your base LDAP server name, for example, ldap.mydomain.com.

If you specify ldap::LDAP, it creates a default setting for the integration server, which the integration server attempts to use if you have not explicitly used the **mqsisetdbparms** command to create a login ID for a specific *<servername>*. All servers that do not have an explicit ldap::servername entry then start using the credentials in the ldap::LDAP entry. This means that any servers that were previously using anonymous bind by default will start using the details in ldap::LDAP.

The username that you specify in the **-u** parameter must be recognized by the LDAP server as a complete user name. In most cases this means that you need to specify the full DN of the user. Alternatively, by specifying a username to be anonymous, you can force the integration server to bind anonymously to this LDAP server. This might be useful if you have specified a non-anonymous bind as your default (ldap::LDAP). For example:

mqsisetdbparms -w *workDir* -n ldap::<servername> -u anonymous -p password

In this case, the value specified for *password* is ignored.

#### **Steps for enabling LDAP authentication:**

#### **Procedure**

To enable an existing message flow to perform identity authentication, use the BAR editor to select a security profile that uses LDAP for authentication.

You can set a security profile on a message flow or on individual input nodes. If no security profile is set for the input nodes, the setting is inherited from the setting on the message flow.

- a) Switch to the Integration Development perspective.
- b) In the Application Development view, right-click the BAR file and then click **Open with** > **BAR Editor**.
- c) Click the **Manage and Configure** tab.
- d) Click the flow or node on which you want to set the security profile.

The properties that you can configure for the message flow or for the node are displayed in the **Properties** view.

- e) In the **Security Profile Name** field, select a security profile that uses LDAP for authentication.
- f) Save the BAR file.

#### **What to do next**

For a SOAPInput node to use the identity in the WS-Security header (rather than an underlying transport identity) an appropriate policy set and bindings must also be defined and specified. For more information, see ["Policy](#page-2673-0) sets" on page 2662.

If the message identity does not contain enough information for authentication, the information must be taken from the message body. For example, if a password is required for authentication but the message came from IBM MQ with only a username, the password information must be taken from the message body. For more information, see ["Configuring](#page-2601-0) the extraction of an identity or security token" on page [2590](#page-2601-0).

# <span id="page-2606-0"></span>*Authenticating incoming requests with WS-Trust v1.3 STS (TFIM V6.2)*

You can configure supported message flow input nodes or SecurityPEP nodes to perform identity authentication or security token validation using a WS-Trust v1.3 compliant Security Token Service (STS), such as Tivoli Federated Identity Manager (TFIM) V6.2.

# **Before you begin**

Before you can configure identity authentication or token validation, you need to check that an appropriate security profile exists, or create a new security profile. See ["Creating](#page-2599-0) a security profile for WS-Trust V1.3 (TFIM [V6.2\)"](#page-2599-0) on page 2588.

# **About this task**

When you use a WS-Trust v1.3 STS for authentication, a request is made to the trust service with the following parameters, which control the STS processing. If you are using TFIM V6.2, the following parameters are used in the selection of the TFIM module chain:

- RequestType
- Issuer
- AppliesTo

For more information about these parameters, see[:"Authentication,](#page-2585-0) mapping, and authorization with TFIM V6.2 and [TAM"](#page-2585-0) on page 2574 .

The WS-Trust v1.3 specification, published by OASIS, is available at:

http://docs.oasis-open.org/ws-sx/ws-trust/200512/ws-trust-1.3-os.html

#### **Steps for enabling WS-Trust v1.3 authentication:**

# **Procedure**

.

To enable an existing message flow to perform authentication or token validation, use the BAR file editor to select a security profile that uses a WS-Trust v1.3 STS for authentication and to associate it with the node or message flow.

If a security profile is specified on either a message flow or a node, the profile must be available when the message flow is deployed; otherwise, a deployment error occurs.

- a) In the IBM App Connect Enterprise Toolkit, right-click the BAR file, then click **Open with** > **BAR Editor**.
- b) Click the **Manage and Configure** tab.
- c) Click the flow or node on which you want to set the security profile.

The properties that you can configure for the message flow or for the node are displayed in the **Properties** view.

- d) In the **Security Profile Name** field, select a security profile that configures WS-Trust v1.3 STS for authentication.
- e) Save the BAR file.

# **What to do next**

For a SOAPInput node to use the identity in the WS-Security header (rather than an underlying transport identity) an appropriate policy set and bindings must also be defined and specified.

If the message identity (or security token) does not contain enough information for authentication, the information must be taken from the message body. For example, if a password is required for authentication but the message came from IBM MQ with only a username, the password information must be taken from the message body. For more information, see ["Configuring](#page-2601-0) the extraction of an identity or [security](#page-2601-0) token" on page 2590.

# <span id="page-2607-0"></span>*Authenticating incoming requests with TFIM V6.1*

You can configure a message flow to perform identity authentication by using Tivoli Federated Identity Manager (TFIM) V6.1.

# **Before you begin**

Before you can configure a message flow to perform identity authentication, you need to check that an appropriate security profile exists, or create a new security profile. See ["Creating](#page-2600-0) a security profile for TFIM [V6.1"](#page-2600-0) on page 2589.

# **About this task**

**Note:** Support for TFIM V6.1 is included for compatibility with previous versions of IBM App Connect Enterprise. If possible, upgrade to TFIM V6.2 and follow the instructions in ["Authenticating](#page-2606-0) incoming requests with [WS-Trust](#page-2606-0) v1.3 STS (TFIM V6.2)" on page 2595.

When you use TFIM V6.1 for authentication, a request is made to the TFIM trust service with the following three parameters, which select the module chain:

- Issuer = Properties.IdentitySourceIssuedBy
- Applies To = The Fully Qualified Name of the Flow: <*integrationNodeName*>.<*Integration Server Name*>.<*Message Flow Name*>
- Token = Properties.IdentitySourceToken

For more information about these parameters, see ["Authentication,](#page-2583-0) mapping, and authorization with TFIM V6.1 and [TAM"](#page-2583-0) on page 2572.

For further information about how to configure TFIM, see the IBM Tivoli [Federated](http://www.ibm.com/support/knowledgecenter/SSZSXU/welcome) Identity Manager product [documentation](http://www.ibm.com/support/knowledgecenter/SSZSXU/welcome) online.

#### **Steps for enabling TFIM authentication:**

# **Procedure**

To enable an existing message flow to perform identity authentication, use the BAR editor to select a security profile that uses TFIM for authentication.

You can set a security profile on a message flow or on individual input nodes. If no security profile is set for the input nodes, the setting is inherited from the setting on the message flow.

- a) Switch to the Integration Development perspective.
- b) In the Application Development view, right-click the BAR file, then click **Open with** > **BAR Editor**.
- c) Click the **Manage and Configure** tab.
- d) Click the flow or node on which you want to set the security profile.

The properties that you can configure for the message flow or for the node are displayed in the **Properties** view.

- e) In the **Security Profile Name** field, select a security profile that uses TFIM for authentication.
- f) Save the BAR file.

#### **What to do next**

If the message identity does not contain enough information for authentication, the information must be taken from the message body. For example, if a password is required for authentication but the message came from IBM MQ with only a username, the password information must be taken from the message body. For more information, see ["Configuring](#page-2601-0) the extraction of an identity or security token" on page [2590](#page-2601-0).

# <span id="page-2608-0"></span>*Authenticating incoming requests by using credentials stored in the vault*

Implement basic authentication on incoming requests by using credentials stored locally in an independent integration server's vault.

# **About this task**

You can secure your integrations by implementing basic authentication on deployed integrations, so that incoming HTTP requests must supply a username and password, which are then authenticated against credentials that are stored in an independent integration server's vault.

# **Procedure**

To configure the authentication of incoming requests by using credentials stored in the vault, complete the following steps:

1. Create a Security Profiles policy in a Policy project (for example, SecPolicy/ BasicAuthLocal.policyxml) and configure authentication against locally stored credentials, by setting the **Authentication** property to Local and the **AuthenticationConfiguration** property to the name of a local credential alias. For example:

```
<policies>
 <policy policyType="SecurityProfiles" policyName="BasicAuthLocal"
 policyTemplate="SecurityProfiles">
 <authentication>Local</authentication>
 <authenticationConfig>LocalCredentialsAlias</authenticationConfig>
 <mapping>NONE</mapping>
 <mappingConfig></mappingConfig>
 <authorization>NONE</authorization>
 <authorizationConfig></authorizationConfig>
 <propagation>false</propagation>
 <idToPropagateToTransport>Message ID</idToPropagateToTransport>
 <transportPropagationConfig></transportPropagationConfig>
 <keyStore>Reserved for future use</keyStore>
 <trustStore>Reserved for future use</trustStore>
 <passwordValue>PLAIN</passwordValue>
 <rejectBlankpassword>false</rejectBlankpassword>
 </policy>
</policies>
```
For information about how to create a policy, see ["Creating](#page-338-0) policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on page 327.

- 2. Deploy the policy project that contains the new security profile, by using one of the following methods:
	- Add the policy project to a BAR file and deploy it
	- Copy the policy project to the integration server's overrides directory (*work\_directory*/ overrides)
- 3. Create the vault for the integration server, by using the command; for example:

mqsivault --work-dir *c:\mywrk\myaceworkdir* --create --vault-key abcd1234

For more information about creating a vault, see "Creating a vault by using the mqsivault [command"](#page-188-1) on [page](#page-188-1) 177.

4. Create the local credentials with the configured alias name in the integration server's vault, by using the command; for example:

```
mqsicredentials --work-dir c:\mywrk\myaceworkdir --create --vault-key abcd1234 --credential-
type local 
--credential-name LocalCredentialsAlias --username SecUserName --password SecPwd
```
For more information about creating security credentials, see ["Configuring](#page-188-2) encrypted credentials by using the [mqsicredentials](#page-188-2) command" on page 177.

- 5. Set the security profile to apply to the whole message flow, to a specific message flow node, or to the whole independent integration server, by completing one of the following steps:
	- Set the security profile to apply to the whole message flow by creating a BAR override, setting the security profile to {*policy\_project\_name*}:*security\_profile\_name* as a property on the message flow
	- Set the security profile to apply to a specific message flow node in either of the following ways:
		- Create a BAR override, setting the security profile to {*policy\_project\_name*}:*security\_profile\_name* as a property on the message flow node
		- Set the **Security profile** property in the **Security** tab of the appropriate message flow node. The **Security profile** property can be set on the following nodes:
			- CICSRequest
			- HTTPInput, HTTPRequest, HTTPAsyncRequest
			- IMSRequest
			- MQInput, MQOutput, MQReply
			- RESTRequest, RESTAsyncRequest
			- SAPRequest
			- SecurityPEP
			- SiebelRequest
			- SOAPInput, SOAPReply, SOAPRequest, SOAPAsyncRequest
	- Set the security profile to apply to the whole integration server, by setting the **forceServerHTTPSecurityProfile** property in the integration server's server.conf.yaml configuration file to the name of the policy, in the form {*policy\_project\_name*}:*security\_profile\_name*; for example:

forceServerHTTPSecurityProfile: '{SecPolicy}:BasicAuthLocal'

The setting specified in the **forceServerHTTPSecurityProfile** property in the server.conf.yaml file overrides any specific settings made at the level of the message flow or message flow node.

6. Restart the integration server for the changes to take effect, ensuring that you specify the vault key; for example:

**IntegrationServer** --work-dir *c:\mywrk\myaceworkdir* --vault-key abcd1234

#### **What to do next**

When the deployed message flows are invoked with security applied, any request to the flow must provide the required credentials. Failure to do so will result in an authentication error and the request will fail.

# <span id="page-2609-0"></span>*Configuring authentication for all HTTP and SOAP input nodes in an independent integration server*

Enforce authentication on all HTTP and SOAP input nodes deployed to an independent integration server.

### **About this task**

You can configure an independent integration server to enforce basic authentication on all HTTP and SOAP input nodes by setting **forceServer** properties in the server.conf.yaml configuration file:

#forceServerHTTP: false # Set true to override and force unsecured HTTP on all HTTP/SOAP input nodes deployed in this server. Defaults to false.

```
#forceServerHTTPS: false # Set true to override and force secured HTTPS on all
 HTTP/SOAP input nodes deployed in this server. Defaults to false.
#forceServerHTTPSecurityProfile: '' # Set a security profile, {<policy project
 name>}:<security profile basename>, to override and force all HTTP/SOAP transport
 # input nodes deployed in this server to apply the
 security set in the profile. Default is unset, so flow or node setting applies
```
To configure the independent integration server to enforce basic authentication on HTTP and SOAP input nodes, complete the following steps:

1. Open the server.conf.yaml configuration file for the integration server, by using a YAML editor.

If you do not have access to a YAML editor, you can edit the file by using a plain text editor; however, you must ensure that you do not include any tab characters, which are not valid in YAML and would cause your configuration to fail. If you are using a plain text editor, ensure that you use a YAML validation tool to validate the content of your file.

2. Enforce secured HTTPS on all HTTP and SOAP input nodes deployed to the integration server, by uncommenting the **forceServerHTTPS** property and setting it to true.

This setting overrides any existing authentication settings specified on the HTTP and SOAP input nodes and on the message flow.

3. Specify a security profile to apply to all HTTP and SOAP input nodes deployed to the integration server, by setting the **forceServerHTTPSecurityProfile** property to the name of the policy, in the form {*policy\_project\_name*}:*security\_profile\_name*; for example:

forceServerHTTPSecurityProfile: '{SecPolicy}:BasicAuthLocal'

The security settings in the security profile will override any security settings specified on the HTTP and SOAP input nodes and on the message flow. If this property is not set, the settings specified on the input nodes or message flow apply.

4. Restart the integration server for the changes to take effect.

# <span id="page-2610-0"></span>*Providing credentials in HTTP requests*

Use a security profile to configure HTTPRequest and SOAPRequest nodes to authenticate with a remote server.

# **About this task**

Basic authentication is a common extension in the HTTP protocol that allows a client to provide identity information to a remote web server in the form of a username and password sent in the HTTP header data. Security profiles in IBM App Connect Enterprise provide a way for message flow designers to provide these credentials without building the HTTP headers in a Compute node.

The identity that is to be propagated in the HTTP request can be provided in any of the following ways:

- If identity propagation is enabled for the selected security profile, the HTTPRequest and SOAPRequest nodes automatically pick up username and password credentials, if present, from the Properties tree. This setting is enabled for the predefined Default Propagation security profile. For more information, see "Configuring a message flow for identity [propagation"](#page-2624-0) on page 2613.
- You can configure a static username and password identity to be used, by specifying credentials with the command and the command. For information about using these commands to configure credentials, see ["Configuring](#page-188-0) encrypted security credentials" on page 177. Alternatively, you can use the **mqsisetdbparms** command. For more information, see ["Configuring](#page-2624-0) a message flow for identity [propagation"](#page-2624-0) on page 2613.

**Note:** By default, the credentials are placed in the HTTP request only in response to a 401 challenge response from the server. The response includes a list of authentication mechanisms that are supported by the remote server that is providing the requested service. The integration server selects the highest level authentication protocol from this list of authentication mechanisms based on the set of protocols

that it supports. Nodes then use this protocol for the connection. You can configure the supported protocol by using the **allowedAuthTypes** property of the ComIbmSocketConnectionManager object. You can configure the nodes to send pre-emptively by setting the **preemptiveAuthType** property. For examples of how to set these properties, see "Providing [credentials](#page-2611-0) for outbound requests by using IWA" on page [2600.](#page-2611-0)

To enable basic authentication, select an appropriate security profile for the output node or the message flow in the BAR file editor. The credentials are picked up from the following Properties tree locations if set:

```
Properties.IdentityMappedType
Properties.IdentityMappedToken
Properties.IdentityMappedPassword
```
If the mapped identity fields are not set, the credentials are picked up from the following Properties tree locations:

```
Properties.IdentitySourceType
Properties.IdentitySourceToken
Properties.IdentitySourcePassword
```
For basic authentication both a username and password are required, therefore the appropriate Type field must be set to the string usernameAndPassword. For example:

```
SET OutputRoot.Properties.IdentitySourceType='usernameAndPassword';
SET OutputRoot.Properties.IdentitySourceToken = 'myUser';
SET OutputRoot.Properties.IdentitySourcePassword = 'myPassw0rd';
SET OutputRoot.Properties.IdentitySourceIssuedBy = 'myDomain';
```
These fields are interpreted by a subsequent HTTPRequest or SOAPRequest node and converted into a basic authentication HTTP header.

You can also propagate credentials from an input message by setting a security profile which includes propagation on an input node, and then using the input node properties Identity token type, Identity Token location and Identity password location. These three properties take an XPath expression that specifies the location in the input message to retrieve the appropriate token or password from. When configured correctly, these properties place the identity information in the Properties.IdentitySourceType, Properties.IdentitySourceToken and Properties.IdentitySourcePassword fields. HTTPRequest or SOAPRequest nodes then use these values directly, with an appropriate security policy.

You can override the configuration of the security profile by selecting the build option **Override configurable property values** in the BAR file editor.

<span id="page-2611-0"></span>*Providing credentials for outbound requests by using IWA*

Set up IBM App Connect Enterprise to consume a remote service that is secured with Integrated Windows Authentication (IWA). Only IBM App Connect Enterprise running on Windows can consume an IWAsecured service.

# **Before you begin**

Your IBM App Connect Enterprise must be running on the Windows operating system. If it is running on a different operating system, an IWA-secured remote service cannot be consumed.

Your message flow must include one or more of the following nodes:

- HTTPRequest
- SOAPRequest
- RESTRequest

You cannot use the HTTPAsyncRequest, SOAPAsyncRequest, or RESTAsyncRequest nodes to consume a remote service that is secured with Integrated Windows Authentication (IWA). If your message flow includes an HTTPRequest node, you must set the **HTTP version** property to *1.1* and select *Enable HTTP/1.1 keep-alive* on the **HTTP Settings** tab in the **Properties** view of the node.

A security identity is required for outbound authentication. By default, the identity credentials of the integration node user ID (the **serviceUserId** parameter that is specified by the **mqsicreatebroker** command) is sent to the remote service to use for authentication. If you require a specific security identity to be propagated, you must set the appropriate identity credentials in the Properties tree. For more information, see "Providing [credentials](#page-2610-0) in HTTP requests" on page 2599.

# **About this task**

Use the following commands to set up and manage outbound support for the NTLM, Kerberos, SPNEGO, and SPNEGO-2 protocols, which together are referred to as Integrated Windows Authentication (IWA). By default IWA is enabled.

To consume a remote service that is secured with IWA, stop the integration node and run the following command:

```
mqsichangeproperties integrationNodeName -e integrationServerName -o
 ComIbmSocketConnectionManager
 -n allowedAuthTypes -v "PropertyValue" -f
```
Where:

- *integrationNodeName* is the name of the integration node you want to modify.
- *integrationServerName* is the name of the integration server on that integration node.
- *PropertyValue* is one of the following values:

#### *IWA*

Allow the integration node to authenticate by using any IWA protocol.

#### *NTLM*

Allow the integration node to authenticate by using the NTLM protocol.

#### *Negotiate*

Allow the integration node to authenticate by using the SPNEGO process to negotiate the use of the NTLM or Kerberos protocols.

#### *Nego2*

Allow the integration node to authenticate by using the SPNEGO-2 process to negotiate the use of the NTLM or Kerberos protocols.

#### *Basic*

Allow authentication with Basic Authentication.

#### *All*

Allow authentication with any supported protocol from this list.

#### *None*

Do not authenticate.

Multiple values can be given, separated by a semicolon or a space, and these values are not casesensitive. IBM App Connect Enterprise selects one value from the list of supported IWA protocols by the server, in the following order: Nego2, Negotiate, NTLM.

When security is enabled, the HTTPRequest and SOAPRequest nodes wait for a 401 response from the server that indicates which authentication mechanisms the server supports. The nodes then use the highest supported protocol for the connection, which is selected in the order that is listed previously. When connected, this protocol is used to authenticate pre-emptively until the flow is stopped or the allowedAuthTypes property is changed. To configure any of the protocols to be used pre-emptively, stop the integration node and run the following command:

```
mqsichangeproperties integrationNodeName -e integrationServerName -o
 ComIbmSocketConnectionManager
 -n preemptiveAuthType -v "PropertyValue" -f
```
Where:

• *integrationNodeName* is the name of the integration node you want to modify.

- *integrationServerName* is the name of the integration server on that integration node.
- *PropertyValue* is one of the following values:

#### *Basic*

Pre-emptively authenticate by using Basic Authentication.

#### *NTLM*

Pre-emptively authenticate by using the NTLM protocol.

#### *Negotiate*

Pre-emptively authenticate by using the SPNEGO process to negotiate the use of the NTLM or Kerberos protocols.

#### *Nego2*

Pre-emptively authenticate by using the SPNEGO-2 process to negotiate the use of the NTLM or Kerberos protocols.

For more advanced scenarios, the following optional configuration properties can also be used with the ComIbmSocketConnectionManager object:

#### **allowNtlmNegotiation='***TRUE***'**

Set to '*FALSE*' to prevent NTLM from being negotiated with the SPNEGO and SPNEGO-2 protocols. The default value is '*TRUE*'.

#### **negotiateMutualAuth='***FALSE***'**

Set to '*TRUE*' if you require mutual authentication when the Kerberos protocol is negotiated. The default value is '*FALSE*'.

**Note:** When IBM App Connect Enterprise is authenticating by using Kerberos, the integration node automatically generates a service principal name (SPN) for the service that is based on the host name for the request. For example, if the URL for the service is http://iib.iibservice/testservice/service1.svc the SPN is assumed to be HTTP/iib.iibservice. If the service exists at a different SPN, use the following local environment overrides to provide an explicit SPN for the service:

#### **HTTP**

```
SET OutputLocalEnvironment.Destination.HTTP.ServicePrincipalName = 'HTTP/
iib.iibservice2.com:7800';
```
#### **REST**

```
SET OutputLocalEnvironment.Destination.REST.Request.ServicePrincipalName =
'HTTP/iib.iibservice2.com:7800';
```
#### **SOAP**

SET

```
OutputLocalEnvironment.Destination.SOAP.Request.Transport.HTTP.ServicePrincipalName
= 'HTTP/iib.iibservice2.com:7800';
```
To check the current outbound authentication setting, start the integration node and run the following command:

**mqsireportproperties** *integrationNodeName* -e *integrationServerName* -o ComIbmSocketConnectionManager -r

The following output is displayed within the connector properties:

• allowedAuthTypes='*PropertyValue*'

Where *PropertyValue* is *NTLM*, *Negotiate*, *Nego2*, *None*, or *Basic*. If multiple values are set, they are separated by a semicolon.

#### **Examples**

To enable all IWA protocols, stop the integration node and run the following command:

**mqsichangeproperties** INODE -e default -o ComIbmSocketConnectionManager -n allowedAuthTypes -v "IWA" -f

To enable NTLM and Negotiate (SPNEGO) protocols, stop the integration node and run the following command:

```
mqsichangeproperties INODE -e default -o ComIbmSocketConnectionManager
 -n allowedAuthTypes -v "NTLM;Negotiate" -f
```
To disable all outbound security protocols, stop the integration node and run the following command:

**mqsichangeproperties** INODE -e default -o ComIbmSocketConnectionManager -n allowedAuthTypes -v "None" -f

# <span id="page-2614-0"></span>**Configuring identity mapping**

Configure a Security Token Service (STS), such as Tivoli Federated Identity Manager (TFIM) V6.2, to map the incoming security token and, if required, to authenticate and authorize it.

# **Before you begin**

Before you can configure a message flow to perform identity mapping, you need to check that an appropriate security profile exists, or create a new security profile. For information about security profiles, see ["Creating](#page-2595-0) a security profile" on page 2584.

# **About this task**

IBM App Connect Enterprise provides support for identity mapping (also known as identity federation) and token issuance and exchange. Identity mapping is the process of mapping an identity in one realm to another identity in a different realm. For example, you might map *User001* from the eSellers realm to *eSellerUser01* in the eShipping realm. Token issuance and exchange involves the mapping of a token of one type to a token of a different type. For example, an incoming Username and Password token from a client over MQ might be mapped into an equivalent SAML assertion, to be propagated to a web services call. Alternatively, you might exchange a SAML 1.1 assertion from a client application for an equivalent SAML 2.0 assertion for an updated backend server.

For information about configuring identity mapping with either a WS-Trust V1.3 STS (for example, TFIM V6.2) or with TFIM V6.1, see:

- ["Configuring](#page-2614-1) identity mapping with a WS-Trust V1.3 STS (TFIM V6.2)" on page 2603
- ["Configuring](#page-2615-0) identity mapping with TFIM V6.1" on page 2604

# <span id="page-2614-1"></span>*Configuring identity mapping with a WS-Trust V1.3 STS (TFIM V6.2)*

Configure a WS-Trust V1.3 compliant Security Token Service (STS), such as Tivoli Federated Identity Manager (TFIM) V6.2, to map the incoming security token and, if required, to authenticate and authorize it.

# **Before you begin**

Before you can configure a message flow to perform identity mapping, you need to check that an appropriate security profile exists, or create a new security profile. For information about security profiles, see ["Creating](#page-2595-0) a security profile" on page 2584.

# **About this task**

To configure TFIM V6.2 to map an incoming security token, you must create a custom module chain in TFIM, which performs the security operations. The TFIM configuration controls the token type that is returned from the mapping.

When you use a WS-Trust V1.3 STS for identity mapping, a request is made to the security token server with the following parameters, which control the STS processing:

• RequestType

- Issuer
- AppliesTo

If you are using TFIM V6.2, these parameters are used in the selection of the module chain.

The security manager invokes the WS-Trust v1.3 provider only once, even if it is set for additional security operations (such as authentication or authorization). As a result, when you are using TFIM V6.2, you must configure a single module chain to perform all the required authentication, mapping, and authorization operations.

When the security profile includes a mapping operation, the STS (for example, TFIM V6.2) must return a security token in its response. The STS can return the original unmodified token if no token exchange is required.

For more information about these parameters, see[:"Authentication,](#page-2585-0) mapping, and authorization with TFIM V6.2 and [TAM"](#page-2585-0) on page 2574 .

The WS-Trust v1.3 specification, published by OASIS, is available at:

http://docs.oasis-open.org/ws-sx/ws-trust/200512/ws-trust-1.3-os.html

For information on how to configure TFIM, see the IBM Tivoli [Federated](http://www.ibm.com/support/knowledgecenter/SSZSXU/welcome) Identity Manager product [documentation online](http://www.ibm.com/support/knowledgecenter/SSZSXU/welcome).

Follow these steps to enable an existing message flow to perform identity mapping.

# **Procedure**

Using the BAR editor, select a security profile that has mapping enabled.

You can set a security profile on a message flow or on individual input nodes. If no security profile is set for the input nodes, the setting is inherited from the setting on the message flow.

- a) In the IBM App Connect Enterprise Toolkit, right-click the BAR file, then click **Open with** > **BAR Editor**.
- b) Click the **Manage and Configure** tab.
- c) Click the message flow or node on which you want to set the security profile.

The properties that you can configure for the message flow or for the node are displayed in the **Properties** view.

- d) In the **Security Profile Name** field, enter the name of a security profile that has mapping enabled.
- e) Save the BAR file.

# <span id="page-2615-0"></span>*Configuring identity mapping with TFIM V6.1*

Configure Tivoli Federated Identity Manager (TFIM) V6.1 to map the incoming security token and, if required, to authenticate and authorize it.

# **Before you begin**

Before you can configure a message flow to perform identity mapping, you need to check that an appropriate security profile exists, or create a new security profile. For information about security profiles, see ["Creating](#page-2595-0) a security profile" on page 2584.

# **About this task**

**Note:** Support for TFIM V6.1 is included for compatibility with previous versions of IBM App Connect Enterprise. If possible, upgrade to TFIM V6.2 and follow the instructions in ["Configuring](#page-2614-1) identity mapping with a [WS-Trust](#page-2614-1) V1.3 STS (TFIM V6.2)" on page 2603.

To configure TFIM V6.1 to map the incoming security token, you need to create a custom module chain in TFIM, which performs the security operations. The TFIM configuration controls the token type that is returned from the mapping.

When you use TFIM for mapping, a request is made to the TFIM trust service with the following three parameters, which select the module chain:

- Issuer = Properties.IdentitySourceIssuedBy
- AppliesTo = The fully qualified name of the flow: *integrationNodeName*.*Integration Server Name*.*Message Flow Name*
- Token = Properties.IdentitySourceToken

The security manager invokes the security provider only once, even if it is set for additional security operations (such as authentication or authorization). As a result, when you are using TFIM V6.1, you must configure a single module chain to perform all the required authentication, mapping, and authorization operations.

For information on how to configure TFIM, see the IBM Tivoli [Federated](http://www.ibm.com/support/knowledgecenter/SSZSXU/welcome) Identity Manager product [documentation online](http://www.ibm.com/support/knowledgecenter/SSZSXU/welcome).

Follow these steps to enable an existing message flow to perform identity mapping.

# **Procedure**

Using the BAR editor, select a security profile that has mapping enabled.

You can set a security profile on a message flow or on individual input nodes. If no security profile is set for the input nodes, the setting is inherited from the setting on the message flow.

- a) In the IBM App Connect Enterprise Toolkit, right-click the BAR file, then click **Open with** > **BAR Editor**.
- b) Click the **Manage and Configure** tab.
- c) Click the flow or node on which you want to set the security profile.

The properties that you can configure for the message flow or for the node are displayed in the **Properties** view.

- d) In the **Security Profile Name** field, enter the name of a security profile that has mapping enabled.
- e) Save the BAR file.

# <span id="page-2616-0"></span>**Configuring authorization**

Configure the integration node to use an external security provider to authorize an identity in a message flow. You can use either Lightweight Directory Access Protocol (LDAP) or a WS-Trust V1.3 compliant Security Token Service (STS) such as Tivoli Federated Identity Manager (TFIM) V6.2. Support for TFIM V6.1 is also provided for compatibility with previous versions.

# **Before you begin**

Check that an appropriate security profile exists, or create a new security profile. See ["Creating](#page-2595-0) a security [profile"](#page-2595-0) on page 2584.

# **About this task**

For information about configuring authorization for LDAP, WS-Trust V1.3 (TFIM V6.2), or TFIM V6.1, see:

- "Configuring [authorization](#page-2617-0) with LDAP" on page 2606
- "Configuring [authorization](#page-2618-0) with a WS-Trust v1.3 STS (TFIM V6.2)" on page 2607
- "Configuring [authorization](#page-2621-0) with TFIM V6.1" on page 2610

# **What to do next**

# <span id="page-2617-0"></span>*Configuring authorization with LDAP*

This topic describes how to configure a message flow to perform authorization on an identity using Lightweight Directory Access Protocol (LDAP).

# **Before you begin**

Before you can configure a message flow to perform authorization, you need to check that an appropriate security profile exists, or create a new security profile. See ["Creating](#page-2595-1) a security profile for LDAP" on page [2584](#page-2595-1).

### **About this task**

When LDAP is used for authorization, the integration server needs to determine whether the incoming username is a member of the given group. To do this, the integration server requires the following information:

- To resolve the username to an LDAP entry, the integration server needs to know the base distinguished name (Base DN) of the accepted login IDs. This is required to enable the integration server to differentiate between different entries with the same name.
- To get an entry list from a group name, the group name must be the distinguished name of the group, not just a common name. An LDAP search is made for the group, and the username is checked by finding an entry matching the distinguished name of the user.
- If your LDAP directory does not permit login by unrecognized IDs, and does not grant search access rights on the subtree, you must set up a separate authorized login ID that the integration server can use for the search. Use the **mqsisetdbparms** command to specify a username and password:

mqsisetdbparms -w *workDir* -n ldap::LDAP -u username -p password

or

```
mqsisetdbparms -w workDir -n ldap::<servername> -u username -p password
```
where *<servername>* is your base LDAP server name. For example: ldap.mydomain.com.

If you specify ldap::LDAP, it creates a default setting for the integration server, which the integration server attempts to use if you have not explicitly used the **mqsisetdbparms** command to create a login ID for a specific *<servername>*. All servers that do not have an explicit ldap::servername entry then start using the credentials in the ldap::LDAP entry. This means that any servers that were previously using anonymous bind by default will start using the details in ldap::LDAP.

The username that you specify in the **-u** parameter must be recognized by the LDAP server as a complete user name. In most cases this means that you need to specify the full DN of the user. Alternatively, by specifying a username to be anonymous, you can force the integration server to bind anonymously to this LDAP server. This might be useful if you have specified a non-anonymous bind as your default (ldap::LDAP). For example:

mqsisetdbparms -w *workDir* -n ldap::<servername> -u anonymous -p password

In this case, the value specified for *password* is ignored.

#### **Steps for enabling LDAP authorization:**

#### **Procedure**

To enable an existing message flow to perform authorization using LDAP, use the BAR editor to select a security profile that has authorization enabled.

You can set a security profile on a message flow or on individual input nodes. If no security profile is set for the input nodes, the setting is inherited from the setting on the message flow.

a) Switch to the Integration Development perspective.

- b) In the Application Development view, right-click the BAR file and then click **Open with** > **BAR Editor**.
- c) Click the **Manage and Configure** tab.
- d) Click the flow or node on which you want to set the security profile.

The properties that you can configure for the message flow or for the node are displayed in the **Properties** view.

e) In the **Security Profile Name** field, select a security profile that uses LDAP for authorization.

f) Save the BAR file.

# **What to do next**

For a SOAPInput node to use the identity in the WS-Security header (rather than an underlying transport identity) an appropriate policy set and bindings must also be defined and specified. For more information, see ["Policy](#page-2673-0) sets" on page 2662.

# <span id="page-2618-0"></span>*Configuring authorization with a WS-Trust v1.3 STS (TFIM V6.2)*

You can configure supported message flow input nodes or SecurityPEP nodes to perform authorization of an identity or security token by using a WS-Trust v1.3 compliant Security Token Service (STS), such as Tivoli Federated Identity Manager (TFIM) V6.2.

# **Before you begin**

Before you configure a message flow to perform authorization with a WS-Trust v1.3 STS:

• Check that an appropriate security profile exists, or create a new security profile. See ["Creating](#page-2599-0) a security profile for [WS-Trust](#page-2599-0) V1.3 (TFIM V6.2)" on page 2588.

# **About this task**

The message flow security manager issues an authorization request to the WS-Trust service with the following parameters, which select the TFIM module chain to be used:

- RequestType
- Issuer
- AppliesTo

For more information about these parameters, see[:"Authentication,](#page-2585-0) mapping, and authorization with TFIM V6.2 and [TAM"](#page-2585-0) on page 2574 .

In addition to configuring IBM App Connect Enterprise to perform authorization with a WS-Trust compliant STS, you must configure TAM. For information about how to do this, see the following topics:

- ["Creating](#page-2619-0) a module chain in TFIM V6.2" on page 2608
- "Configuring TAM for [authorization](#page-2619-1) using TFIM V6.2" on page 2608

#### **Steps for enabling authorization using a WS-Trust v1.3 STS provider:**

# **Procedure**

To enable an existing message flow to enforce authorization using a WS-Trust v1.3 STS provider, use the BAR editor to select a security profile that has authorization set for that provider.

You can set a security profile on a message flow or on individual input nodes or SecurityPEP nodes. If you leave the **Security Profile** property blank, the node inherits the **Security Profile** property that is set at the message flow level. If you leave the property blank at both levels, security is turned off for the node.

a) In the IBM App Connect Enterprise Toolkit, right-click the BAR file, then click **Open with** > **BAR Editor**.

b) Click the **Manage and Configure** tab.

c) Click the flow or node on which you want to set the security profile.

The properties that you can configure for the message flow or for the node are displayed in the **Properties** view.

- d) In the **Security Profile Name** field, select a security profile that has authorization set for *WS-Trust V1.3 STS*.
- e) Save the BAR file.

# **What to do next**

For a SOAPInput node to use the token in the WS-Security header (rather than an underlying transport identity) an appropriate policy set and bindings must also be defined and specified.

The WS-Trust v1.3 specification is available at: http://docs.oasis-open.org/ws-sx/wstrust/200512/ws-trust-1.3-os.html.

<span id="page-2619-0"></span>*Creating a module chain in TFIM V6.2* This topic describes how to create a module chain in Tivoli Federated Identity Manager (TFIM) V6.2.

# **About this task**

When you use a WS-Trust v1.3 Security Token Service (STS) for authentication, authorization, or mapping (or any combination of those operations), a single WS-Trust request is made to the trust service with the required parameters, which control the STS processing.

To enable IBM App Connect Enterprise to use TFIM V6.2 for authorization, you need to configure TFIM to process the single WS-Trust request from the integration node security manager. To configure TFIM, you must create a module chain to handle the request:

# **Procedure**

- 1. Create a *Custom* module chain, and ensure that the chain performs all the actions that are specified in the integration node security profile (Authenticate, Map, Authorize).
- 2. Set the *RequestType*, *Issuer* and *AppliesTo* properties of the module chain, so that it is invoked for the requests from the security enabled input node or SecurityPEP node.

The parameters that are passed by the integration node to TFIM are shown in the table in ["Authentication,](#page-2585-0) mapping, and authorization with TFIM V6.2 and TAM" on page 2574.

# **What to do next**

If your module chain includes an authorization module, and if the module specifies TAM, you must configure TAM to process the authorization requests from TFIM. For more information about how to do this, see "Configuring TAM for [authorization](#page-2619-1) using TFIM V6.2" on page 2608.

#### <span id="page-2619-1"></span>*Configuring TAM for authorization using TFIM V6.2*

Configure Tivoli Access Manager (TAM) to enable authorization using Tivoli Federated Identity Manager (TFIM) V6.2.

### **About this task**

To configure TAM for a TFIM V6.2 TAMAuthorizationSTSModule, complete the following steps using the pdadmin utility.

# **Procedure**

1. Check that the **action group** used by the TFIM authorization module is available.

The action group used is *WebService*:

action group list

If *WebService* is not listed, create it:

action group create WebService

2. Display the **action** in the action group used by the TFIM authorization module.

The action used is *"i"*:

action list WebService

If action *"i" <label> 0* is not listed, create it. The value of *<label>* can vary:

action create i <label> 0 WebService

3. Create the Access Control List (ACL) that will be used to grant access to one or more message flows. First, create the ACL and give the administrators access to it. In this example, iv-admin is the administration group and sec\_master is the main administrator:

acl create <AclName> acl modify <AclName> set Group iv-admin TcmdbsvaBRxl[WebService]i acl modify <AclName> set User sec\_master TcmdbsvaBRxl[WebService]i

4. Grant access to all authenticated users, or specific groups, by adding them to the ACL. Grant any authenticated identity access:

acl modify <AclName> set Any-other Trx[WebService]i

To add a specific group:

acl modify <AclName> set group <GroupName> Trx[WebService]i

In these strings, each occurrence of Trx[ ] is an action, and corresponds to the value of the stsuser Action context attribute that is passed into the TAMAuthorizationSTSModule. For more information, see ["Authentication,](#page-2585-0) mapping, and authorization with TFIM V6.2 and TAM" on page 2574.

5. Create a protected object space path in TAM to correspond to the value of the stsuser ObjectName context attribute that is passed into the TAMAuthorizationSTSModule using the following command syntax:

objectspace create /<ObjectName>

For more information, see ["Authentication,](#page-2585-0) mapping, and authorization with TFIM V6.2 and TAM" on page [2574](#page-2585-0).

6. Attach the ACL to the protected object space path that you have created.

Each node in the object space inherits ACLs from its parent, and a lower level ACL can override a higher level one. Use the following command syntax to attach an ACL to a node in the object space path:

acl attach /<ObjectSpacePath> <AclName>

# <span id="page-2621-0"></span>*Configuring authorization with TFIM V6.1*

You can configure a message flow to perform authorization on an identity by using Tivoli Federated Identity Manager (TFIM) V6.1.

# **Before you begin**

Before you configure a message flow to perform authorization with TFIM V6.1:

- Check that an appropriate security profile exists, or create a new security profile. See ["Creating](#page-2600-0) a [security](#page-2600-0) profile for TFIM V6.1" on page 2589.
- Define the required users and groups in TFIM.

# **About this task**

**Note:** Support for TFIM V6.1 is included for compatibility with previous versions of IBM App Connect Enterprise. If possible, upgrade to TFIM V6.2 and follow the instructions in "Configuring [authorization](#page-2618-0) with a [WS-Trust](#page-2618-0) v1.3 STS (TFIM V6.2)" on page 2607.

The integration node security manager issues an authorization request to the TFIM trust service with the following three parameters, which select the TFIM module chain to be used:

- Issuer = Properties.IdentitySourceIssuedBy
- Applies To = The Fully Qualified Name of the Flow: <*integrationNodeName*>.<*Integration Server Name*>.<*Message Flow Name*>
- Token = Properties.IdentitySourceToken

Authorization is performed with TFIM using an instance of the TFIM AuthorizationSTSModule in the selected module chain. The TFIM AuthorizationSTSModule must be set with Mode = Other. This AuthorizationSTSModule authorizes a user by checking an Access Control List (ACL) from Tivoli Access Manager (TAM). TFIM performs the authorization check by verifying that the action "i" (invoke) has been granted in an ACL for the WebService action group.

The ACL is found starting from the root of the TAM object space using a path formed from the Authorization module **Web service protected object name** parameter, followed by the **Port Type** and **Operation Name** from the authorization request. When the integration node makes an authorization request to TFIM, the **Port Type** and **Operation Name** parameters have the following values:

- PortType:<*Message flow name*>
- Operation "MessageFlowAccess"

Therefore, the ACL is found at this location in the TAM object space:

/<WSProtectedObjectName>.<MessageFlowName>."MessageFlowAccess"

For more information about this process and the parameters, see ["Authentication,](#page-2583-0) mapping, and [authorization](#page-2583-0) with TFIM V6.1 and TAM" on page 2572.

#### **Steps for enabling TFIM authorization:**

# **Procedure**

To enable an existing message flow to perform authorization with TFIM, use the BAR editor to select a security profile that has authorization enabled.

You can set a security profile on a message flow or on individual input nodes. If no security profile is set for the input nodes, the setting is inherited from the setting on the message flow.

- a) Switch to the Integration Development perspective.
- b) In the Application Development view, right-click the BAR file, then click **Open with** > **BAR Editor**.
- c) Click the **Manage and Configure** tab.
- d) Click the flow or node on which you want to set the security profile.

The properties that you can configure for the message flow or for the node are displayed in the **Properties** view.

e) In the **Security Profile Name** field, select a security profile that has authorization enabled.

f) Save the BAR file.

# **What to do next**

For a SOAPInput node to use the identity in the WS-Security header (rather than an underlying transport identity) an appropriate policy set and bindings must also be defined and specified. For more information, see ["Policy](#page-2673-0) sets" on page 2662.

In addition to configuring IBM App Connect Enterprise to perform authorization with TFIM, you must configure TFIM and TAM. For information about how to do this, see the following topics:

- ["Creating](#page-2622-0) a module chain in TFIM V6.1" on page 2611
- "Configuring TAM for [authorization](#page-2623-0) using TFIM V6.1" on page 2612.

For further information on how to configure TFIM, see the IBM Tivoli [Federated](http://www.ibm.com/support/knowledgecenter/SSZSXU/welcome) Identity Manager product [documentation online](http://www.ibm.com/support/knowledgecenter/SSZSXU/welcome).

<span id="page-2622-0"></span>*Creating a module chain in TFIM V6.1* This topic describes how to create a module chain in Tivoli Federated Identity Manager (TFIM) V6.1.

# **About this task**

To enable IBM App Connect Enterprise to use TFIM V6.1 for authorization, you need to configure TFIM to process the security request from the message flow. To do this you need to create a module chain in TFIM to handle the request:

# **Procedure**

- 1. Create a *Custom* module chain, and ensure that the chain performs all the actions required (Authenticate, Map, Authorize).
- 2. Set the *Issuer* and *AppliesTo* properties of the module chain, so that it is invoked for the requests from the message flow.

When the integration node makes a request to TFIM, the **Port Type** and **Operation Name** parameters have the following values:

- PortType:*<Message flow name>*
- Operation "MessageFlowAccess"

The *RequestType* is always set to *Validate*.

3. To perform authorization in a module chain, add an instance of the Authorization module in *other* mode, which allows the module parameter **Web Service protected object name** to be set for the Tivoli Access Manager (TAM) configuration.

# **What to do next**

When you have created the module chain in TFIM, see "Configuring TAM for [authorization](#page-2623-0) using TFIM [V6.1"](#page-2623-0) on page 2612 for information on how to configure TAM to process authorization requests from TFIM.

<span id="page-2623-0"></span>*Configuring TAM for authorization using TFIM V6.1*

This topic describes how to configure Tivoli Access Manager (TAM) to enable authorization using Tivoli Federated Identity Manager (TFIM) V6.1.

### **About this task**

To configure TAM to process an authorization request from TFIM, complete the following steps. The examples relate to the TAM Version 6.01 pdadmin utility:

### **Procedure**

1. Check that the **action group** used by the TFIM authorization module is available.

The action group used is *WebService*:

action group list

If *WebService* is not listed, create it:

action group create WebService

2. Display the **action** in the action group used by the TFIM authorization module.

The action used is *"i"*:

action list WebService

If action *"i" <label> 0* is not listed, create it. The value of *<label>* can vary:

action create i <label> 0 WebService

3. Create the Access Control List (ACL) that will be used to grant access to one or more message flows. First, create the ACL and give the administrators access to it. In this example, iv-admin is the administration group and sec\_master is the main administrator:

```
acl create <AclName>
acl modify <AclName> set Group iv-admin TcmdbsvaBRxl[WebService]i
acl modify <AclName> set User sec_master TcmdbsvaBRxl[WebService]i
```
4. Grant access to all authenticated users, or specific groups, by adding them to the ACL. Grant any authenticated identity access:

acl modify <AclName> set Any-other Trx[WebService]i

To add a specific group:

acl modify <AclName> set group <GroupName> Trx[WebService]i

- 5. Define protected object spaces in TAM for authorization of message flows:
	- a) Create the *application container object* as the root of the protected object space.

This is the name that is used to link an instance of a TFIM AuthorizationSTSModule (within a module chain) into the TAM object space. The container object name is specified to match the **Web Service protected object name** parameter on a TFIM Authorization module.

objectspace create /<ContainerObjectName> <Description> 14

b) Create the container objects in the tree for each integration node message flow that is being authorized.

The message flow name is used by TFIM to locate a point in the TAM Object Space tree for Authorization, through the attached ACL. The message flow name is passed as the **PortType** in the WS-Trust request to TFIM. Use the following command to create the object tree node representing each flow to be authorized:

object create /<ContainerObjectName>/<FlowName> <Description> 11 ispolicyattachable yes

The **ispolicyattachable** parameter applies to all levels, so you can attach an ACL at any level.

c) Create the leaf object that represents the authorized object to grant access to the message flow.

This is the fixed string *MessageFlowAccess*, which the integration node sends to TFIM through the TFIM **OperationName** extension to the WS-Trust request. A fixed name (MessageFlowAccess) is used instead of a true operation name, because the integration node does not necessarily know at the input node which operation a flow is going to perform. The command syntax is:

object create /<ContainerObjectName>/<FlowName>/MessageFlowAccess <Description> 12 ispolicyattachable yes

where *<FlowName>* has been created in a previous step.

6. Attach the ACL to the relevant node in the protected object space tree.

Each node in the object space inherits ACLs from its parent, and a lower level ACL can override a higher level one. Use the following command syntax to attach an ACL to a node in the object space:

acl attach /<ObjectSpacePath> <AclName>

To attach an ACL to the leaf node:

acl attach /<ContainerObjectName>/<FlowName>/MessageFlowAccess <AclName>

# <span id="page-2624-0"></span>**Configuring a message flow for identity propagation**

To enable a message flow to perform identity propagation, the input nodes must extract the identity from the message flow and the output node must propagate it. If the message identity does not contain enough information for identity propagation, you can provide the identity to propagate.

### **Before you begin**

Before you can configure a message flow to perform identity propagation, you must check that an appropriate security profile exists, or create a new security profile. See ["Creating](#page-2595-0) a security profile" on page [2584](#page-2595-0).

#### **About this task**

To configure a message flow to perform identity propagation, complete the following tasks:

- 1. "Enabling identity [propagation"](#page-2625-0) on page 2614
- 2. "Providing the identity to [propagate"](#page-2625-1) on page 2614

# <span id="page-2625-0"></span>*Enabling identity propagation*

# **About this task**

An input node extracts security tokens if it is configured with a security profile at deployment time. An output node propagates an identity if it is configured with a security profile that enables propagation at deployment time.

To enable a message flow to perform identity propagation, complete the following steps.

# **Procedure**

By using the BAR editor, select a security profile that has identity propagation enabled.

You can use the Default Propagation profile, which is a predefined profile that requests only identity propagation. You can set a security profile on a message flow or on individual input and output nodes. If no security profile is set for the input and output nodes, the setting is inherited from the setting on the message flow.

- a) In the Application Development view, right-click the BAR file, then click **Open with** > **BAR Editor**.
- b) Click the **Manage and Configure** tab.
- c) Click the flow or node on which you want to set the security profile.

The properties that you can configure for the message flow or for the node are displayed in the **Properties** view.

d) In the **Security Profile Name** field, select a security profile that has identity propagation enabled.

e) Save the BAR file.

Alternatively, you can set a security profile on the flow or the input node by using the **mqsiapplybaroverride** command. For example:

```
mqsiapplybaroverride -b barFileName -k applicationName -m 
flowName#nodeName.securityProfileName=securityProfileName
```
For more information, see command.

# <span id="page-2625-1"></span>*Providing the identity to propagate*

# **About this task**

For information about the identity tokens that you can propagate with each node type, see ["Identity](#page-2591-0) and security token [propagation"](#page-2591-0) on page 2580.

If the message identity does not contain enough information for identity propagation, you can use any of the following methods to acquire the necessary information:

- Use information that is in the message body. For example, if the message comes from IBM MQ with only a Username token, and the output is an HTTPRequest node that requires a Username and password token, the password might be present in the body of the incoming message. For more information, see ["Configuring](#page-2601-0) the extraction of an identity or security token" on page 2590.
- Configure an identity mapper by using IBM Tivoli Federated Identity Manager. For more information, see the IBM Tivoli Federated Identity Manager product [documentation](http://www.ibm.com/support/knowledgecenter/SSZSXU/welcome) online.
- Use ESQL or Java to set the Mapped Identity fields in the Properties tree.
- Configure a static user name and password identity by completing the following steps:
	- 1. Run the **mqsisetdbparms** command:

**mqsisetdbparms** -w *workDir* -n *securityIDName* -u *username* -p *password*

Where *securityIDName* is a name to associate with the static user name and password identity, and *username* and *password* are the identity credentials that you want to use. For more information, see command.

2. Create a Security Profiles policy that sets the property values listed in the following table:

| Properties                          | Values         |
|-------------------------------------|----------------|
| Propagation                         | True           |
| Identifier to propagate             | Static ID      |
| Transport propagation configuration | securityIDName |

Where *securityIDName* is the name that you associated with the static user name and password identity in the **mqsisetdbparms** command.

# <span id="page-2626-1"></span>**Securing message flows by using SSL**

You can secure message flows by enabling nodes within message flows to use SSL and certificates.

After you establish a public key infrastructure (PKI) configuration for your integrations servers or integration nodes, you can use the PKI configuration within your message flows. For information on establishing a public key infrastructure, see "Setting up a public key [infrastructure"](#page-2646-1) on page 2635.

When you configure message flow nodes that make or accept TCP connections, you can set SSL encryption and certificates on those connections.

For more information about using SSL and certificates to secure your message flows, see:

- ["Configuring](#page-2626-0) JMS nodes to use to use SSL" on page 2615
- Configuring SOAPRequest and [SOAPAsyncRequest](#page-2630-1) nodes to use SSL (HTTPS)
- [Configuring](#page-2630-0) HTTPInput and HTTPReply nodes to use SSL (HTTPS)
- Securing the connection to CICS [Transaction](#page-1193-0) Server for z/OS by using SSL
- SSL and the [TCP/IP](#page-2635-0) nodes

### <span id="page-2626-0"></span>*Configuring JMS nodes to use to use SSL*

Configure your JMS nodes to work with a JMS provider that supports JMS clients that can connect by using the Secure Sockets Layer (SSL) protocol.

# **About this task**

The JMS 1.1 Specification states that JMS does not provide features for controlling or configuring message integrity or message privacy. JMS providers typically support these additional features, and provide their own administration tools to configure these services. Clients can get the appropriate security configuration as part of the administered objects that they use.

If you want to apply SSL security to the JMS connections created by the three built-in nodes JMSInput, JMSOutput, and JMSReply, check the documentation supplied by your chosen JMS provider. The configuration of the JNDI administered objects that are used by the JMS nodes is specific to each JMS provider.

The three built-in nodes JMSInput, JMSOutput, and JMSReply are referred to in this topic by the generic term JMS nodes; apply the information and instructions here to the specific type of node that you are using.

One example of a JMS provider that provides SSL support for connecting JMS clients is TIBCO Enterprise Message Service (EMS). The following sections describe the authentication model used for JMS nodes, with specific reference to TIBCO EMS, and provide information about how to connect JMS nodes to a TIBCO EMS JMS Server securely by using SSL:

- 1. "SSL [authentication](#page-2627-0) model for the JMS nodes" on page 2616
- 2. "Configuring your JMS nodes to use SSL-enabled JNDI [administered](#page-2627-1) objects" on page 2616

<span id="page-2627-0"></span>*SSL authentication model for the JMS nodes*

# **About this task**

The JMS provider TIBCO EMS supports Java clients that can use either the Java Secure Sockets Extension (JSSE) Java package, or an SSL implementation supplied by Entrust. For details about the services provided, see the documentation provided with your chosen package.

TIBCO EMS supports a number of different authentication scenarios, but JMS nodes can use only client authentication to the server. In this scenario, the TIBCO EMS server requests the client's digital certificate during an SSL handshake, and checks its issuer against the server's list of trusted Certificate Authorities. If the authority is not in the server's list, further communications are prevented with the JMS node.

Therefore, you must configure the EMS server to explicitly enable client authentication of the SSL certificates in its configuration file; configure the JNDI administered SSL JMS connection factories for the same level of support.

<span id="page-2627-1"></span>*Configuring your JMS nodes to use SSL-enabled JNDI administered objects*

# **About this task**

The JMS nodes use JNDI to look up a connection factory object that is used to create JMS connections to a TIBCO EMS server.

# **Procedure**

1. Configure the JMS node property Connection factory name to specify a pre-configured connection factory that is enabled for SSL connectivity.

Make sure that you have set the appropriate parameters in the corresponding SSL JMS connection factory definition:

- Enable client authentication
- Specify the SSL protocol in the server URL
- Set other parameters to define the support your require.

See the provider's documentation for information about how to generate this JNDI administered object:

2. Configure the JMS node property Location JNDI Bindings with the URL that points to the JNDI bindings containing the JNDI administered objects for SSL connectivity.

For TIBCO EMS , this URL takes the following format:

tibjmsnaming://*server\_name*:*ssl\_port*

- *server\_name* is the host name of the computer where the server is installed.
- *ssl\_port* is the server port for SSL connectivity; typically, this is port 7243 for a TIBCO EMS server.

3. Make the TIBCO EMS client JAR files available to the integration server to which you deploy the message flow that includes your JMS nodes.

Set the JMS Providers policy property Type 4 driver class JARs URL to point to the directory that contains the JMS provider's client JAR files and the SSL vendor's JAR files.

Some JMS providers use JSSE to implement SSL support; ensure that the following JAR files are in the jarsURL directory:

- jsse.jar
- net.jar
- jcert.jar
- tibcrypt.jar

You can find standard non-SSL client JAR files in the same location.

Refer to your JMS provider's documentation for more details on the specific JAR files that are required.

### *Configuring SOAPInput and SOAPReply nodes to use SSL (HTTPS)*

Configure the SOAP nodes to communicate with other applications that use HTTPS by creating a keystore file, and configuring the integration server or integration node to use SSL.

#### **Before you begin**

Set up a public key infrastructure (PKI) at integration server level: "Setting up a public key [infrastructure"](#page-2646-1) on page [2635.](#page-2646-1)

### **About this task**

Follow these steps to configure the SOAPInput and SOAPReply nodes to communicate with other applications using HTTP over SSL:

1. If you are using the integration node listener: Configure the [integration](#page-2628-0) node to use SSL

2. If you are using the integration server (embedded) listener: Configure an [integration](#page-2631-0) server to use SSL

If you configured your integration node and integration servers such that the integration node listener is used for some integration servers, and the integration server listener for other integration servers, you must complete step 1 for the first set of integration servers and step 2 for each integration server in the second set.

For information about which listener to use for HTTP messages, see "HTTP [listeners"](#page-806-0) on page 795.

#### <span id="page-2628-0"></span>*Configuring an integration node to use SSL*

If you want to use the integration node listener for HTTPS, configure values for the node's HTTP listener properties.

# **About this task**

Complete the following steps:

#### **Procedure**

1. Optional: If you do not want to use the default port 7083 for HTTPS messages, specify the **port** on which the integration node listens:

```
mqsichangeproperties integrationNodeName
 -b httplistener -o HTTPSConnector
```
On UNIX systems, only processes that run under a privileged user account (in most cases, root) can bind to ports lower than 1024.

For the integration node to listen on these ports, the user ID under which the integration node is started must be root.

2. Optional: Enable Client Authentication (mutual authentication):

**mqsichangeproperties** *integrationNodeName* -b httplistener -o HTTPSConnector -n ReqClientAuth -v true

- 3. Restart the integration node after you change one or more of the HTTP listener properties.
- 4. Optional: Use the following commands to display HTTP listener properties:

```
mqsireportproperties integrationNodeName -b httplistener -o AllReportableEntityNames -a 
mqsireportproperties integrationNodeName -b httplistener -o HTTPListener -a 
mqsireportproperties integrationNodeName -b httplistener -o HTTPSConnector -a
```
*Configuring an integration server to use SSL*

If you want to use the integration server listener for HTTPS, configure values for the server's HTTP listener properties.

#### **About this task**

Complete the following steps:

#### **Procedure**

1. Optional: Specify a specific port on which the integration server listens for HTTPS requests, or leave the value unset to use the next available port number.

```
mqsichangeproperties integrationNodeName
 -e integration_server_name -o HTTPSConnector
 -n explicitlySetPortNumber -v port_number
```
On UNIX systems, only processes that run under a privileged user account (in most cases, root) can bind to ports lower than 1024. For the integration server to listen on these ports, the user ID under which the integration node is started must be root.

If you do not complete this step, the first available port in the default range (7843 - 7884) is used.

2. Optional: Enable Client Authentication (mutual authentication):

```
mqsichangeproperties integrationNodeName
 -e integration_server_name -o HTTPSConnector
 -n ReqClientAuth -v true
```
3. Optional: Change the SSL protocol.

The default protocol for the HTTPInput node is TLS. Run the following command to change it to SSL. The only supported versions of **TLSProtocols** are *TLSv1.2* and *TLSv1.3*. The values are not case-sensitive. If **TLSProtocols** is set to *all*, both versions are enabled. For more information, see Integration server HTTP listener parameters (SOAP and HTTP nodes). :

```
mqsichangeproperties integrationNodeName
 -e integration_server_name -o HTTPSConnector
 -n TLSProtocols -v TLSv1.2
```
4. Restart the integration node after you change one or more of the listener properties.

5. Optional: Use the following command to display HTTPS properties:

```
mqsireportproperties integrationNodeName
 -e integration_server_name -o HTTPSConnector -r
```
# <span id="page-2630-1"></span>*Configuring SOAPRequest and SOAPAsyncRequest nodes to use SSL (HTTPS)*

Configure the SOAPRequest and SOAPAsyncRequest nodes to communicate with other applications that use HTTP over SSL.

*Configuring the nodes*

### **Procedure**

On the **HTTP Transport** page of the properties for the node, set the following properties:

- 1. In the Web Service URL property, type the URL of the web service you want to call.
- 2. Optional: Select the Enable certificate revocation list checking property.
- 3. Set other SSL properties as appropriate.

# **What to do next**

Test your configuration.

# <span id="page-2630-0"></span>*Configuring HTTPInput and HTTPReply nodes to use SSL (HTTPS)*

Enable a message flow that uses HTTPInput and HTTPReply nodes to communicate with other applications that use HTTPS.

# **Before you begin**

- Create the integration server to which you want to deploy the message flow. Follow the instructions in "Creating an [integration](#page-179-0) server" on page 168.
- Decide which HTTP Listener you want to use for HTTPS messages. For more information about which listener to use for HTTPS messages, see "HTTP [listeners"](#page-806-0) on page 795.
- Set up a public key infrastructure (PKI) to configure the keystores, truststores, passwords, and certificates to enable SSL communication. Follow the instructions in ["Setting](#page-2646-1) up a public key [infrastructure"](#page-2646-1) on page 2635. Following these instructions results in the integration server or integration node being configured for the PKI.

# **About this task**

Complete these steps to enable a message flow that uses HTTPInput and HTTPReply nodes to communicate with other applications by using HTTP over SSL (HTTPS).

# **Procedure**

1. Configure the integration server or integration node to use SSL.

Complete one of the following substeps, depending on which HTTP listener you chose to use for HTTPS messages:

- If you are using the integration node listener: Configure the [integration](#page-2631-0) node to use SSL
- If you are using the integration server listener: Configure the [integration](#page-2631-1) server to use SSL

**Note:** If you configure your integration node and integration servers such that the integration node listener is used for some integration servers, and the integration server listener for other integration servers, you must complete the first substep for the first set of integration servers and second substep for each integration server in the second set.

- 2. Create a [message](#page-2632-0) flow to use HTTPS
- 3. Test your [configuration](#page-2632-1)

<span id="page-2631-0"></span>*Configuring an integration node to use SSL*

If you want to use the integration node listener for HTTPS, configure values for the node's HTTP listener properties.

### **About this task**

Complete the following steps:

### **Procedure**

1. Optional: If you do not want to use the default port 7083 for HTTPS messages, specify the **port** on which the integration node listens:

```
mqsichangeproperties integrationNodeName
 -b httplistener -o HTTPSConnector
 -n port -v Port_to_listen_on_for_https
```
On UNIX systems, only processes that run under a privileged user account (in most cases, root) can bind to ports lower than 1024.

For the integration node to listen on these ports, the user ID under which the integration node is started must be root.

2. Optional: Enable Client Authentication (mutual authentication):

**mqsichangeproperties** *integrationNodeName* -b httplistener -o HTTPSConnector -n ReqClientAuth -v true

- 3. Restart the integration node after you change one or more of the HTTP listener properties.
- 4. Optional: Use the following commands to display HTTP listener properties:

```
mqsireportproperties integrationNodeName -b httplistener -o AllReportableEntityNames -a 
mqsireportproperties integrationNodeName -b httplistener -o HTTPListener -a 
mqsireportproperties integrationNodeName -b httplistener -o HTTPSConnector -a
```
<span id="page-2631-1"></span>*Configuring an integration server to use SSL*

If you want to use the integration server listener for HTTPS, configure values for the server's HTTP listener properties.

# **About this task**

Complete the following steps:

#### **Procedure**

1. Optional: Specify a specific port on which the integration server listens for HTTPS requests, or leave the value unset to use the next available port number.

```
mqsichangeproperties integrationNodeName
 -e integration_server_name -o HTTPSConnector
 -n explicitlySetPortNumber -v port_number
```
On UNIX systems, only processes that run under a privileged user account (in most cases, root) can bind to ports lower than 1024. For the integration server to listen on these ports, the user ID under which the integration node is started must be root.

If you do not complete this step, the first available port in the default range (7843 - 7884) is used.

2. Optional: Enable Client Authentication (mutual authentication):

```
mqsichangeproperties integrationNodeName
 -e integration_server_name -o HTTPSConnector
 -n ReqClientAuth -v true
```
3. Optional: Change the SSL protocol.

The default protocol for the HTTPInput node is TLS. Run the following command to change it to SSL. The only supported versions of **TLSProtocols** are *TLSv1.2* and *TLSv1.3*. The values are not case-sensitive. If **TLSProtocols** is set to *all*, both versions are enabled. For more information, see Integration server HTTP listener parameters (SOAP and HTTP nodes). :

```
mqsichangeproperties integrationNodeName
 -e integration_server_name -o HTTPSConnector
 -n TLSProtocols -v TLSv1.2
```
- 4. Restart the integration node after you change one or more of the listener properties.
- 5. Optional: Use the following command to display HTTPS properties:

```
mqsireportproperties integrationNodeName
 -e integration_server_name -o HTTPSConnector -r
```
<span id="page-2632-0"></span>*Creating a message flow to process HTTPS requests*

# **About this task**

You can create a simple message flow to use HTTPS by connecting an HTTPInput node to an HTTPReply node. The two most important properties to set on the HTTPInput node are:

- Path suffix for URL; for example, /\* or /testHTTPS.
- Use HTTPS.

/\* means that the HTTPInput node matches against any request that is sent to the HTTP listener on a designated port. This option is useful for testing purposes, but is not suitable for production systems.

You can now deploy the message flow to the broker. If you completed all the documented steps, message BIP3132 is written to the local system log (on Windows, the event log), stating that the HTTPS listener is started.

You can now test the system.

<span id="page-2632-1"></span>*Testing your configuration*

# **About this task**

The simplest method of confirming the correct configuration of HTTPS, is to use a Web browser to make a request to the integration node over HTTPS.

Start a Web browser and enter the following URL:

https://localhost:7083/testHTTPS

Change values in the URL to reflect the changes that you made in your broker configuration; for example, the port number. When a window is displayed and you are asked to accept the certificate, select **Yes**. The browser refreshes the window and displays an empty HTML page:

• In Mozilla browsers, the empty HTML page looks like the following example:

```
<html>   
 <body/> 
</html>
```
• In Internet Explorer, the following information is displayed:

```
XML document must have a top level element. Error processing resource
'https://localhost:7083/testHTTPS'
```
These responses mean that a blank page was returned, indicating that the setup worked correctly. To add content to the empty page, you can add a Compute node to the flow.

You can use another HTTPS client to process HTTPS requests. Read the documentation for the client to find out how to configure it to make client connections over SSL.

You can also use another HTTPS client, such as a Java or .NET client, instead of the Web browser. Depending on the type of client, you might need to export the certificate (which was created with keytool) from the keystore file that is associated with the HTTP listener. Then, import it into the keystore for the client. Read the client documentation to find out how to configure the client to make client connections over SSL.

# *Configuring the HTTPRequest and HTTPAsyncRequest nodes to use SSL (HTTPS)*

Configure the HTTPRequest or HTTPAsyncRequest nodes to communicate with other applications that use HTTP over SSL.

### **Before you begin**

Set up a public key infrastructure (PKI) at integration node level: "Setting up a public key [infrastructure"](#page-2646-1) on page [2635](#page-2646-1)

# **About this task**

This topic describes the steps that you need to follow when configuring an HTTPRequest node on a Windows system. The steps that you must follow on other operating systems are almost identical.

To enable an HTTPRequest node to communicate using HTTP over SSL, an HTTPS server application is required. The information provided in this topic shows how to use the [HTTPInput](#page-2630-0) node for SSL as the server application, but the same details also apply when you are using any other server application. You specify the appropriate SSL client Authentication key alias field (Key Alias) on the HTTPRequest node or HTTPAsyncRequest node when the server key store contains multiple certificates for the server.

Complete the following sub-tasks:

- 1. "Creating a message flow to make HTTPS [requests"](#page-2633-0) on page 2622
- 2. "Testing your [example"](#page-2634-0) on page 2623.

<span id="page-2633-0"></span>*Creating a message flow to make HTTPS requests*

#### **About this task**

The following message flow creates a generic message flow for converting an IBM MQ message into an HTTP Request:

### **Procedure**

- 1. Create a message flow with the nodes MQInput->HTTPRequest->Compute->MQOutput.
- 2. On the MQInput node, set the queue name to HTTPS.IN1 and create the IBM MQ queue.
- 3. On the MQOutput node, set the queue name to HTTPS.OUT1 and create the IBM MQ queue.
- 4. On the HTTPRequest node, set the web service URL to point to the HTTP server to call. To call the HTTPInput node, use https://localhost:7083/testHTTPS.
- 5. Optional: On the SSL settings properties tab, select Enable certificate revocation list checking.

For more information on Certificate Revocation List (CRL) checking see, Working with certificate revocation lists.

- 6. On the Advanced properties tab of the HTTPRequest node, set the **Response message location in tree** property to *OutputRoot.BLOB*.
- 7. On the Compute node, add the following ESQL code:

```
CREATE COMPUTE MODULE test_https_Compute
 CREATE FUNCTION Main() RETURNS BOOLEAN
 BEGIN
 -- CALL CopyMessageHeaders();
```

```
 CALL CopyEntireMessage();
 set OutputRoot.HTTPResponseHeader = null;
 RETURN TRUE;
 END;
 CREATE PROCEDURE CopyMessageHeaders() BEGIN
 DECLARE I INTEGER;
 DECLARE J INTEGER;
 SET I = 1;
 SET J = CARDINALITY(InputRoot.*[]);
 WHILE I < J DO
 SET OutputRoot.*[I] = InputRoot.*[I];
 SET I = I + 1;
 END WHILE;
 END;
 CREATE PROCEDURE CopyEntireMessage() BEGIN
 SET OutputRoot = InputRoot;
 END;
END MODULE;
```
# **What to do next**

The message flow is now ready to be deployed to the integration node and tested.

<span id="page-2634-0"></span>*Testing your example*

# **About this task**

To test that the example works, complete the following steps:

# **Procedure**

- 1. Follow the instructions in ["Configuring](#page-2630-0) HTTPInput and HTTPReply nodes to use SSL (HTTPS)" on page [2619](#page-2630-0), including testing the example.
- 2. Deploy the HTTPRequest message flow.
- 3. Put a message to the IBM MQ queue HTTPS.IN1.

If successful, a message appears on the output queue. If the process fails, an error appears in the local error log (which is the event log on Windows).

# *Securing the connection to CICS Transaction Server for z/OS by using SSL*

Configure the CICSRequest node to communicate with CICS Transaction Server for z/OS over the Secure Sockets Layer (SSL) protocol by updating a CICS Connection policy or the CICSRequest node to use SSL.

# **Before you begin**

Ensure that you have completed the following tasks:

- 1. The CICSRequest node does not support a separate truststore, so the keystore file must provide both personal and signer certificates. If client-authentication (CLIENTAUTH) is enabled in the TCPIPSERVICE in CICS, the IBM App Connect Enterprise keystore file must also contain a personal certificate that is trusted by CICS.
- 2. Define the COMMAREA data structure as a message set, as described in "Defining a CICS [Transaction](#page-1197-1) Server for z/OS data [structure"](#page-1197-1) on page 1186.
- 3. Configure IP InterCommunications (IPIC) protocol on CICS, as described in ["Preparing](#page-1198-0) the environment for the [CICSRequest](#page-1198-0) node" on page 1187.

# **About this task**

To configure the CICSRequest node to use SSL, complete the following steps:

- 1. For client-authenticated (CLIENTAUTH) SSL connections, CICS expects the SSL client certificate to be mapped to a RACF user ID. Therefore the SSL client certificate must be mapped to a RACF user ID before attempting to establish the SSL connection to CICS. If the client certificate is not mapped to a RACF user ID, IBM App Connect Enterprise might display a ECI\_ERR\_NO\_CICS response. You can map a client certificate to a RACF user ID by using the RACF command **RACDCERT**, which stores the client certificate in the RACF database and associates a user ID with it, or by using RACF certificate name filtering. Client certificates can be mapped one-to-one with a user ID, or a mapping from one to the other can be provided to allow a many-to-one mapping. You can achieve this mapping by using one of the following methods:
	- **Associating a client certificate with a RACF user ID**
		- a. Copy the certificate that you want to process into an MVS sequential file. The file must have variable length, blocked records (RECFM=VB), and be accessible from TSO.
		- b. Run the **RACDCERT** command in TSO by using the following syntax:

RACDCERT ADD('datasetname') TRUST [ ID(userid) ]

Where:

- *datasetname* is the name of the data set containing the client certificate.
- *userid* is the user ID to be associated with the certificate. This parameter is optional. If omitted, the certificate is associated with the user issuing the **RACDCERT** command.

When you issue the **RACDCERT** command, RACF creates a profile in the DIGTCERT class. This profile associates the certificate with the user ID. You can then use the profile to translate a certificate to a user ID without giving a password. For full details of RACF commands, see z/OS Security Server RACF Command Language Reference.

#### • **RACF certificate name filtering**

With certificate name filtering, client certificates are not stored in the RACF database. The association between one or more certificates and a RACF user ID is achieved by defining a filter rule that matches the distinguished name of the certificate owner or issuer (CA). A sample filter rule might look like the following example:

RACDCERT ID(DEPT3USR) MAP SDNFILTER (OU=DEPT1.OU=DEPT2.O=IBM.L=LOC.SP=NY.C=US)

This sample filter rule would associate user ID DEPT3USR with all certificates when the distinguished name of the certificate owner contains the organizational unit DEPT1 and DEPT2, the organization IBM, the locality LOC, the state/province NY, and the country US.

2. Turn on SSL support in the integration server by setting the CICS Server property on the CICS Connection policy.

Alternatively you can configure the CICS server property directly on the CICSRequest node.

### **What to do next**

When you have configured the integration server or the CICSRequest node to use SSL, develop a message flow that contains a CICSRequest node by following the steps in ["Developing](#page-1199-0) a message flow with a [CICSRequest](#page-1199-0) node" on page 1188.

#### <span id="page-2635-0"></span>*SSL and the TCP/IP nodes*

Configure a TCP/IP configuration to use SSL to secure connectivity to and from the TCPIP nodes.

<span id="page-2636-0"></span>*Configuring TCP/IP client nodes to use SSL*

Configure a TCP/IP configuration to use SSL to secure connectivity to and from the TCPIP client nodes.

You can create or modify TCP/IP client connections that use SSL, by creating or modifying a policy. You can specify the type of protocol, and the allowed cipher suites. By default, SSL is not enabled for any policies.

# **Before you begin**

Set up a public key infrastructure (PKI) at integration server level.

# **About this task**

Follow these steps to configure the TCPIP nodes to use SSL:

- 1. "Changing a TCP/IP client [configuration](#page-2636-1) to use SSL" on page 2625
- 2. "Creating a TCP/IP client [configuration](#page-2636-2) that uses SSL" on page 2625

<span id="page-2636-1"></span>*Changing a TCP/IP client configuration to use SSL*

# **About this task**

Use the Policy editor to change an existing TCPIP Client policy.

# **Procedure**

- 1. Set the SSL protocol property to TLS.
- 2. Leave the Cipher suites property blank so that all available cipher suites can be used.
- 3. Deploy the policy project that contains your TCPIP Client policy to the integration server where you will deploy your associated message flow.

<span id="page-2636-2"></span>*Creating a TCP/IP client configuration that uses SSL*

# **About this task**

Use the Policy editor to create a TCPIP Client policy (see ["Creating](#page-338-0) policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on page 327).

# **Procedure**

- 1. Set appropriate values for the Port number and Host name properties.
- 2. Set the SSL protocol property to TLS.
- 3. Set the Cipher suites property to a list of allowed cipher suites. For example, SSL\_RSA\_WITH\_RC4\_128\_MD5.
- 4. Deploy the policy project that contains your TCPIP Client policy to the integration server where you will deploy your associated message flow.

*Testing your configuration*

# **About this task**

Use either a TCPIPClientInput node, or a TCPIPClientOutput node to open a connection to a remote SSL server application that is listening on a TCP/IP port.

#### *Configuring TCP/IP server nodes to use SSL*

Configure a TCP/IP configuration to use SSL to secure connectivity to and from the TCPIP server nodes.

You can create or modify TCP/IP server connections that use SSL, by creating or modifying a policy. You can specify:

The type of protocol. The allowed cipher suites. A key alias. Whether a connecting client should provide authentication information. By default, SSL is not enabled for any policies.

# **About this task**

Follow these steps to configure the TCPIP nodes to use SSL:

- 1. "Changing a TCP/IP server [configuration](#page-2637-0) to use SSL" on page 2626
- 2. "Creating a TCP/IP server [configuration](#page-2637-1) that uses SSL" on page 2626

<span id="page-2637-0"></span>*Changing a TCP/IP server configuration to use SSL*

# **About this task**

Use the Policy editor to change an existing TCPIP Server policy.

# **Procedure**

- 1. Set the SSL protocol property to TLS.
- 2. Leave the Cipher suites property blank so that all available cipher suites can be used.
- 3. Deploy the policy project that contains your TCPIP Server policy to the integration server where you will deploy your associated message flow.

<span id="page-2637-1"></span>*Creating a TCP/IP server configuration that uses SSL*

# **About this task**

Use the Policy editor to create a TCPIP Server policy (see ["Creating](#page-338-0) policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on page 327).

# **Procedure**

- 1. Set the Port number property to an appropriate value.
- 2. Set the SSL protocol property to TLS.
- 3. Set the Cipher suites property to a list of allowed cipher suites, such as SSL\_RSA\_WITH\_RC4\_128\_MD5;SSL\_RSA\_WITH\_3DES\_EDE\_CBC\_SHA.
- 4. Set the SSL client authentication property to require to indicate that connecting clients must authenticate.
- 5. Deploy the policy project that contains your TCPIP Server policy to the integration server where you will deploy your associated message flow.

*Using an SSL key alias*

# **About this task**

A key alias identifies the key that is to be used for the SSL connection, if the keystore for your integration server contains more than one key. Specify the SSL key alias property on the TCPIP Server policy. The default value "" or none, means that an SSL key alias is not used. Any other string identifies the alias.

**Note:** If the keystore contains more than one key, and no key alias is defined, the Java virtual machine arbitrarily chooses a key at run time.

- 1. Create a TCPIP Server policy (see "Creating policies with the IBM App Connect [Enterprise](#page-338-0) Toolkit" on [page](#page-338-0) 327).
- 2. Set the Port number property to the port number to use to make connections.
- 3. Set the SSL protocol property to TLS.
- 4. Specify a list of cipher suites to use (such as SSL\_RSA\_WITH\_RC4\_128\_MD5;SSL\_RSA\_WITH\_3DES\_EDE\_CBC\_SHA).
- 5. Set the SSL client authentication property to require to indicate that connecting clients must authenticate.
- 6. Set the SSL key alias property to identify the key to be used.
- 7. Deploy the policy project that contains your TCPIP Server policy to the integration server where you will deploy your associated message flow.

*Testing your configuration*

# **About this task**

To test your configuration, connect an SSL-enabled client, such as another program, or a web browser, to the server port. Connection error messages, such as handshake failures, or untrusted keys, indicate that you must change the configuration.

*Client identity*

# **About this task**

If SSL client authentication is requested or required, and the client successfully authenticates, the distinguished name is present as an identity source token in the properties parser, in the tree propagated from the Open terminal at connection time. This applies only to the TCPIPServerInput node.

The IdentitySourceToken field is set to the distinguished name from the client certificate.

The IdentitySourceType field is set to the string username.

The IdentitySourceIssuedBy field is set to the issuer of the certificate presented by the client.

If SSL client authentication is requested, and the client does not provide the required credentials, the fields are set to blank.

# <span id="page-2638-0"></span>**Securing integration services by using SSL**

You can secure integration services by configuring the SOAP/HTTP binding or JavaScript client API to use SSL and certificates.

# **Before you begin**

- Create the integration server to which you want to deploy the integration service. Follow the instructions in "Creating an [integration](#page-179-0) server" on page 168.
- Decide which HTTP Listener you want to use for HTTPS messages. For information about which listener to use for HTTPS messages, see "HTTP [listeners"](#page-806-0) on page 795.
- Set up a public key infrastructure (PKI) to configure the keystores, truststores, passwords, and certificates to enable SSL communication. Follow the instructions in ["Setting](#page-2646-1) up a public key [infrastructure"](#page-2646-1) on page 2635. This results in the integration server or integration node being configured for the PKI.

# **About this task**

Secure your integration services by configuring the integration node or integration server to use the PKI and SSL, and configuring the integration service bindings to use SSL.

To secure your integration services by using SSL, complete the following steps:

- 1. Configure the integration server or integration node to use SSL.
- Complete one of the following substeps, depending on which HTTP listener you have chosen to use for HTTPS messages:
- If you are using the integration node listener: Configure the [integration](#page-2631-0) node to use SSL
- If you are using the integration server (embedded) listener: Configure the [integration](#page-2631-1) server to use [SSL](#page-2631-1)
- 2. Configure the [integration](#page-2640-0) service bindings to use SSL

### *Configuring an integration node to use SSL*

If you want to use the integration node listener for HTTPS, configure values for the node's HTTP listener properties.

# **About this task**

Complete the following steps:

# **Procedure**

1. Optional: If you do not want to use the default port 7083 for HTTPS messages, specify the **port** on which the integration node listens:

```
mqsichangeproperties integrationNodeName
 -b httplistener -o HTTPSConnector
 -n port -v Port_to_listen_on_for_https
```
On UNIX systems, only processes that run under a privileged user account (in most cases, root) can bind to ports lower than 1024.

For the integration node to listen on these ports, the user ID under which the integration node is started must be root.

2. Optional: Enable Client Authentication (mutual authentication):

```
mqsichangeproperties integrationNodeName -b httplistener -o HTTPSConnector
 -n ReqClientAuth -v true
```
- 3. Restart the integration node after you change one or more of the HTTP listener properties.
- 4. Optional: Use the following commands to display HTTP listener properties:

```
mqsireportproperties integrationNodeName -b httplistener -o AllReportableEntityNames -a 
mqsireportproperties integrationNodeName -b httplistener -o HTTPListener -a 
mqsireportproperties integrationNodeName -b httplistener -o HTTPSConnector -a
```
#### *Configuring an integration server to use SSL*

If you want to use the integration server listener for HTTPS, configure values for the server's HTTP listener properties.

# **About this task**

Complete the following steps:

#### **Procedure**

1. Optional: Specify a specific port on which the integration server listens for HTTPS requests, or leave the value unset to use the next available port number.

```
mqsichangeproperties integrationNodeName
```

```
 -e integration_server_name -o HTTPSConnector
 -n explicitlySetPortNumber -v port_number
```
On UNIX systems, only processes that run under a privileged user account (in most cases, root) can bind to ports lower than 1024. For the integration server to listen on these ports, the user ID under which the integration node is started must be root.

If you do not complete this step, the first available port in the default range (7843 - 7884) is used.

2. Optional: Enable Client Authentication (mutual authentication):

```
mqsichangeproperties integrationNodeName
 -e integration_server_name -o HTTPSConnector
 -n ReqClientAuth -v true
```
3. Optional: Change the SSL protocol.

The default protocol for the HTTPInput node is TLS. Run the following command to change it to SSL. The only supported versions of **TLSProtocols** are *TLSv1.2* and *TLSv1.3*. The values are not case-sensitive. If **TLSProtocols** is set to *all*, both versions are enabled. For more information, see Integration server HTTP listener parameters (SOAP and HTTP nodes). :

```
mqsichangeproperties integrationNodeName
 -e integration_server_name -o HTTPSConnector
 -n TLSProtocols -v TLSv1.2
```
- 4. Restart the integration node after you change one or more of the listener properties.
- 5. Optional: Use the following command to display HTTPS properties:

```
mqsireportproperties integrationNodeName
 -e integration_server_name -o HTTPSConnector -r
```
# <span id="page-2640-0"></span>*Configuring the integration service bindings to use SSL*

# **About this task**

Configure the integration service bindings to use SSL by completing the following steps:

# **Procedure**

- 1. In the IBM App Connect Enterprise Toolkit, open your integration service in the integration service editor by double-clicking **Integration Service Description** in the Application Development view.
- 2. Click the **Service** tab.

The integration service description is displayed, which includes the integration service bindings.

- 3. If you are using the SOAP/HTTP binding, then click **SOAP/HTTP Binding** and select **Use HTTPS** from the HTTP Transport properties panel.
- 4. If you are using the JavaScript client API, then click **JavaScript client API** and then select **Use HTTPS** from the Basic properties panel.

**Note:** If you are using a web browser-based JavaScript application to call the integration service, then you must select **Use HTTPS** on both the SOAP/HTTP binding and the JavaScript client API. The HTTP proxy servlet routes requests only to endpoints that use the same protocol as the web browser. The HTTP proxy servlet routes requests to both the SOAP and JavaScript client API endpoints, and so both endpoints must match the web browser protocol.

5. Save and redeploy the integration service.

# **Results**

You have configured the integration service to use SSL.

# <span id="page-2641-0"></span>**Checking the password for a resource that is used by an integration server**

To check what security credentials are set on an integration server that is connected to a remote system or database, use the **mqsireportdbparms** command.

# **About this task**

If you have an integration server that accesses external resources, you can check what security credentials are set if a security identity was created for the integration server. For more information, see "Security identities for the integration server [connecting](#page-2593-0) to external systems" on page 2582.

You can check whether a password is valid for a set of security credentials. You might want to check a password if you recently updated the password while the integration server was running, to see whether the new password is in effect.

To review the security credentials that are set for a resource that is connected to an integration serverintegration server, complete the following steps.

# **Procedure**

Run the **mqsireportdbparms** command with the work directory of the integration server that you want to check in the following format:

- If you are connecting to an SFTP data source:
- If you are connecting to a non-SFTP data source:

**mqsireportdbparms** -w *workDir userdb* -u *user\_id* -p *password*

Where the names represent:

- *workDir* is the work directory of the integration server
- *server* as the details of your SFTP connection
- *SSH\_identity* as the SSH connection name
- *userdb* as the data source name
- *user\_id* as the user ID that you want to check
- *password* as the password that you want to check is valid for the integration server

# **Results**

A result is returned that confirms whether the password that was provided is correct, or if it was incorrect. If there are no security credentials set for that integration node, then an information message is displayed.

Additionally, the command returns if the integration server was restarted after a password change, so that you know what password is valid for the integration server while it is running.

# <span id="page-2641-1"></span>**Diagnosing security problems**

This topic explains how to find out why access to a secured flow has been denied.

# **About this task**

By default, security exceptions occurring in an input node are not processed in the same way as other errors (see "Security exception [processing"](#page-2593-1) on page 2582). Security exceptions are not logged to the system event log, to prevent a security denial of service attack filling the logs and destabilizing the system.

This means that, by default, you cannot diagnose input node security exceptions in the same way as other errors. However, in a SecurityPEP node, a failing security operation causes a security exception to be

raised, wrapped in a normal recoverable exception, which invokes the error handling that is provided by the message flow.

To see what might be causing the security exceptions, you can do either of the following things:

- Select the **Treat Security Exceptions as normal exceptions** property on the input nodes.
- Use the user trace.

The following steps show you how to use the user trace to find out why access to a secured message flow has been denied:

# **Procedure**

- 1. Use the **mqsireloadsecurity** command to clear the security cache, so that the traced request goes to the security provider rather than using a result held in the cache. This ensures that the reason codes returned from the security provider are displayed in the traced exception.
- 2. Enable user trace (see "User trace [example"](#page-3041-0) on page 3030 for more information).
- 3. Resend the request that has been rejected by the security provider.
- 4. Stop the user trace.
- 5. Examine the trace information that was recorded by the user trace. This trace information contains the error codes provided by the integration server and the security provider.

# **Permitting web browsers to access deployed HTTP services by enabling Cross-Origin Resource Sharing**

You can configure IBM App Connect Enterprise to permit cross-origin requests from a web browser by enabling Cross-Origin Resource Sharing (CORS).

# **About this task**

IBM App Connect Enterprise includes full support for CORS according to the specification that is available online at [Cross-Origin](http://www.w3.org/TR/cors/) Resource Sharing. You can configure the HTTP listeners for an integration server and the HTTP listeners for an integration node so that they respond to and permit cross-origin requests from a web browser.

# **Procedure**

If you want to permit a web page that is running in a web browser to make HTTP requests to HTTP services that are deployed to IBM App Connect Enterprise, where those HTTP services are being hosted on an HTTP listener for an integration server or an HTTP listener for the integration node, complete the following steps:

1. Enable CORS on the HTTP listeners. The connectorName for the HTTP listener is HTTPConnector, and for the HTTPS listener is HTTPSConnector. If both HTTP and HTTPS are in use, you must configure the HTTP listeners for HTTP and HTTPS independently.

The following example shows how to configure the integration server HTTP listener:

```
mqsichangeproperties integrationNodeName -e integrationServerName -o connectorName -n
 corsEnabled -v true
```
The following example shows how to configure the integration node HTTP listener:

```
mqsichangeproperties integrationNodeName -b httplistener -o connectorName -n corsEnabled -v
 true
```
2. Optional: The default values for the CORS properties for the HTTP listener are permissive. All origins and HTTP methods are permitted by default. You can restrict the permitted origins and HTTP methods for cross-origin requests by configuring other CORS properties.

3. Optional: To display the currently configured CORS properties on the HTTP listener, run the following command:

For the integration server HTTP listener:

```
mqsireportproperties integrationNodeName -e integrationServerName -o connectorName -r
```
For the integration node HTTP listener:

mqsireportproperties integrationNodeName -b httplistener -o connectorName -r

### **Results**

Cross-Origin Resource Sharing is now enabled. The web page that is running in a web browser is now permitted to make HTTP requests to HTTP services that are deployed to IBM App Connect Enterprise, where those HTTP services are being hosted on an HTTP listener for an integration server or an HTTP listener for the integration node.

# **What to do next**

When CORS properties are modified on an HTTP listener for the integration server or an HTTP listener for the integration node, the changes take effect immediately. You are not required to restart any of the deployed HTTP services, the integration server, or the integration node.

Complete the following checks:

- Test the configuration by making HTTP requests from a web page that is running in a web browser to the deployed HTTP services that are being hosted on the HTTP listener that you configured.
- Check that the HTTPInput node in the message flow is called when the request is made, and that the message flow processes the request as expected.
- Check that the response that is sent through the HTTPReply node in the message flow is returned to the web page that made the request, and that the response is not dropped by the web browser.
- Check that this processing works for all the HTTP methods that the web page makes requests for.

# <span id="page-2643-0"></span>**Security for runtime components**

You must consider several security aspects when you are configuring integration nodes or integration servers running on Windows or Linux platforms.

# **Before you begin**

- Read "Security [overview"](#page-2502-1) on page 2491 for an introduction to various aspects of security.
- Refer to ["Planning](#page-28-0) for security" on page 17, which contains links to security information that you need before, during, and after installation of IBM App Connect Enterprise.

# **About this task**

Use the following list of tasks as a security checklist:

- ["Creating](#page-2644-0) user IDs" on page 2633
- ["Controlling](#page-2644-1) access to IBM App Connect Enterprise" on page 2633
- "Implementing SSL [authentication"](#page-2646-0) on page 2635

# <span id="page-2644-0"></span>**Creating user IDs**

When you plan the administration of your integration node configuration, you might have to define one or more user IDs for the tasks associated with particular roles.

# **About this task**

Some operating systems, and other products, impose restrictions on user IDs:

- On Windows systems, user IDs can be up to 12 characters long, but on Linux, UNIX, and z/OS systems, they are restricted to eight characters.
- Database products might also restrict user IDs to eight characters; for example DB2 has this restriction. If you have a mixed environment, ensure that the user IDs that you use are limited to a maximum of eight characters.
- Ensure that the case (upper, lower, or mixed) of user IDs is consistent. In some environments, uppercase and lowercase user IDs are considered the same, but in other environments, user IDs of different case are considered unique.

For example, on Windows systems, the user IDs 'tester' and 'TESTER' are identical; on Linux and UNIX systems, they are recognized as different user IDs.

• Check the validity of spaces and special characters in user IDs to ensure that, if used, these characters are accepted by all relevant systems and products that you install.

Consider the following roles:

### **Procedure**

• Administrator user IDs that can issue **mqsi\*** commands. Ensure that all these user IDs are members of the mqbrkrs group.

If you enable integration node administration security, you must set up additional authorization for user IDs for the commands listed in Commands and authorizations for administration security. For more information about integration node administration security, see ["Administration](#page-2508-1) security [overview"](#page-2508-1) on page 2497.

- On Windows only, service user IDs under which integration nodes run. For further information, see "Deciding which user account to use for the [integration](#page-2645-0) node service ID " on page [2634](#page-2645-0).
- IBM App Connect Enterprise Toolkit users.

See "Security for the IBM App Connect [Enterprise](#page-2659-0) Toolkit " on page 2648 for information about checking and securing connections from the IBM App Connect Enterprise Toolkit.

# <span id="page-2644-1"></span>**Controlling access to IBM App Connect Enterprise**

There are several factors to consider when you are deciding which users can execute App Connect Enterprise commands, and which users can control security for your resources.

# **About this task**

Although most security for App Connect Enterprise and its resources is optional, you might find it appropriate to restrict the tasks that some user IDs can perform. You can then apply greater control to monitor changes.

You can control all IBM App Connect Enterprise administration tasks by enabling administration security. You can enable administration security and specify the authorization mode, either by setting the **authorizationEnabled** and **authorizationMode** properties in the node.conf.yaml or server.conf.yaml configuration files, or by using the **mqsichangeauthmode** command. This task is described in "Enabling [administration](#page-2515-1) security" on page 2504, and is independent of the tasks described in this section.

When you are deciding which users are to perform the different tasks, consider the following steps:

# **Procedure**

- 1. "Deciding which user account to use for the [integration](#page-2645-0) node service ID " on page 2634
- 2. "Setting security on the [integration](#page-2646-2) node" on page 2635
- 3. "Securing the [integration](#page-2646-3) node registry" on page 2635

# <span id="page-2645-0"></span>**Deciding which user account to use for the integration node service ID**

# **About this task**

On a Linux or UNIX operating system, when you run the **mqsistart** command with a user ID that is a member of the mqm and mqbrkrs groups, the user ID under which you run the **mqsistart** command becomes the user ID under which the integration node process runs.

On the Windows platform, the integration node runs under a service user account. To decide which user ID to use for the service ID, answer the following questions:

# **Procedure**

- 1. Do you want the integration node to run under a Windows local account?
	- a) No: Go to the next question.
	- b) Yes: Ensure that your user ID has the following characteristics:
		- It is defined in your local domain.
		- It is a member of the mqbrkrs group.
		- Go to "Setting security on the [integration](#page-2646-2) node" on page 2635.
- 2. Do you want the integration node to run under a Windows domain account?
	- a) No: Go to the next question.
	- b) Yes: Assume that your computer named, for example, WKSTN1, is a member of a domain named DOMAIN1. When you run an integration node using, for example, DOMAIN1\user1, ensure that:
		- Your user ID has been granted the Logon as a service privilege (from the Local Security Policy).
		- DOMAIN1\user1 is a member of DOMAIN1\MyDomainGroup group, where MyDomainGroup is a domain group which you have defined on your domain controller.
		- DOMAIN1\MyDomainGroup is a member of WKSTN1\mqbrkrs.

Go to "Setting security on the [integration](#page-2646-2) node" on page 2635.

- 3. Do you want the integration node to run under theWindows built-in LocalSystem account?
	- a) Yes: Specify LocalSystem for the *-i* parameter on the **mqsicreatebroker** command.

In either case you must enter the *-a* (password) parameter on the command line, but the value entered is ignored.

# **Results**

Note that for cases one and two above, the user ID chosen must be granted the Logon as a service privilege.

This is normally done automatically by the **mqsichangeproperties** command when a service user ID is specified that does not have this privilege.

However, if you want to do this manually before running these commands, you can do this by using the Local Security Policy tool in Windows, which you can access by selecting **Control Panel** > **Performance and maintenance** > **Administrative Tools** > **Local Security Policy**.

# <span id="page-2646-2"></span>**Setting security on the integration node**

# **About this task**

If you are using the queue-based authorization mode for the integration node (*mq* mode), the local mqbrkrs group is granted access to internal queues whose names begin with the characters SYSTEM.BROKER. If you are using the file-based authorization mode, the local mqbrkrs group is granted read, write, and execute permissions on the integration node for running local mqsi commands. Ensure that user IDs requiring these permissions are members of the mqbrkrs group.

# <span id="page-2646-3"></span>**Securing the integration node registry**

# **About this task**

Integration node operation depends on the information in the integration node registry, which you must secure to guard against accidental corruption. The integration node registry is stored on the file system under the work path directory, which is specified by the MQSI\_WORKPATH environment variable. Set your operating system security options so that only user IDs that are members of the group mqbrkrs can read from or write to *integrationNodeName*/CurrentVersion and all subkeys.

# <span id="page-2646-0"></span>**Implementing SSL authentication**

Use SSL authentication to enhance security in your integration node environment.

# **About this task**

The following topics contain instructions for implementing SSL authentication:

- "Setting up a public key [infrastructure"](#page-2646-1) on page 2635
- ["Authorization](#page-2654-0) by using SSL Client Certificates" on page 2643
- ["Securing](#page-2052-0) a REST API by using HTTPS" on page 2041
- ["Securing](#page-2626-1) message flows by using SSL" on page 2615
- "Securing [integration](#page-2638-0) services by using SSL" on page 2627

# <span id="page-2646-1"></span>**Setting up a public key infrastructure**

Configure keystores, truststores, passwords, and certificates to enable SSL communication, and web services security.

# **Before you begin**

- For an overview of encryption and public key infrastructure (PKI), see "Public key [cryptography"](#page-2503-2) on page [2492.](#page-2503-2)
- Make sure you understand the purpose of certificates, keystores, and truststores; see ["Digital](#page-2504-0) [certificates"](#page-2504-0) on page 2493.
- Decide how you want to use the PKI. You can configure keystores and truststores at the following levels:
	- Integration node level (one keystore, and one truststore for each integration node).
	- Integration node listener level (one keystore and one truststore for each listener in an integration node). Integration node listeners that do not have a PKI configured use the integration node level PKI configuration.
	- Integration server level (one keystore and one truststore for each integration server). For integration servers under an integration node, if a PKI is not configured at the integration server level, the integration node level PKI configuration is used.
	- Integration server listener level (one keystore and one truststore for each listener in an integration server). Integration server listeners that do not have a PKI configured use the integration server level

PKI configuration. For integration servers under an integration node, if a PKI is not configured at either the integration server listener level or the integration server level, the integration node level PKI configuration is used.

#### **Encryption strength**

The IBM App Connect Enterprise Java runtime environment (JRE) is provided with strong but limited strength encryption. If you cannot import keys into keystores, limited strength encryption might be the cause. Either start ikeyman by using the **strmqikm** command, or download unrestricted jurisdiction policy files from IBM developer kits: Security [information](http://www.ibm.com/developerworks/java/jdk/security/index.html).

**Important:** Your country of origin might have restrictions on the import, possession, use, or re-export to another country, of encryption software. Before you download or use the unrestricted policy files, you must check the laws of your country. Check its regulations and its policies on the import, possession, use, and re-export of encryption software, to determine whether it is permitted. Note that when you apply a fix pack to an existing IBM App Connect Enterprise installation, the JVM is overwritten, including any updated policy set files. These policy set files must be restored before you restart the integration node.

IBM App Connect Enterprise currently supports up to 4096 bit keys. Larger keys require more CPU resources for encryption and decryption.

# **About this task**

This topic uses the command line tool **gsk8capicmd\_64** to create and populate keystores and truststores. The **gsk8capicmd\_64** tool is a part of the Global Secure Toolkit, supplied with IBM MQ and located in the gskit8\bin subdirectory of the IBM MQ installation directory. For example, on Windows the **gsk8capicmd\_64** tool is in the C:\Program Files\IBM\MQ\gskit8\bin directory.

The IBM App Connect Enterprise JVM also supplies other options, for example:

- A command-line tool, **keytool**.
- A graphical tool, **iKeyman**.

To create the infrastructure, complete the following tasks:

- 1. "Creating a keystore file or a [truststore"](#page-2647-0) on page 2636
- 2. Either "Creating a [self-signed](#page-2648-0) certificate for test use" on page 2637 or ["Importing](#page-2648-1) a certificate for [production](#page-2648-1) use" on page 2637
- 3. "Viewing details of a [certificate"](#page-2649-0) on page 2638
- 4. ["Extracting](#page-2649-1) a certificate" on page 2638
- 5. "Adding a signer certificate to the [truststore"](#page-2650-0) on page 2639
- 6. "Listing all [certificates](#page-2651-0) in a keystore" on page 2640
- 7. ["Configuring](#page-2651-1) PKI at integration node level" on page 2640
- 8. ["Configuring](#page-2652-0) PKI for the integration node HTTP listener" on page 2641
- 9. ["Configuring](#page-2653-0) PKI at an integration server level" on page 2642

#### <span id="page-2647-0"></span>*Creating a keystore file or a truststore*

The keystore file contains the personal certificate for the integration node or for the integration server. You can have only one personal certificate in the keystore. You can store signer certificates in the same file, or create a separate file, which is known as a truststore.

# **Procedure**

1. Set the PATH environment variable to point to the GSKit library directory. For example,

```
set PATH=C:\Program Files\IBM\MQ\gskit8\bin;C:\Program Files\IBM\MQ\gskit8\lib;%PATH%
```
2. Issue the following command:

```
gsk8capicmd_64 -keydb -create
 -db keystore_name
 [-pw password]
 -type jks
```
The *password* argument is optional. If you omit it, you are prompted to enter a password. For example:

```
gsk8capicmd_64 -keydb -create
 -db myBrokerKeystore.jks
 -type jks
A password is required to access this key database.
Please enter a password:
```
### <span id="page-2648-0"></span>*Creating a self-signed certificate for test use*

Use self-signed certificates only for testing SSL, not in production.

# **Procedure**

Enter the following command:

```
gsk8capicmd_64 -cert -create
 -db keystore_name
 [-pw password] 
 -label cert_label
 -dn "distinguished_name"
```
For example:

```
gsk8capicmd_64 -cert -create
 -db myBrokerKeystore.jks
 -label MyCert
 -dn "CN=MyBroker.Server,O=IBM,OU=ISSW,L=Hursley,C=GB"
A password is required to access this key database.
Please enter a password:
```
#### <span id="page-2648-1"></span>*Importing a certificate for production use*

Import a personal certificate from a certificate authority for production use.

# **Procedure**

Issue the following command:

```
gsk8capicmd_64 -cert -import
 -db pkcs12_file_name
 [-pw pkcs12_password]
 -label label
 -type pkcs12
 -target keystore_name
 [-target_pw keystore_password]
```
If you are going to use the keystore for inbound https connections, then ensure that you always specify a **target\_pw**, and that it matches the password required to access the key database (keystore).

For example:

```
gsk8capicmd_64 -cert -import
 -db SOAPListenerCertificate.p12
 -label soaplistener
 -type pkcs12 
 -target myBrokerKeystore.jks
 -target_pw myBrokerKpass
A password is required to access this key database.
Please enter a password:
```
# <span id="page-2649-0"></span>*Viewing details of a certificate*

View details of a certificate to verify that they are correct and appropriate for your needs.

#### **Procedure**

Issue the following command:

```
gsk8capicmd_64 -cert -details
 -db keystore_name
 [-pw password]
 -label label
```
For example:

```
gsk8capicmd_64 -cert -details
 -db myKeyStore.jks
 -label MyCert
A password is required to access this key database.
Please enter a password:
Label: MyCert
Key Size: 1024
Version: X509 V3
Serial Number: 4A D7 39 1F
Issued By: MyBroker.Server
ISSW
IBM
Hursley, GB
Subject: MyBroker.Server
ISSW
IBM
Hursley, GB
Valid From: 15 October 2018 16:00:47 o'clock BST To: 15 October 2020 16:00:47 o'
clock BST
Fingerprint: 98:5D:C4:70:A0:28:84:72:FB:F6:3A:D2:D2:F5:EE:8D:30:33:87:82
Signature Algorithm: 1.2.840.113549.1.1.4
Trust Status: enabled
```
### <span id="page-2649-1"></span>*Extracting a certificate*

Generate a copy of a self-signed certificate that you can import as a trusted (or signer certificate) into a truststore file. Use this procedure only for testing, not production.

### **About this task**

Certificates can be extracted in two formats:

- Base64-encoded ASCII data (.arm). This format is convenient for inclusion in XML messages, and transmission over the Internet.
- Binary DER data (.der).

#### **Procedure**

Issue the following command:

```
gsk8capicmd_64 -cert -extract
 -db keystore_name
 -pw keystore_passwd
 -label label
 -target file_name
 [-format ascii | binary]
```
For example:

```
gsk8capicmd_64 -cert -extract
 -db myBrokerKeystore.jks
 -pw myKeyPass
 -label MyCert 
 -target MyCert.arm
 -format ascii
```
You can then view the certificate in a text editor, such as Notepad:

| notepad MyCert.arm                                                           |
|------------------------------------------------------------------------------|
| -----BEGIN CERTIFICATE-----                                                  |
| MIICIzCCAYygAwIBAgIEStc5HzANBgkqhkiG9w0BAQQFADBWMQswCQYDVQQGEwJHQjEQMA4GA1UE |
| BxMHSHVyc2xleTEMMAoGA1UEChMDSUJNMQ0wCwYDVQQLEwRJU1NXMRgwFgYDVQQDEw9NeUJyb2tl |
| ci5TZXJ2ZXIwHhcNMDkxMDE1MTUwMDQ3WhcNMTAxMDE1MTUwMDQ3WjBWMQswCQYDVQQGEwJHQjEQ |
| MA4GA1UEBxMHSHVyc2xleTEMMAoGA1UEChMDSUJNMQ0wCwYDVQQLEwRJU1NXMRgwFgYDVQQDEw9N |
| eUJyb2tlci5TZXJ2ZXIwgZ8wDQYJKoZIhvcNAQEBBQADgY0AMIGJAoGBAMwkK5kFLwC29YsHLXlf |
| hd0CgqFeytHlI0sZesdi8hEPXKsOzs3OQta2b0GZyUbBkh4tNeUHNWE9o7Hx2/SfziPQRKUw908R |
| F/6FPaHGezRkkaLJGX3uEhjt/2+n5tOJGytnKWaWJTpzdmZ79c0XjFvO83q3yXPYjKzq8rS1iVBf |
| AgMBAAEwDQYJKoZIhvcNAQEEBQADgYEAQEjpvZkjRcg3AHqY4RWbSMtXVWFFyoHSbjymR8IdURoQ |
| DCGZ2jsv3kxQLADaCXOBYgohGJAHS7PzkQoHUCiHR0kusyuAt1MNYbhEcs+BYAzvsSz1ay4oiqCw |
| Qs3aeNLVOb9c1RyzbuKYZl0uX59GAfGVLvyk6vQ/g7wPVL4TVgc=                         |
| -----END CERTIFICATE-----                                                    |
|                                                                              |

### <span id="page-2650-0"></span>*Adding a signer certificate to the truststore*

Add a signer certificate to the truststore of an integration node or integration server.

### **About this task**

The following steps show how to add an extracted certificate as signer certificate to the truststore file. Adding the integration node self-signed certificate to an integration node or integration server truststore enables request nodes (HTTP or SOAP) to send test messages to input nodes (HTTP or SOAP) when the flows are running on the integration node or integration server.

### **Procedure**

Issue the following command:

```
gsk8capicmd_64 -cert -add
 -db truststore_name
 [-pw password]
 -label label
 -file file_name
 -format [ascii | binary]
```
For example:

```
gsk8capicmd_64 -cert -add
 -db myBrokerTruststore.jks
 -label CACert 
 -file TRUSTEDPublicCerticate.arm
 -format ascii
```
You can view details of the certificate:

```
gsk8capicmd_64 -cert -details -db myBrokerTruststore.jks -label CACert
A password is required to access this key database.
Please enter a password:
Label: CACert
Key Size: 1024
Version: X509 V3
Serial Number: 49 49 23 1B
Issued By: VSR1BK
ISSW
IBM
GB
Subject: VSR1BK
ISSW
IBM
GB
Valid From: 17 December 2008 16:04:43 o'clock GMT To: 17 December 2009 16:04:43
o'clock GMT
Fingerprint: CB:39:E7:D8:1D:C0:00:A1:3D:B1:97:69:7A:A7:77:19:6D:09:C2:A7
Signature Algorithm: 1.2.840.113549.1.1.4
Trust Status: enabled
```
<span id="page-2651-0"></span>Issue the following command:

gsk8capicmd\_64 -cert -list -db *keystore\_name*

For example:

```
gsk8capicmd_64 -cert -list
 -db myBrokerKeystore.jks
A password is required to access this key database.
Please enter a password:
Certificates in database: myBrokerKeystore.jks
 verisign class 1 public primary certification authority - g3
 verisign class 4 public primary certification authority - g3
 verisign class 1 public primary certification authority - g2
 verisign class 4 public primary certification authority - g2
 verisign class 2 public primary certification authority
 entrust.net global client certification authority
 rsa secure server certification authority
 verisign class 2 public primary certification authority - g3
 verisign class 2 public primary certification authority - g2
 verisign class 3 secure server ca
 verisign class 3 public primary certification authority
 verisign class 3 public primary certification authority - g3
 verisign class 3 public primary certification authority - g2
 thawte premium server ca
 verisign class 1 public primary certification authority
 entrust.net global secure server certification authority
 thawte personal basic ca
 thawte personal premium ca
 thawte personal freemail ca
 verisign international server ca - class 3
 thawte server ca
 entrust.net certification authority (2048)
 cacert
 entrust.net client certification authority
 entrust.net secure server certification authority
 soaplistener
 mycert
```
### <span id="page-2651-1"></span>*Configuring PKI at integration node level*

Define the integration node registry properties that identify the location, name, and password of the keystore and truststore files.

#### **About this task**

These settings are used as the default settings for the integration node HTTP listener and all embedded HTTP listeners in integration servers on the integration node. These settings can be overridden for the integration node HTTP listener (see ["Configuring](#page-2652-0) PKI for the integration node HTTP listener" on page [2641](#page-2652-0)) and for individual embedded HTTP listeners (see ["Configuring](#page-2653-0) PKI at an integration server level" on page [2642](#page-2653-0)).

1. Start the integration node:

mqsistart *integrationNodeName*

2. Display the current settings of the integration node registry properties:

```
mqsireportproperties integrationNodeName
 -o BrokerRegistry
 -r
```
3. Set the keystore property:

```
mqsichangeproperties integrationNodeName
 -o BrokerRegistry
```

```
 -n brokerKeystoreFile
 -v install_dir\MyBrokerKeystore.jks
```
4. Set the truststore property:

```
mqsichangeproperties integrationNodeName
 -o BrokerRegistry
 -n brokerTruststoreFile
```
- -v *install\_dir*\*MyBrokerTruststore.jks*
- 5. Stop the integration node:

mqsistop *integrationNodeName*

6. Set the password for the keystore:

```
mqsisetdbparms integrationNodeName
```
- -n brokerKeystore::password
- -u ignore -p *keystore\_pass*
- 7. Set the password for the truststore:

```
mqsisetdbparms integrationNodeName
 -n brokerTruststore::password
 -u ignore
 -p truststore_pass
```
8. Start the integration node:

mqsistart *integrationNodeName*

9. Display and verify the integration node registry properties:

```
mqsireportproperties integrationNodeName
 -o BrokerRegistry 
 -r
```
### <span id="page-2652-0"></span>*Configuring PKI for the integration node HTTP listener*

Define the properties for the integration node HTTP listener to identify the location, name, and password of the keystore and truststore files.

### **About this task**

These settings override any PKI configuration that is set at the integration node level. If you enable SSL on the integration node HTTP listener but do not set the following properties, then the integration node-level settings are applied, see ["Configuring](#page-2651-1) PKI at integration node level" on page 2640.

1. Start the integration node.

mqsistart *integrationNodeName*

2. Display the current settings of the integration node listener properties.

```
mqsireportproperties integrationNodeName
 -b NodeHttpListener 
 -o HTTPSConnector 
 -a
```
3. Set the keystore property.

```
mqsichangeproperties integrationNodeName
 -b NodeHttpListener 
 -o HTTPSConnector
```

```
 -n keystoreFile
```

```
 -v install_dir\MyBrokerKeystore.jks
```
4. Set the truststore property.

```
mqsichangeproperties integrationNodeName
```

```
 -b NodeHttpListener
```

```
 -o HTTPSConnector 
 -n truststoreFile
```
- -v *install\_dir*\*MyBrokerTruststore.jks*
- 5. Set the password for the keystore.

```
mqsichangeproperties integrationNodeName
 -b NodeHttpListener 
 -o HTTPSConnector
```
- -n keystorePass -v *keystore\_pass*
- 6. Set the password for the truststore.

```
mqsichangeproperties integrationNodeName
 -b NodeHttpListener 
 -o HTTPSConnector
```
- -n TruststorePassword
- -v *truststore\_pass*
- 7. Display and verify the integration node listener properties.

```
mqsireportproperties integrationNodeName
 -b NodeHttpListener 
 -o HTTPSConnector 
 -a
```
# <span id="page-2653-0"></span>*Configuring PKI at an integration server level*

Define the properties for the integration server HTTP listener to identify the location, name, and password of the keystore and truststore files.

### **About this task**

These settings override any PKI configuration that is set at the integration node level.

If you enable SSL for the integration server HTTP listener but do not set the following properties, then the integration node-level settings are applied, see ["Configuring](#page-2651-1) PKI at integration node level" on page 2640.

1. Start the integration node.

```
mqsistart integrationNodeName
```
2. Display the current settings of the ComIbmJVMManager properties.

```
mqsireportproperties integrationNodeName
 -e exec_grp_name
 -o ComIbmJVMManager 
 -r
```
3. Set the keystore property.

```
mqsichangeproperties integrationNodeName
```

```
 -e exec_grp_name
```

```
 -o ComIbmJVMManager
 -n keystoreFile
```
- -v *install\_dir*\*MyExecGrpKeystore.jks*
- 4. Set the keystore password key property. The value for this property is in the format *any\_prefix\_name*::password. This value is used to correlate the password that is defined in the **mqsisetdbparms** command.

mqsichangeproperties *integrationNodeName*

- -e *exec\_grp\_name*
- -o ComIbmJVMManager
- -n keystorePass
- -v *brokerKeystore::password*

5. Set the truststore property.

```
mqsichangeproperties integrationNodeName
```

```
 -e exec_grp_name
```
- -o ComIbmJVMManager
- -n truststoreFile -v *install\_dir*\*MyExecGrpTruststore.jks*
- 6. Set the truststore password key property. The value for this property is in the format

*any\_prefix\_name*::password. This value is used to correlate the password that is defined in the **mqsisetdbparms** command.

mqsichangeproperties *integrationNodeName*

- -e *exec\_grp\_name*
- -o ComIbmJVMManager
- -n truststorePass -v *brokerTruststore::password*
- 7. Stop the integration node.

mqsistop *integrationNodeName*

8. Set the password for the keystore.

mqsisetdbparms *integrationNodeName* -n *brokerKeystore::password*

- -u ignore
- -p *keystore\_pass*

9. Set the password for the truststore.

mqsisetdbparms *integrationNodeName* -n *brokerTruststore::password* -u ignore -p *truststore\_pass*

10. Start the integration node.

mqsistart *integrationNodeName*

11. Display and verify the ComIbmJVMManager properties.

```
mqsireportproperties integrationNodeName
 -e exec_grp_name
 -o ComIbmJVMManager 
 -r
```
For information about cipher-suite requirements (such as the cryptographic algorithm and corresponding key lengths), see the Java Secure Socket Extension (JSSE) [IBMJSSE2](http://www.ibm.com/developerworks/java/jdk/security/50/secguides/jsse2Docs/JSSE2RefGuide.html) Provider reference guide.

#### <span id="page-2654-0"></span>*Authorization by using SSL Client Certificates*

Client authentication data for SSL X509 certificates can be propagated into the local environment and used for authorization.

When you implement a message flow to use SSL authentication, you can check authenticated client certificates for authorization. When a security profile is configured for authorization and set on the input node, the data is passed to a security manager. An integration node security manager receives relevant parts of the certificate for authorization and sends it to the properties parser. During authentication, data from the identity or security token that is provided replaces the values in the properties tree identity fields. This data can be from a Basic-Auth transport header or a WS-Security token, for example. Parameter data in the certificate replaces fields in the properties tree. The following fields are reset with new data:

- The **IdentitySourceType** is set to the user name.
- The **IdentitySourceToken** is set to the subject name of the client certificate.
- The **IdentitySourceIssuedBy** is set to the issuer name of the client certificate.

When you use the SOAPInput, HTTPInput, SCAInput, or TCPIPServerInput nodes, properties tree fields contain the information from the client certificate. Propagation is not automatically enabled but when it is enabled, a certificate is processed throughout the message flow and propagated for output or request nodes. By populating the local environment, the certificate data becomes available to the rest of the message flow.

A higher level of authentication (such as Basic-Auth or WS-Security) can overwrite the properties tree. Because of missing properties tree data, you are unable to authorize the client at the input node. However, you can use a SecurityPEP node to locate authentication (or other certificate) fields in the local environment to do the authorization. You can locate client certificates by using the local variable LocalEnvironment.*input\_node\_name*.Input.TransportSecurity.ClientAuth.Certificate, where *input\_node\_name* is one of SOAP, HTTP, or TCPIP.

Different nodes access the client certificate in different ways:

• Use a SecurityPEP node for authorization of the **subject** field in a client certificate that is received by a SOAPInput node. Specify the following XPath in the identity token location property on a SecurityPEP node:

\$LocalEnvironment/SOAP/Input/TransportSecurity/ClientAuth/Certificate/Subject

For more information about the SecurityPEP node, see node.

• Use a JavaCompute node to retrieve the **issuer** field in a client certificate that is received by an HTTPInput node.

String clientCertSubject = localEnv.getFirstElementByPath("HTTP/Input/TransportSecurity/ ClientAuth/Certificate/Issuer").getValueAsString();

For more information about the JavaCompute node, see node.

• Use a Compute node to set the **subject** field of a certificate that is received by a TCPIPServerInput node.

```
SET LocalEnvironment.TCPIP.Input.TransportSecurity.ClientAuth.Certificate.Subject =
 'BROKERUSER';
```
For more information about the Compute node, see node.

#### *SSL cipher suites*

A cipher suite is a collection of algorithms that are used to encrypt data.

During SSL authentication, the client and server compare cipher suites and select the first one that they have in common. If no suitable cipher suites exist, the server returns a handshake failure alert and closes the connection.

To use SSL encryption, you need a Java Secure Socket Extension (JSSE) provider. IBM App Connect Enterprise supports the ciphers that are provided by the JSSE provider. For more information about Java security, see IBM Java [security](http://www.ibm.com/developerworks/java/jdk/security/) web page.

For a list of all the cipher suites that are supported by IBM App Connect Enterprise, see Appendix A of the IBM [JSSE2](http://www-01.ibm.com/support/knowledgecenter/SSYKE2_7.0.0/com.ibm.java.security.component.70.doc/security-component/jsse2Docs/ibmjsse2.html) Guide.

# **SSL and Kerberos support for SQL server for Linux and UNIX clients**

Connecting Microsoft SQL Server with SSL protection and Kerberos authentication to propagate user ID without the need to reenter the password multiple times.

Secure Sockets Layers (SSL) is a standard that provides confidentiality and integrity to a TCP/IP transport, such as the one that the ODBC driver uses to communicate with an SQL Server instance.

Kerberos is a protocol that is devised by MIT to allow resources to be secured through a trusted third party (The Kerberos KDC). When the protocol is implemented by Microsoft, it can be used only to secure access within a complete active directory domain.

The tasks in the following topics configure the product so that at runtime IBM App Connect Enterprise completes the following actions:

- 1. Connects to the directory server
- 2. Retrieves the TGT (Ticket-Granting Ticket)
- 3. Store the TGT in the credential cache
- 4. Update the environment to point to the credential cache
- 5. Pass control to the DataDirect driver

These tasks require the following things:

- A Linux or UNIX client machine
- An Active Directory server
- An SQL server

# <span id="page-2656-0"></span>*Configuring IBM App Connect Enterprise to connect to SQL server: Part 1*

The following task demonstrates the initial setup of the odbc.ini and krb5.conf files.

# **About this task**

These tasks are required to connect your IBM App Connect Enterprise machine to SQL server without using SSL. There are some initial tasks to configure the odbc.ini and krb5.conf files before you begin:

### **Procedure**

1. Configure the Linux or UNIX client machine to connect to the SQL server by adding the following entry to your odbc.ini file:

```
[TESTDB]
Driver=/opt/IBM/mqsi/11.0.0.n/server/ODBC/drivers/lib/UKsqls95.so
Description=DataDirect SQL Server Wire Protocol
Database=TESTDB
HostName=sqlserver.domain.company.com
PortNumber=1433
AnsiNPW=1
LoginTimeout=0
QueryTimeout=0
;# To specify a named instance of SQLServer replace the HostName and PortNumber lines with
;#HostName=sqlserver.domain.company.com\named_instance
;# To use Integrated Windows Authentication uncomment the following lines.
;#AuthenticationMethod=9
;#Domain=domain.company.com
```
In this example:

- *TESTDB* is the name of a database.
- *sqlserver.domain.company.com* is the address of your SQL server.
- *1433* is the port number of your SQL server.

To use a named instance instead of a port number, comment out the PortNumber property and change HostName to HostName=*sqlserver.domain.company.com\named\_instance*

If your SQL server host uses Integrated Windows Authentication, uncomment and configure the final 2 lines in the example.

- 2. If you have not already done so, join the SQL server host machine to the Windows Active Directory domain.
- 3. Create a sample message flow that connects to the database and set up the **mqsisetdbparms** parameters and associated permissions in the SQL server as you would a normal ODBC connection. Now test that this initial setup works correctly.

### **What to do next**

Now that these initial steps are complete, you must re-edit the odbc.ini as described in the next task.

### <span id="page-2657-0"></span>*Configuring IBM App Connect Enterprise to connect to SQL server with Kerberos: Part 2*

The following task demonstrates the next steps in enabling Kerberos support for SQL server.

### **Before you begin**

You must complete the steps in the previous task: ["Configuring](#page-2656-0) IBM App Connect Enterprise to connect to SQL [server:](#page-2656-0) Part 1" on page 2645

# **About this task**

Now that the initial steps are complete, you must re-edit the odbc.ini file, and begin that next set of steps:

### **Procedure**

1. Update the previous entry that you made to the odbc.ini file with the following changes:

```
[TESTDB]
Driver=/opt/IBM/mqsi/11.0.0.n/server/ODBC/drivers/lib/UKsqls95.so
Description=DataDirect SQL Server Wire Protocol
Database=TESTDB
HostName=sqlserver.ad.domain.company.com
PortNumber=1433
AnsiNPW=1
LoginTimeout=0
QueryTimeout=0
AuthenticationMethod=4
GSSClient=libgssapi_krb5.so
```
In this example:

- *TESTDB* is the name of a database.
- *sqlserver.ad.domain.company.com* is the address of your SQL server in the Active Directory domain.
- *1433* is the port number of your SQL server.
- *libgssapi\_krb5.so* is an existing Kerberos implementation on the system that is present and available through the library path. On AIX, use the following format: *GSSClient=libgssapi\_krb5.a(libgssapi\_krb5.a.so)*
- 2. Update the Kerberos configuration file, krb5.conf, on the Linux or UNIX machine.

You can typically find the file in /etc or /etc/krb5. Add the following entries to the configuration file:

```
[libdefaults]
 default_realm = AD.DOMAIN.COMPANY.COM
 default_tkt_enctypes = rc4-hmac
 default_tgs_enctypes = rc4-hmac
[realms]
 AD.DOMAIN.COMPANY.COM = {
 kdc = adserver.ad.domain.company.com:88
 default_domain = ad.domain.company.com
 }
[domain_realm]
 .domain.company.com = AD.DOMAIN.COMPANY.COM
```
where the Kerberos realm is your Active Directory domain name, which you must specify in upper case. kdc=adserver.ad.domain.company.com is the name of your host that you are running the Key Distribution Center for the Kerberos realm.

3. Use the **kinit** *username* command, where *username* is the user name that will be used to connect to the SQL server, to test that the krb5.conf file is set up to acquire a Ticket Granting Ticket for the user name.

4. Ensure that a Service Principal Name (SPN) for the SQL Server service is registered in the Active Directory.

On starting, the SQL Service database engine normally attempts to register an SPN but if the SPN has not already been registered, issue the **setspn** command on the Active Directory, as in the following example:

```
 setspn -S MSSQLSvc/sqlserver.ad.domain.company.com:1433 windowsDomain\accountName
```
where sqlserver.ad.domain.company.com:1433 is the address and port number of your SQL server.

- 5. Open SQL Server Management Studio, and grant SQL Server login permission to the domain user on the server and on the database that you specified in the odbc.ini file in a previous step.
- 6. Run the following commands in a broker console on the Linux or UNIX client machine:

```
mqsisetdbparms ACENODE -n odbc::TESTDB -u kerberos::username@AD.DOMAIN.COMPANY.COM -p
 N0chang3
mqsichangeproperties ACENODE -e integration_server -o ComIbmJVMMangaer -n kerberosConfigFile
 -v /location_of_krb_config_file/krb.conf
```
where *username* is the domain user, and *AD.DOMAIN.COMPANY.COM* is the address of your Kerberos realm.

7. Run the flow from ["Configuring](#page-2656-0) IBM App Connect Enterprise to connect to SQL server: Part 1" on page [2645](#page-2656-0) again. The broker now connects to SQL Server using the Kerberos ticket.

# **What to do next**

Now that these steps are complete, you must continue to the next task as an administrator on your SQL Server machine.

# *Configuring IBM App Connect Enterprise to connect to SQL Server with Kerberos and SSL support: Part 3*

The following task demonstrates the next steps in enabling SSL support for SQL server.

# **Before you begin**

You must complete the steps in the previous tasks: ["Configuring](#page-2656-0) IBM App Connect Enterprise to connect to SQL [server:](#page-2656-0) Part 1" on page 2645 and ["Configuring](#page-2657-0) IBM App Connect Enterprise to connect to SQL server with [Kerberos:](#page-2657-0) Part 2" on page 2646. You must have administrator privileges on your SQL server machine.

# **About this task**

Now that the initial steps are complete, you must log in as an administrator on your SQL Server machine to complete that next set of steps.

The following set of certificates are needed:

- 1. A certificate for the SQL Server.
- 2. A certificate for IBM App Connect Enterprise

**Note:** These certificates cannot be self-signed certificates, they must be issued by a trusted authority. Create a temporary certificate authority for development purposes if necessary, using openssl or lightweight CA software. You must ensure that the certificates match the machine names.

*Complete the following steps.*

- 1. Open the Microsoft Management Console as an administrator on your SQL server machine.
- 2. Go to **File** > **Add/Remove snap in** and select **Certificates** > **Computer Account** > **Local Computer**.
- 3. Optional: (Complete this step only if you are using a local certificate authority). Expand the **Trusted Root Certification Authorities** folder.
- 4. Optional: (Complete this step only if you are using a local certificate authority). Right-click the open folder and select **All Tasks** > **import**. Browse and select your certificate authority root certificate cacert.pem, and import it to Trusted Root Certification Authorities.
- 5. Expand the **Personal** folder.
- 6. Right-click the open folder and select **All Tasks** > **import**. Browse and select the private key and certificate for the server as provided by the certificate authority , and import it to Personal.
- 7. Right-click on the newly imported *sqlserver.domain.company.com* certificate, and select **All Tasks** > **Manage Private Keys**
- 8. Open the SQL Server Configuration Manager, and select **SQL Server Services**.
- 9. Double-click the **SQL Server** entry and copy the **Account Name**.
- <span id="page-2659-1"></span>10. Switch back to the Microsoft Management Console **Certificates** dialog and complete the following steps:and add the **Account Name** that you copied in the previous step, and search on the local machine.
	- a) Click **Add**.
	- b) Paste the **Account Name** that you copied in step "9" on page [2648](#page-2659-1)
	- c) Click **Check Names**.
	- d) Click **OK**.
	- e) Enable the account **Full Control** on the private keys.
	- f) Click **OK**.
- 11. Switch back to the SQL Server Configuration Manager, and expand **SQL Server and Network Configuration.**
- 12. Right-click **Protocols for** *SQLServer* where *SQLServer* is the name you have used throughout these tasks, and select **Properties**.

Open the **Certificate** tab.

- 13. Select the imported certificate from the drop-down box.
- 14. Select the **Flags** tab, and set **Force Encryption** to Yes.
- 15. Restart the SQL Server from the **SQL Services** window.
- 16. Update the odbc.ini file again to add the following configuration:

EncryptionMethod=1 TrustStore=/path/to/certificates/cacert.pem

17. Rerun the test application.

# <span id="page-2659-0"></span>**Security for the IBM App Connect Enterprise Toolkit**

What to consider when you set up security for the IBM App Connect Enterprise Toolkit.

If administration security is enabled for a local integration node, the user ID that is used to run the IBM App Connect Enterprise Toolkit is passed to the integration node and used for authorization. For a remote integration node, the connection must be made using a web user ID, which is assigned to a role. For more information, see ["Managing](#page-2521-0) web user accounts" on page 2510.

If a user ID is a member of the group mqbrkrs, it has full permissions to act on all resources; for more information, see "Permissions for [administrators"](#page-2533-0) on page 2522. For information about authorizations for administration applications, see Tasks and authorizations for administration security.

# <span id="page-2660-0"></span>**Routing requests through an HTTP proxy server that has authentication enabled**

You can send requests through an HTTP proxy server that requires authentication, by using the **mqsisetdbparms** command to specify credentials on the httpproxy:: resource name.

# **About this task**

You can configure the following message flow nodes to route requests through an HTTP proxy server, by setting the **HTTP(S) proxy location** parameter:

- HTTPAsyncRequest
- HTTPRequest
- RESTAsyncRequest
- RESTRequest
- SalesforceRequest
- SOAPAsyncRequest
- SOAPRequest

If the HTTP proxy server requires authentication, you can provide the user name and password by specifying the httpproxy:: resource name through the **mqsisetdbparms** command.

**Note:** A message flow can provide the proxy authentication user name and password through the ProxyConnectHeaders property in the local environment for HTTPS requests, or the Proxy-Authorization header for HTTP requests. If these are present in the flow, they take precedence over values set by the **mqsisetdbparms** command; this applies to the HTTP, REST, and SOAP nodes listed above, but not to the SalesforceRequest node.

# **Procedure**

Follow these steps to enable a message flow node to route requests through an HTTP proxy server:

- 1. Specify the URL of the proxy server in the **HTTP(S) proxy location** parameter of the node.
- 2. If the HTTP proxy server requires authentication through a user name and password, use the **mqsisetdbparms** command to provide these credentials on the httpproxy:: resource name.

You can set the resource name to apply to either an HTTP proxy with a specified host name, in the form httpproxy::*proxy\_hostname*, or to any HTTP proxy, by specifying httpproxy::HTTPPROXY. If you set the resource name to apply to specific HTTP proxy server, the *proxy\_hostname* must match the hostname of the configured proxy, without the port.

For example, use the following command to associate a user name and password with a connection to a specified HTTP proxy server (in this example, *myProxyHostname*):

**mqsisetdbparms** -w c:\workdir\ACEServ1 -n httpproxy::myProxyHostname -u myUserID -p myPassword

Alternatively, use the following command to specify the credentials to be used as a default, for connecting to any HTTP proxy server that does not have a matching host name:

```
mqsisetdbparms -w c:\workdir\ACEServ1 -n httpproxy::HTTPPROXY -u myProxyUsername -p
 myProxyPassword
```
3. If you add or modify the credentials by using the **mqsisetdbparms** command, you must restart the integration server for the changes to take effect.

For more information, see command.

# <span id="page-2661-0"></span>**WS-Security**

Web Services Security (WS-Security) describes enhancements to SOAP messaging to provide quality of protection through message integrity, message confidentiality, and single message authentication. WS-Security mechanisms can be used to accommodate a wide variety of security models and encryption technologies.

WS-Security is a message-level standard that is based on securing SOAP messages through XML digital signature, confidentiality through XML encryption, and credential propagation through security tokens. The web services security specification defines the facilities for protecting the integrity and confidentiality of a message and provides mechanisms for associating security-related claims with the message.

WS-Security provides a general-purpose mechanism for associating security tokens with messages. No specific type of security token is required by WS-Security. It is designed to be extensible, for example, to support multiple security token formats.

WS-Security also describes how to encode binary security tokens and attach them to SOAP messages. Specifically, the WS-Security profile specifications describe how to encode the following tokens:

- Username tokens
- X.509 certificates
- SAML assertions
- Kerberos tickets
- LTPA binary tokens

With WS-Security, the domain of these mechanisms can be extended by carrying authentication information in web services requests. WS-Security also includes extensibility mechanisms that can be used to further describe the credentials that are included with a message. WS-Security is a building block that can be used in conjunction with other web service protocols to address a wide variety of application security requirements.

There are numerous advantages to using WS-Security.

- Different parts of a message can be secured in a variety of ways. For example, you can use integrity on the security token (user ID and password) and confidentiality on the SOAP message body.
- Intermediaries can be used and end-to-end message-level security can be provided through any number of intermediaries.
- WS-Security works across multiple transports and is independent of the underlying transport protocol.
- Authentication of both individual users and multiple party identities is possible.

Traditional Web security mechanisms, such as HTTPS, might be insufficient to manage the security requirements of all web service scenarios. For example, when an application sends a SOAP message using HTTPS, the message is secured only for the HTTPS connection, meaning during the transport of the message between the service requester (the client) and the service. However, the application might require that the message data be secured beyond the HTTPS connection, or even beyond the transport layer. By securing web services at the message level, message-level security is capable of meeting these expanded requirements.

Message-level security, or securing web services at the message level, addresses the same security requirements as for traditional Web security. These security requirements include: identity, authentication, authorization, integrity, confidentiality, nonrepudiation, and basic message exchange. Both traditional Web and message-level security share many of the same mechanisms for handling security, including digital certificates, encryption, and digital signatures.

With message-level security, the SOAP message itself either contains the information needed to secure the message or it contains information about where to get that information to handle security needs. The SOAP message also contains information relevant to the protocols and procedures for processing the specified message-level security. However, message-level security is not tied to any particular transport mechanism. Because the security information is part of the message, it is independent of a transport protocol, such as HTTPS.

The client adds to the SOAP message header security information that applies to that particular message. When the message is received, the web service endpoint, using the security information in the header, verifies the secured message and validates it against the policy. For example, the service endpoint might verify the message signature and check that the message has not been tampered with. It is possible to add signature and encryption information to the SOAP message headers, as well as other information such as security tokens for identity (for example, an X.509 certificate) that are bound to the SOAP message content.

Without message-level security, the SOAP message is sent in clear text, and personal information such as a user ID or an account number is not protected. Without applying message-level security, there is only a SOAP body under the SOAP envelope in the SOAP message. By applying features from the WS-Security specification, the SOAP security header is inserted under the SOAP envelope in the SOAP message when the SOAP body is signed and encrypted.

To keep the integrity or confidentiality of the message, digital signatures and encryption are typically applied.

- Confidentiality specifies the confidentiality constraints that are applied to generated messages. This includes specifying which message parts within the generated message must be encrypted, and the message parts to attach encrypted Nonce and time stamp elements to.
- Integrity is provided by applying a digital signature to a SOAP message. Confidentiality is applied by SOAP message encryption.

You can add an authentication mechanism by inserting various types of security tokens, such as the Username token (element). When the Username token is received by the web service server, the user name and password are extracted and verified. Only when the user name and password combination is valid, will the message be accepted and processed at the server. Using the Username token is just one of the ways of implementing authentication. This mechanism is also known as basic authentication.

The OASIS Web Services Security Specification provides a set of mechanisms to help developers of web services secure SOAP message exchanges. For details of the OASIS Web Services Security Specification, see OASIS Standard for WS-Security [Specification](http://www.oasis-open.org/specs/index.php#wssv1.1).

# <span id="page-2662-0"></span>**WS-Security mechanisms**

The WS-Security specification provides three mechanisms for securing web services at the message level: authentication, integrity, and confidentiality.

# <span id="page-2662-1"></span>**Authentication**

This mechanism uses a security token to validate the user and determine whether a client is valid in a particular context. A client can be a user, computer, or application. Without authentication, an attacker can use spoofing techniques to send a modified SOAP message to the service provider.

In authentication, a security token is inserted in the request message. Depending on the type of security token that is being used, the security token can also be inserted in the response message. The following types of security token are supported for authentication:

- Username tokens
- X.509 certificates
- SAML assertions
- Kerberos tickets
- LTPA binary tokens

Username tokens are used to validate user names and passwords. When a web service server receives a username token, the user name and password are extracted and passed to a user registry for verification. If the user name and password combination is valid, the result is returned to the server and the message is accepted and processed. When used in authentication, username tokens are typically passed only in the request message, not the response message.

X.509 tokens are validated by using a certificate path.

The integration node support for SAML assertions is restricted to passing the token to a WS-Trust Security Token Service (STS) for validation.

Kerberos tickets are validated against the host's Kerberos keytab file.

The integration node support for LTPA binary tokens is restricted to passing the token to a WS-Trust STS for validation.

All types of token must be protected. For this reason, if you send them over an untrusted network, take one of the following precautions:

- Use HTTPS
- <span id="page-2663-3"></span>• Configure the policy set to protect the appropriate elements in the SOAP header

### **Integrity**

This mechanism uses message signing to ensure that information is not changed, altered, or lost accidentally. When integrity is implemented, an XML digital signature is generated on the contents of a SOAP message. If unauthorized changes are made to the message data, the signature is not validated. Without integrity, an attacker can use tampering techniques to intercept a SOAP message between the web service client and server, and modify it.

# <span id="page-2663-2"></span>**Confidentiality**

This mechanism uses message encryption to ensure that no party or process can access or disclose the information in the message. When a SOAP message is encrypted, only a service that knows the appropriate key can decrypt and read the message.

# <span id="page-2663-0"></span>**Implementing WS-Security**

Configure authentication, XML encryption, XML signature, and message expiration by using the WS Policy Sets and Bindings editor.

#### **About this task**

You use the WS Policy Sets and Bindings editor in the IBM App Connect Enterprise Toolkit to configure the following aspects of WS-Security:

["Authentication"](#page-2663-1) on page 2652 ["Confidentiality"](#page-2665-0) on page 2654 ["Integrity"](#page-2666-1) on page 2655 ["Expiration"](#page-2666-2) on page 2655

# <span id="page-2663-1"></span>**Authentication**

### **About this task**

The following tokens are supported:

- Username
- X.509
- SAML assertions
- Kerberos tickets
- LTPA binary tokens

#### **Configuring authentication with username tokens:**

1. In the IBM App Connect Enterprise Toolkit, create a policy project by clicking **File** > **New** > **Policy Project**.

- 2. In the Application Development view, right-click the policy project, then click **New** > **WS Policy Sets and Bindings**. The WS Policy Sets and Bindings editor opens.
- 3. Click **Add** to create a policy set.
- 4. Select the new policy in the tree view, then click **Add WS-Security** to add the policy type to the policy set.
- 5. Expand the WS-Security policy type in the tree view, click **Authentication Tokens**, then click **Add** to add UserName authentication tokens to the policy (see Policy Sets and Policy Set Bindings editor: Authentication tokens panel).
- 6. Repeat the previous step to configure X.509 authentication tokens (see Policy Sets and Policy Set Bindings editor: Authentication and Protection Tokens panel).
- 7. Configure a security profile (see ["Message](#page-2684-0) flow security and security profiles" on page 2673).
- 8. Associate the policy set with a message flow or node (see ["Associating](#page-2683-0) policy sets and bindings with [message](#page-2683-0) flows and nodes" on page 2672).

#### **Configuring authentication with X.509 tokens:**

- 1. If you are using the integration node's truststore to hold the trusted certificate, you must configure it. See "Viewing and setting keystore and truststore runtime properties at [integration](#page-2678-0) node level" on page [2667](#page-2678-0) or "Viewing and setting keystore and truststore runtime properties at [integration](#page-2680-0) [server](#page-2680-0) level " on page 2669, depending on where you want to set keystore and truststore runtime properties.
- 2. Create a policy set (as described in the previous section), then add UserName and X.509 authentication tokens to it.
- 3. Configure the certificate mode for either integration node truststore or an external security provider (see Policy Sets and Policy Set Bindings editor: Authentication and Protection Tokens panel).
- 4. If you are using an external security provider, configure a security profile (see ["Message](#page-2684-0) flow security and security [profiles"](#page-2684-0) on page 2673).
- 5. Associate the policy set with a message flow or node (see ["Associating](#page-2683-0) policy sets and bindings with [message](#page-2683-0) flows and nodes" on page 2672).

#### **Configuring authentication with SAML assertions:**

- 1. Create a policy set and add SAML pass-through 1.1 or SAML pass-through 2.0 tokens to it (see Policy Sets and Policy Set Bindings editor: Authentication tokens panel). SAML pass-though does not enforce subject confirmation, but the assertion is simply provided as a token to be processed in the external Security Token Server specified in the security profile that is associated with the node.
- 2. Configure a security profile. The security profile must be configured to use a WS-Trust v1.3 STS (see ["Message](#page-2684-0) flow security and security profiles" on page 2673).
- 3. Associate the policy set with a message flow or node (see ["Associating](#page-2683-0) policy sets and bindings with [message](#page-2683-0) flows and nodes" on page 2672).

#### **Configuring authentication with Kerberos tickets:**

- 1. Create a policy set and add your Kerberos token type as symmetric tokens (see Policy Sets and Policy Set Bindings editor: Message Level Protection panel).
- 2. Associate the policy set with a message flow or node (see ["Associating](#page-2683-0) policy sets and bindings with [message](#page-2683-0) flows and nodes" on page 2672).
- 3. Configure the host's Kerberos keytab file. For more information about Kerberos configuration, see the documentation for your integration node's host system. For example, for Windows, see the "Step-by-Step Guide to Kerberos 5 (krb5 1.0) Interoperability", which you can access at http:// technet.microsoft.com/en-us/library/.

#### **Configuring authentication with LTPA binary tokens:**

- 1. Create a policy set and add LTPA tokens to it (see Policy Sets and Policy Set Bindings editor: Authentication tokens panel). The LTPA binary token is passed through to the external Security Token Service (STS) specified in the security profile that is associated with the node.
- 2. Configure a security profile. The security profile must be configured to use a WS-Trust v1.3 STS (see ["Message](#page-2684-0) flow security and security profiles" on page 2673).
- 3. Associate the policy set with a message flow or node (see ["Associating](#page-2683-0) policy sets and bindings with [message](#page-2683-0) flows and nodes" on page 2672).

# <span id="page-2665-0"></span>**Confidentiality**

# **About this task**

Confidentiality is provided by XML encryption, and requires either X.509 tokens or Kerberos tickets.

#### **Configuring XML encryption with X.509 tokens:**

- 1. If you are using the integration node's truststore to hold the trusted certificate, you must configure it. See "Viewing and setting keystore and truststore runtime properties at [integration](#page-2678-0) node level" on page [2667](#page-2678-0) or "Viewing and setting keystore and truststore runtime properties at [integration](#page-2680-0) [server](#page-2680-0) level " on page 2669, depending on where you want to set keystore and truststore runtime properties.
- 2. Create a policy set, enable XML encryption, create encryption tokens, and select the encryption algorithms that you will use (see Policy Sets and Policy Set Bindings editor: Message Level Protection panel).
- 3. Define which parts of a message are to be encrypted (see Policy Sets and Policy Set Bindings editor: Message Part Protection panel).
- 4. Further configure message part encryption (see Policy Sets and Policy Set Bindings editor: Message Part Policies panel).
- 5. Further configure the keystore and truststore (see Policy Sets and Policy Set Bindings editor: Key Information panel).
- 6. Associate the policy set with a message flow or node (see ["Associating](#page-2683-0) policy sets and bindings with [message](#page-2683-0) flows and nodes" on page 2672).

#### **Configuring XML encryption with Kerberos tickets:**

- 1. Configure your host for Kerberos, providing a krb.conf configuration file. This step is required on all operating systems, including Windows.
- 2. Provide the integration node with the Kerberos client credentials for accessing the Kerberos Key Distribution Center (KDC). These credentials (which are required for SOAPRequest nodes) can be provided in the Integration node properties tree, or by using the **mqsisetdbparms** command. The credentials are taken in order of priority:
	- The node has a security profile with the Propagation property set to *True* and the Properties tree UserName and password token is present. If no UserName and password token exists, an exception in thrown.
	- **mqsisetdbparms** kerberos::<*realm*>::<*integrationServerName*>
	- **mqsisetdbparms** kerberos::<*realm*>
	- **mqsisetdbparms** kerberos::kerberos
- 3. Create a policy set and add the required Kerberos token type as Symmetric Tokens (see Policy Sets and Policy Set Bindings editor: Message Level Protection panel).

# <span id="page-2666-1"></span>**Integrity**

# **About this task**

Integrity is provided by XML signature, and requires either X.509 tokens or Kerberos tickets.

#### **Configuring XML signature with X.509 tokens:**

- 1. If you are using the integration node's truststore to hold the trusted certificate, you must configure it. See "Viewing and setting keystore and truststore runtime properties at [integration](#page-2678-0) node level" on page [2667](#page-2678-0) or "Viewing and setting keystore and truststore runtime properties at [integration](#page-2680-0) [server](#page-2680-0) level " on page 2669, depending on where you want to set keystore and truststore runtime properties.
- 2. Create a policy set, enable XML signature, and create signature tokens (see Policy Sets and Policy Set Bindings editor: Message Level Protection panel).
- 3. Define which parts of a message are to be signed (see Policy Sets and Policy Set Bindings editor: Message Part Protection panel).
- 4. Further configure message part signature (see Policy Sets and Policy Set Bindings editor: Message Part Policies panel).
- 5. Further configure the keystore and truststore (see Policy Sets and Policy Set Bindings editor: Key Information panel).
- 6. Associate the policy set with a message flow or node (see ["Associating](#page-2683-0) policy sets and bindings with [message](#page-2683-0) flows and nodes" on page 2672).

#### **Configuring XML signature with Kerberos tickets:**

- 1. Configure your host for Kerberos, providing a krb.conf configuration file. This step is required on all operating systems, including Windows.
- 2. Provide the integration node with the Kerberos client credentials for accessing the Kerberos Key Distribution Center (KDC). These credentials (which are required for SOAPRequest nodes) can be provided in the Integration node properties tree, or by using the **mqsisetdbparms** command. The credentials are taken in the following order of priority:
	- The node has a security profile with the Propagation property set to *True* and the Properties tree UserName and password token is present. If no UserName and password token exists, an exception in thrown.
	- **mqsisetdbparms** kerberos::<*realm*>::<*integrationServerName*>
	- **mqsisetdbparms** kerberos::<*realm*>
	- **mqsisetdbparms** kerberos::kerberos
- 3. Create a policy set and add the required Kerberos token type as Symmetric Tokens (see Policy Sets and Policy Set Bindings editor: Message Level Protection panel).

# <span id="page-2666-2"></span>**Expiration**

# **Procedure**

To configure message expiration, see Policy Sets and Policy Set Bindings editor: Message Expiration panel.

# <span id="page-2666-0"></span>**Kerberos-based WS-Security**

You can use Kerberos authentication with WS-Security either as a service or as a client.

Kerberos is a network authentication protocol that enables mutual authentication with symmetric keys. Users and services on a network authenticate with each other through a Key Distribution Center (KDC), as a trusted third party. IBM App Connect Enterprise provides support for Kerberos either as a service or as a client.

You can use message flows to call web services that are secured with Kerberos by using a SOAP Request node. You can also provide web services that are secured with Kerberos by using SOAP Input Nodes. The WS-Security header passes Kerberos tokens. You can sign and encrypt either parts or all of a SOAP message by using Kerberos tokens. Signing and encrypting messages provides message integrity, confidentiality, and authenticity.

For information about Kerberos terminology and concepts, see [Concepts](#page-2667-0) for Kerberos security.

You can configure IBM App Connect Enterprise to act as a Kerberos secured service or as a client to a Kerberos secured service. Install a Kerberos KDC and configure it to contain all the principals that are required by the environment, then configure for a service or client. For more information about configuring Kerberos, see your host Kerberos documentation.

- For the steps needed to embed IBM App Connect Enterprise as a client, see [Configuring](#page-2668-0) IBM App Connect [Enterprise](#page-2668-0) as a client to a Kerberos secured Service.
- For the steps needed to configure IBM App Connect Enterprise as a secured service, see [Configuring](#page-2669-0) IBM App Connect [Enterprise](#page-2669-0) as a Kerberos secured Service.
- For the steps needed to configure separate Kerberos configuration files for each integration server, see "Configuring separate Kerberos [configuration](#page-2671-0) files for each integration server" on page 2660.

# <span id="page-2667-0"></span>**Kerberos security concepts**

Learn about Kerberos authentication and WS-Security concepts.

# **Concepts**

#### **Kerberos configuration file**

The configuration file contains information that is important for authentication and access. The configuration file contains the key distribution center (KDC) realm and location, supported encryption types, and keytab file location. Clients use the configuration file to authenticate with the KDC and request access to networked services. Kerberos secured services also use the configuration file to locate the keytab file that contains the private key that is associated with it.

#### **Kerberos keytab file**

The keytab file contains the principal and encrypted private key that is associated with the principal. The keytab file is created by exporting a principal from the KDC. Using the keytab file, a service can check the authenticity of a client and provide authentication without contacting the KDC.

#### **Key Distribution Center (KDC)**

The Key Distribution Center stores user and service principals with their associated key. A combination of either a user name and a password or a service name and a password provide the key. The KDC also provides an authentication server and a server that grants tickets.

#### **Principals**

Networked users and Services are known as principals. They authenticate with a Key Distribution Center (KDC).

#### **Realm**

The unique range of control that is provided by the KDC. By convention the realm is the DNS domain name that is converted to uppercase.

#### **Service Principal Name (SPN)**

The service principal name represents a unique, networked service. For a client to use a Kerberos secured service, the client must authenticate with a KDC and provide the SPN for the service. The ticketing server provides a ticket to the client that allows it to authenticate itself to the service.

# <span id="page-2668-0"></span>**Configuring IBM App Connect Enterprise as a client to a Kerberos secured service**

You can configure IBM App Connect Enterprise to operate as a client to a Kerberos secured service for message integrity, confidentiality, and authenticity.

# **Before you begin**

You must have access to a Key Distribution Center (KDC) and a server that is hosting the service. For more information about configuring Kerberos, see your host Kerberos documentation.

### **Procedure**

1. Set the user credentials that are used to authenticate with the KDC.

• You can configure the credentials at the integration node level by issuing a **mqsisetdbparms**. For example,

mqsisetdbparms *integrationNodeName* -n *SPN*::*realm* -u *username* -p *password*

• You can also set the user credentials at the integration server level. For example, you can set a specific realm in any integration server with

```
mqsisetdbparms integrationNodeName -n kerberos::realm1::integrationServerName -u clientId -
p password
```
• You can also use the Properties tree to set the credentials by using the following ESQL in a compute node:

```
SET OutputRoot.Properties.IdentitySourceType = 'usernameAndPassword';
SET OutputRoot.Properties.IdentitySourceToken = Username;
SET OutputRoot.Properties.IdentitySourcePassword = Password;
```
2. Create a Kerberos configuration file. The client can authenticate with the KDC, using the configuration file.

For more information about Kerberos-based WS-Security that is supported in SOAP nodes, see [Message](#page-2684-0) flow security and security profiles.

When you use Kerberos for security, the default Kerberos configuration file is the one on your workstation. The location for the configuration file differs depending on the system. The usual locations are:

- For Windows C:\Windows\krb5.ini and C:\WINNT\krb5.ini
- For Linux /etc/krb5.conf , UNIX (AIX) /etc/krb5/krb5.conf

```
• For z/OS - /krb5/krb5.conf
```
You can configure Kerberos configuration files for use by an integration node or integration server.

The following sample Kerberos configuration file shows typical values for the variables. The variables *default\_realm*, *default\_keytab\_name*, and the names in the *realms* are among the values you change in the configuration file, depending on your network and location of the configuration file.

```
[libdefaults]
default_realm = MYREALM.EXAMPLE.COM
default_keytab_name = FILE:c:\Windows\krb5.keytab
default_tkt_enctypes = rc4-hmac
default_tgs_enctypes = rc4-hmac
dns_lookup_realm = false
dns_lookup_kdc = false
ticket_lifetime = 24h
renew_lifetime = 7d
forwardable = true
[realms]
MYREALM.EXAMPLE.COM = {
kdc = kdc.myrealm.example.com
admin_server = kdc.myrealm.example.com
```

```
}
```
For example, you can set the variables for an IBM App Connect Enterprise level Kerberos configuration with

mqsichangeproperties *integrationNodeName* -o BrokerRegistry -n brokerKerberosConfigFile v *kerberosConfigLocation*

For example, you can set the variables for an integration server level Kerberos configuration with

mqsichangeproperties *integrationNodeName* -e *integrationServerName* -o ComIbmJVMManager -n brokerKerberosConfigFile -v *kerberosConfigLocation*

- 3. Configure a policy set and binding that is associated with the SOAPRequest node for the BAR containing the message flow.
	- To configure the Kerberos token with a policy set, see Policy Sets and Policy Set Bindings editor: Message Level Protection panel.
	- To configure a consumer message part policy, see Policy Sets and Policy Set Bindings editor: Message Part Protection panel.
	- To optionally sign or encrypt message parts using the policy set, see Policy Sets and Policy Set Bindings editor: Message Part Policies panel.
	- To configure Kerberos specific settings such as target service name and target service realm, see Policy Sets and Policy Set Bindings editor: Message Part Policies panel.

# **Results**

You have configured IBM App Connect Enterprise to operate as a client to a Kerberos secured service.

# <span id="page-2669-0"></span>**Configuring IBM App Connect Enterprise as a Kerberos secured service**

You can configure IBM App Connect Enterprise to operate as a Kerberos secured service for message integrity, confidentiality, and authenticity.

### **Before you begin**

You must have access to a Key Distribution Center (KDC) and a server that is hosting the Kerberos secured service. For more information about configuring Kerberos, see your host Kerberos documentation.

### **About this task**

Use this task to configure Kerberos as a secured service for IBM App Connect Enterprise.

### **Procedure**

1. Export a keytab that contains the private key of the service principal from the KDC. For example:

```
ktpass -out c:\Windows\krb5.keytab -princ SomePrincipal@YourDomain
```
-crypto RC4-HMAC-NT mapUser *Username* -pass *Password* -mapOp set

where

#### **out** *filename*

Specifies the name and path of the keytab file to be generated.

#### **princ** *principal\_name*

Specifies the principal name.

#### **crypto** *encryption\_type*

Specifies the encryption type.

#### **mapUser** *username*

Maps the name of a Kerberos principal to a local account.

#### **pass** *password*

Specifies the password to use for this principal name.

#### **mapOp** *attribute*

Defines how the mapping attribute is set. The attribute alternatives are either add or set.

2. Copy the keytab file to the server that hosts the service. You can copy the file to the server by exporting the keytab file and transferring it to the server, for instance by using FTP. The Kerberos configuration file contains a reference to the keytab file in the form of a file URL (such as: /home/ user/my.keytab).

Because the reference is in the configuration file on the server, the server service can take on the Kerberos principal that is defined in the keytab.

3. Create a Kerberos configuration file that specifies the location of the keytab file on the local workstation.

You can use more than one service principal name per integration node per Kerberos realm. Use your workstation default Kerberos configuration file when you are using Kerberos for security. The location for the configuration file differs depending on the system. The usual locations are:

- Windows: C:\Windows\krb5.ini and C:\WINNT\krb5.ini
- Linux : /etc/krb5.conf
- UNIX (AIX): /etc/krb5/krb5.conf
- z/OS: /krb5/krb5.conf

Different Kerberos configuration files can be configured for use by the integration node and integration servers.

The following sample Kerberos configuration file shows typical values for the variables. The variables *default\_realm*, *default\_keytab\_name*, and the names in the *realms* are among the values you change in the configuration file, depending on your network and location of the configuration file.

```
[libdefaults]
default_realm = MYREALM.EXAMPLE.COM
default_keytab_name = FILE:c:\Windows\krb5.keytab
default_tkt_enctypes = rc4-hmac
default_tgs_enctypes = rc4-hmac
dns_lookup_realm = false
dns_lookup_kdc = false
ticket_lifetime = 24h
renew_lifetime = 7d
forwardable = true
[realms]
MYREALM.EXAMPLE.COM = {
kdc = kdc.myrealm.example.com
admin_server = kdc.myrealm.example.com
}
```
4. Create a new Kerberos configuration file to use unique Kerberos Service Principals per integration node or per integration server. You do so by specifying the keytab file that contains the required service principal.

- 5. Use one of these **mqsichangeproperties** commands to specify the location of your new configuration file.
	- For an integration node level Kerberos configuration:

```
mqsichangeproperties integrationNodeName -o BrokerRegistry 
-n brokerKerberosConfigFile -v kerberosConfigLocation
```
• For an integration server level Kerberos configuration:

```
mqsichangeproperties integrationNodeName -e integrationServerName
-o ComIbmJVMManager -n brokerKerberosConfigFile -v kerberosConfigLocation
```
- 6. Configure a policy set and binding that is associated with the SOAPInput node for the BAR containing the message flow.
	- To configure the Kerberos token with a policy set, see Policy Sets and Policy Set Bindings editor: Message Level Protection panel.
	- To configure a provider message part policy, see Policy Sets and Policy Set Bindings editor: Message Part Protection panel.
	- To sign or encrypt message parts optionally by using a policy set, see Policy Sets and Policy Set Bindings editor: Message Part Policies panel.
	- To configure Kerberos specific settings (such as, target service name and target service realm), see Policy Sets and Policy Set Bindings editor: Message Part Policies panel.

### **Results**

You configured IBM App Connect Enterprise to be a Kerberos secured service.

# <span id="page-2671-0"></span>**Configuring separate Kerberos configuration files for each integration server**

You can create multiple Kerberos configuration files and then use a separate Kerberos configuration file with each integration server.

### **Before you begin**

You must have access to a Key Distribution Center (KDC) and a server that is hosting the Kerberossecured service, or you must have an existing Kerberos configuration file. For more information about configuring Kerberos, see your host Kerberos documentation.

### **About this task**

Each integration server in an integration node has a separate JVM, and each JVM has a configuration setting for a Kerberos configuration file. Complete the following steps to configure a separate Kerberos configuration file for each integration server:

### **Procedure**

1. Create a Kerberos configuration file or identify an existing Kerberos configuration file.

When you use Kerberos for security, the default Kerberos configuration file is the one on your workstation. The location for the configuration file differs depending on the system. The usual locations are as follows:

- For Windows: C:\Windows\krb5.ini or C:\WINNT\krb5.ini
- For Linux: /etc/krb5.conf
- For UNIX (AIX): /etc/krb5/krb5.conf
- For z/OS: /krb5/krb5.conf

2. Create a new directory for each integration server.

For example, on Windows, you might create the following directories:

- *work\_path*/krb5/server1 (to hold the copy of the Kerberos configuration file for integration server "server1")
- *work\_path*/krb5/server2 (to hold the copy of the Kerberos configuration file for integration server "server2")

where *work\_path* is the machine-wide IBM App Connect Enterprise working directory. By using this directory, you can manage the configuration of both the active and the standby integration nodes in a high availability deployment.

**Note:** To verify the machine-wide IBM App Connect Enterprise working directory, enter the following command in a command console:

echo %MQSI\_WORKPATH%

- 3. Add a copy of the default Kerberos configuration file to each of the new directories.
- 4. If you have an integration server that exposes one or more services, generate a keytab file for each service and place it in the directory for that integration server. For information about creating keytab files, see " [Configuring](#page-2669-0) IBM App Connect Enterprise as a Kerberos secured service" on page 2658.
- 5. Edit each of the Kerberos configuration files and add the path to the keytab file (if required) and the realm information.

For example, on Windows, you might add the following entries:

```
default_keytab_name=work_path/krb5/server1/krb.keytab
default_realm=server1Realm
```
where *server1Realm* is the realm name for the integration server "server1". If you have to support multiple realms, you can also add entries for each realm into the [realms] section. The following code shows an example of the configuration for multiple realms:

```
[libdefaults]
 default_keytab_name = FILE:/krb/test.keytab
 default_realm = REALM2.MYCO.COM
# default_realm = REALM1.MYCO.COM
 default_tkt_enctypes = rc4-hmac
 default_tgs_enctypes = rc4-hmac
[realms]
 REALM1.MYCO.COM = {
 kdc = kdc1.myco.com:88
 admin_server = kdc.myco.ibm.com:749
 default_domain = myco.com
 }
 REALM2.MYCO.COM = {
 kdc = kdc2.myco.com:88
 default_domain = realm2.myco.com
 }
[domain_realm]
# defines how to map from internet domain names to Kerberos realms
 REALM2.MYCO.COM.MYCO.COM = REALM2.MYCO.COM
 .myco.com = REALM1.MYCO.COM
 .test.myco.com = REALM1.MYCO.COM
```
6. For each integration server, run the following command on your integration node:

mqsichangeproperties *node* -e *server* -n jvmSystemProperty -v "-Djava.security.krb5.conf=*path*"

where *node* is the name of your integration node, *server* is the name of your integration server, and *path* is the path to your Kerberos configuration file.

7. Remove the java.security.krb5.conf setting from **IBM\_JAVA\_OPTIONS** environment variable and restart your integration node.

# **Results**

You configured a separate Kerberos configuration file (and optional keytab files) for each integration server.

# <span id="page-2673-0"></span>**Policy sets**

Policy sets and bindings define and configure your WS-Security and WS-RM requirements, supported by IBM App Connect Enterprise, for the SOAPInput, SOAPReply, SOAPRequest, SOAPAsyncRequest, and SOAPAsyncResponse nodes.

A *policy set* is a container for the WS-Security and WS-RM policy types.

A policy set *binding* is associated with a policy set and contains information that is specific to the environment and platform, such as information about keys.

Use policy sets and bindings to define the following items for both request and response SOAP messages:

- Authentication for the following tokens:
	- Username tokens (requires a security profile to specify the external security provider)
	- X.509 certificates (requires the integration node keystore and truststore, or a security profile to specify the external security provider)
	- SAML assertions, using SAML 1.1 or 2.0 pass-through (requires a security profile to specify the external security provider)
	- LTPA tokens, using LTPA pass-through (requires a security profile to specify the external security provider)
- Asymmetric encryption (confidentiality) using X.509 certificates (requires the integration node keystore and truststore)
- Symmetric encryption (confidentiality) using Kerberos tokens (requires the host to be configured for Kerberos)
- Asymmetric signature (integrity) (requires the integration node keystore and truststore)

Either the whole SOAP message body, or specific parts of the SOAP message header and body can be encrypted and signed.

You can administer policy sets and bindings from the IBM App Connect Enterprise Toolkit, where you can add, delete, display and edit them. However, policy sets and bindings are non-dynamic, which means that they cannot be changed or redeployed while applications and message flows are using them. Before you can change and redeploy them, you must restart all applications on the integration server. You can do this by specifying the **--restart-all-applications** parameter on the mqsideploy or ibmint deploy command. Alternatively, if you try to redeploy policy sets and bindings by using the Toolkit, the initial attempt fails and you are then offered the option of restarting all applications and redeploying.

You can also export policy sets and bindings from an integration node (see ["Exporting](#page-2684-1) a policy set and policy set [binding"](#page-2684-1) on page 2673).

Policy sets are associated with a message flow, a message node, or both, in the BAR file editor. For convenience, you can specify settings for *provider* and *consumer* at the message flow level. The provider setting applies to all SOAPInput and SOAPReply nodes in the message flow. The consumer setting applies to all SOAPRequest, SOAPAsyncRequest, and SOAPAsyncResponse nodes. Individual policy set and binding assignments can be applied at the node level in the BAR editor, and these take precedence over the flow-level provider and consumer settings. The default setting is *none*, meaning that no policy set and bindings are to be used. For more information, see ["Associating](#page-2683-0) policy sets and bindings with message flows and [nodes"](#page-2683-0) on page 2672.

Several nodes in the same message flow can refer to the same policy set and bindings. It is the responsibility of the administrator to ensure that the required policy sets are available to the integration node at run time. An error is reported if the integration node cannot find the associated policy set or bindings.

The rest of this topic describes some of the terms that you will meet when configuring policy sets and bindings.

# <span id="page-2674-0"></span>**Default policy set and bindings**

When an integration node is created, default policy set and bindings are created called WSS10Default. This default policy set contains a limited security policy, which specifies that a Username token is present in request messages (inbound) to SOAPInput nodes in the associated message flow. A default WS-RM policy set called WSRMDefault is also created.

The default policy set binding refers to the default WSS10Default policy set, but not to WSRMDefault. They are not editable.

# **Consumer and provider nodes**

Nodes are either consumers or providers.

#### **Consumer nodes**

SOAPRequest SOAPAsyncRequest SOAPAsyncResponse

#### **Provider nodes**

SOAPInput SOAPReply

### **Request and response**

Request and response is a message exchange pattern (MEP). It describes a client that sends a SOAP Request message to a web services server, which in turn sends a Response SOAP message back to the client. The Request message is always the SOAP message from the client to the server, and the Response message is always the SOAP message reply from server to the client. The following table describes this pattern in relation to the IBM App Connect Enterprise SOAP nodes:

| Node              | Integration<br>node<br>viewpoint                                                 | Request             | Response            |
|-------------------|----------------------------------------------------------------------------------|---------------------|---------------------|
| SOAPInput         | SOAP<br>message<br>inbound                                                       | Inbound<br>message  | Not applicable      |
| SOAPReply         | SOAP<br>message<br>outbound                                                      | Not applicable      | Outbound<br>message |
| SOAPRequest       | SOAP<br>message<br>outbound<br>followed<br>by<br>a<br>SOAP<br>message<br>inbound | Outbound<br>message | Inbound<br>message  |
| SOAPAsyncRequest  | SOAP<br>message<br>outbound                                                      | Outbound<br>message | Not applicable      |
| SOAPAsyncResponse | SOAP<br>message<br>inbound                                                       | Not applicable      | Inbound<br>message  |

# **Initiator and recipient**

Initiator and recipient are roles defined in the exchange of SOAP messages.

#### **Initiator**

The role that sends the initial message in a message exchange.

#### **Recipient**

The targeted role to process the initial message in a message exchange.

The following table describes these roles in relation to the SOAP nodes:

| Node                      | Integration<br>node<br>viewpoint                                                 | Initiator                                                                                               | Recipient                                                   |
|---------------------------|----------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|
| SOAPInput                 | SOAP<br>message<br>inbound                                                       | External<br>client<br>sending<br>SOAP<br>message<br>to<br>the<br>integration<br>node.                   | SOAPInput node                                              |
| SOAPReply                 | SOAP<br>message<br>outbound                                                      | External<br>client<br>that<br>sent the original<br>SOAP<br>message<br>to<br>the<br>integration<br>node. | SOAPReply node                                              |
| SOAPRequest<br>(outbound) | SOAP<br>message<br>outbound<br>followed<br>by<br>a<br>SOAP<br>message<br>inbound | SOAPRequest node                                                                                        | External<br>provider<br>receiving<br>the<br>SOAP<br>message |
| SOAPRequest (inbound)     | SOAP<br>message<br>outbound<br>followed<br>by<br>a<br>SOAP<br>message<br>inbound | SOAPRequest node                                                                                        | External<br>provider<br>receiving<br>the<br>SOAP<br>message |
| SOAPAsyncRequest          | SOAP<br>message<br>outbound                                                      | SOAPAsyncRequest<br>node                                                                                | External<br>provider<br>receiving<br>the<br>SOAP<br>message |
| SOAPAsyncResponse         | SOAP<br>message<br>inbound                                                       | SOAPAsyncRequest<br>node                                                                                | External<br>provider<br>receiving<br>the<br>SOAP<br>message |

# **SOAPInput and SOAPReply nodes**

In this diagram, the integration node acts as recipient. A SOAPInput node receives a message from a client (initiator). A SOAPReply node replies. Inbound and outbound messages are signed and encrypted.

![](_page_2676_Figure_0.jpeg)

#### **In the request:**

- The initiator uses the public encryption token of the integration node to encrypt the message, and its own private signature token to sign it.
- The integration node uses its own private encryption token to decrypt the message, and the initiator's public signature token to verify the signature.

#### **In the response:**

- The integration node uses the initiator's public encryption token to encrypt the message, and its own private signature token to sign the message.
- The initiator uses its own private encryption token to decrypt the message, and the public signature token of the integration node to verify the signature.

#### **SOAPRequest node**

This diagram shows the integration node acting as an initiator. It uses the SOAPRequest node to make a synchronous request to an external provider (the recipient). Inbound and outbound messages are signed and encrypted. Use of tokens is similar to the example of the asynchronous SOAP nodes, shown earlier.

![](_page_2677_Figure_0.jpeg)

#### **In the request:**

- The integration node uses the recipient's public encryption token to encrypt the message, and its own private signature token to sign the message.
- The recipient uses its own private encryption token to decrypt the message, and the public signature token of the integration node to verify the signature.

#### **In the response:**

- The recipient uses the public encryption token of the integration node to encrypt the message, and its own private signature token to sign the message.
- The integration node uses its own private encryption token to decrypt the message, and the initiator's public signature token to verify the signature.

# **Asynchronous SOAP nodes**

This diagram shows the integration node acting as an initiator. It uses the asynchronous SOAP nodes to make a request to an external provider (the recipient). Inbound and outbound messages are signed and encrypted.

![](_page_2678_Figure_0.jpeg)

#### **In the request:**

- The integration node uses the recipient's public encryption token to encrypt the message, and its own private signature token to sign the message.
- The recipient uses its own private encryption token to decrypt the message, and the public signature token of the integration node to verify the signature.

#### **In the response:**

- The recipient uses the public encryption token of the integration node to encrypt the message, and its own private signature token to sign the message.
- The integration node uses its own private encryption token to decrypt the message, and the initiator's public signature token to verify the signature.

# <span id="page-2678-0"></span>**Viewing and setting keystore and truststore runtime properties at integration node level**

Configure the integration node to refer to a keystore, a truststore, or both, before deploying any message flows that require policy set or bindings for signature, encryption, or X.509 Authentication.

# **About this task**

Keystores and truststores are both keystores. They differ only in the way in which they are used.

- Put all private keys and public key certificates (PKC) in the keystore.
- Put all trusted root certificate authority (CA) certificates in the truststore. These certificates are used to establish the trust of any inbound public key certificates.

The only supported type of store is Java keystore (JKS).

Each instance of an integration node can be configured to refer to one keystore and one truststore.

The following properties of the integration node registry component must be defined correctly for policy sets and bindings:

#### **brokerKeystoreFile**

The directory and file location of the keystore.

#### **brokerTruststoreFile**

The directory and file location of the truststore.

To check what security properties you have set for an integration node, use the **mqsireportdbparms** command.

#### *Listing existing integration node registry entries*

### **About this task**

To display all integration node registry values, run the following command:

```
mqsireportproperties integrationNodeName -o BrokerRegistry -a
```
This command returns entries like these:

```
BrokerRegistry=''
 uuid='BrokerRegistry'
 brokerKeystoreType='JKS'
 brokerKeystoreFile=''
 brokerKeystorePass='brokerKeystore::password'
 brokerTruststoreType='JKS'
 brokerTruststoreFile=''
 brokerTruststorePass='brokerTruststore::password'
 httpConnectorPortRange=''
 httpsConnectorPortRange=''
```
### *Updating the integration node reference to a keystore*

### **About this task**

To update the integration node reference to a keystore, use the following command:

```
mqsichangeproperties integrationNodeName -o BrokerRegistry 
 -n  brokerKeystoreFile 
 -v c:\keystore\server.keystore
```
Where c:\keystore\server.keystore is the keystore to be referenced.

#### *Updating the integration node reference to a truststore*

### **About this task**

To update the integration node reference to a truststore, use the following command:

```
mqsichangeproperties integrationNodeName -o BrokerRegistry 
 -n brokerTruststoreFile 
 -v c:\truststore\server.truststore
```
Where c:\truststore\server.truststore is the truststore to be referenced.

# <span id="page-2680-1"></span>*Updating the integration node with the keystore password*

# **About this task**

Keystores and truststores normally require passwords for access. Use the **mqsisetdbparms** command to add these passwords to the IBM App Connect Enterprise runtime component. To check a password that you have set, use the **mqsireportdbparms** command.

```
mqsireportdbparms integrationNodeName
 -n brokerKeystore::password
 -u temp -p pa55word
```
The user ID, which can be any value, is not required to access the keystore.

#### <span id="page-2680-2"></span>*Updating the integration node with the truststore password*

# **About this task**

To update the integration node with the truststore password, use the following command:

```
mqsisetdbparms integrationNodeName
 -n brokerTruststore::password
 -u temp -p pa55word
```
The user ID, which can be any value, is not required to access the keystore.

# <span id="page-2680-3"></span>*Updating the integration node with a private key password*

### **About this task**

Private keys in the keystore might have their own individual passwords. These can be configured based on the alias name that is specified for the key in the Policy sets and bindings editor. If a key password that is based on the alias is not found, the keystore password is used. The following command updates the integration node with the private key password for the key whose alias is *encKey*.

```
mqsisetdbparms integrationNodeName
 -n brokerTruststore::KeyPassword::encKey
 -u temp -p pa55word
```
The user ID, which can be any value, is not required to access the keystore.

# <span id="page-2680-0"></span>**Viewing and setting keystore and truststore runtime properties at integration server level**

Configure an integration server to refer to a keystore, a truststore, or both. You must do this configuration before you deploy any message flows that require SSL connections, policy set or bindings for signature, encryption, or X.509 authentication. You must also do this configuration before you enable services that use SSL connections, such as IBM Cloud reporting services.

# **About this task**

An integration server is a named grouping of message flows. You can configure integration servers to be associated with an *integration node* that looks after them, or to run independently of an integration node. For more information about integration servers, see Integration servers and integration nodes.

For integration servers that are managed by an *integration node*, the integration server keystore and truststore runtime property values override equivalent property values on the *integration node*, if any are set.

Keystores can contain two kinds of entries: key entries and trusted certificate entries. If a keystore is used to contain trusted certificates, it is typically referred to as a truststore. IBM App Connect Enterprise can

refer to a keystore and a truststore per integration server. When the integration node or integration server is encrypting or decrypting, it uses entries in its keystore. If the integration node or integration server is verifying a signature or performing X.509 authentication, it uses entries in its truststore.

# *Displaying integration server level properties*

# **About this task**

**Integration servers that are managed by integration nodes:** To display the properties of an integration server that is managed by an integration node, run the

command:

**mqsireportproperties** *integrationNodeName* -o ComIbmJVMManager -a -e *integration\_server*

#### **Independent integration servers:**

To display the properties of an independent integration server, view the <work directory>/ server.conf.yaml configuration file.

# *Updating the integration server reference to a keystore*

# **About this task**

#### **Integration servers that are managed by integration nodes:**

To update the reference to a keystore for an integration server that is managed by an integration node, use the following command:

```
mqsichangeproperties integrationNodeName -e integration_server -o ComIbmJVMManager 
 -n  keystoreFile -v c:\keystore\server.keystore
```
where c:\keystore\server.keystore is the fully qualified path to the Java keystore (JKS), containing the private certificates that is used by the integration server.

#### **Independent integration servers:**

To update the reference to a keystore for an independent integration server, edit the <work directory>/server.conf.yaml configuration file.

```
ResourceManagers:
 JVM:
 keystoreFile: 'c:\keystore\server.keystore' # JVM location of the key store
```
where c:\keystore\server.keystore is the fully qualified path to the Java keystore (JKS), containing the private certificates that is used by the integration server.

# *Updating the integration server reference to a truststore*

# **About this task**

#### **Integration servers that are managed by integration nodes:**

To update the reference to a truststore for an integration server that is managed by an integration node, use the following command.

```
mqsichangeproperties integrationNodeName -e integration_server -o ComIbmJVMManager 
 -n  truststoreFile -v c:\truststore\server.truststore
```
The path, c:\truststore\server.truststore is the fully qualified path to the Java truststore. The Java truststore contains the public certificates that are required by the integration server to establish trust with the services that it connects to.

**Independent integration servers:**

To update the reference to a truststore for an independent integration server, edit the <work directory>/server.conf.yaml configuration file.

```
ResourceManagers:
 JVM:
 truststoreFile: 'c:\truststore\server.truststore' # JVM location of the trust
 store
```
where c:\truststore\server.truststore is the fully qualified path to the Java truststore. The Java truststore contains the public certificates that are required by the integration server to establish trust with the services that it connects to.

### *Updating the keystore and truststore passwords*

# **About this task**

#### **Integration servers that are managed by integration nodes:**

To update the keystore and truststore passwords for an integration server that is managed by an integration node, use the same commands that are used for setting keystore and truststore runtime properties at integration node level.

- To update the integration node with the keystore password; see "Updating the [integration](#page-2680-1) node with the keystore [password"](#page-2680-1) on page 2669.
- To update the integration node with the truststore password; see "Updating the [integration](#page-2680-2) node with the truststore [password"](#page-2680-2) on page 2669.
- To update the integration node with a private key password; see "Updating the [integration](#page-2680-3) node with a private key [password"](#page-2680-3) on page 2669.

To use the default integration node password for the keystore, the **keystorePass** parameter must be blank, or it must be set to brokerKeystore::password. To use a password other than the default integration node password, use the following commands:

```
mqsichangeproperties integrationNodeName -e integration_server -o ComIbmJVMManager -n
 keystorePass 
-v integration_server::keystorePass
mqsisetdbparms integrationNodeName -n integration_server::keystorePass -u na -p password
```
To use the default integration node password for the truststore, the **truststorePass** parameter must be blank, or it must be set to brokerTruststore::password. To use a password other than the default integration node password, use the following commands:

```
mqsichangeproperties integrationNodeName -e integration_server -o ComIbmJVMManager -n
 truststorePass 
-v integration_server::truststorePass
```
**mqsisetdbparms** *integrationNodeName* -n *integration\_server*::truststorePass -u na -p password

#### **Independent integration servers:**

To update the keystore password for an independent integration server, edit the <work directory>/ server.conf.yaml configuration file.

```
ResourceManagers:
 JVM:

 store password
```
#keystorePass: 'keyStorePassword' # JVM resource alias containing the key

To update the truststore password for an independent integration server, edit the <work directory>/ server.conf.yaml configuration file.

```
ResourceManagers:
 JVM:
```
# *Adding new certificates to a keystore or truststore*

# **About this task**

If you add new certificates to a keystore or truststore, to ensure that the new certificates are picked up, you must reload the Java virtual machine (JVM). You can reload the JVM by restarting the integration server.

# <span id="page-2683-0"></span>**Associating policy sets and bindings with message flows and nodes**

Use the BAR file editor to associate policy sets and bindings with message flows and nodes, so that they are available to the integration node at run time.

# **Before you begin**

Use the WS Policy Sets and Bindings editor to create and configure policy sets and bindings (see ["Implementing](#page-2663-0) WS-Security" on page 2652).

These instructions also assume that you have packaged your message flow in a BAR file.

### **About this task**

You can associate a policy set with a message flow or with specific message flow nodes. Associations that are made with a flow apply to all message flow nodes described in the Policy Set and Bindings file. Associations at the flow level are defined as being either for consumer or provider nodes.

An association at the message flow node level overrides any association made at the message flow level. You do not enter information about consumer or provider for an association at message flow node level.

#### **Procedure**

- 1. In the IBM App Connect Enterprise Toolkit, open the BAR file that contains the message flow that you want to associate with a policy set and binding.
- 2. Click the **Manage** tab.
- 3. Click the message flow or node that you want to associate with a policy set and binding.

The properties that you can configure for the message flow or for the message flow node are displayed in the **Properties** view.

- 4. If you are configuring a message flow, enter values in the following fields in the **Properties** view, in the form {*policy\_project\_name*}:*policy\_set\_name* or {*policy\_project\_name*}:*policy\_set\_bindings\_name*
	- **Consumer Policy Set**
	- **Consumer Policy Set Bindings**
	- **Provider Policy Set**
	- **Provider Policy Set Bindings**
- 5. If you are configuring a message flow node, enter values in the following fields in the **Properties** view, in the form {*policy\_project\_name*}:*policy\_set\_name* or {*policy\_project\_name*}:*policy\_set\_bindings\_name*
	- **Policy Set**
	- **Policy Set Bindings**

#### **What to do next**

For new associations to take effect, deploy the BAR file, then stop and restart the associated message flow.

# <span id="page-2684-1"></span>**Exporting a policy set and policy set binding**

Use the **mqsireportproperties** command to export a policy set and associated policy set binding to a file.

# **About this task**

This topic shows how to export policy set *myPolicySet* from integration node *myBroker* to a file called *myPolicySet.xml*. The associated binding is *myPolicySetBinding*, which you export to *myPolicySetBinding.xml*.

# **Procedure**

1. Export the policy set to a file:

```
mqsireportproperties myBroker -c PolicySets -o myPolicySet -n ws-security -p myPolicySet.xml
```
2. Export the policy set binding to a file:

```
mqsireportproperties myBroker -c PolicySetBindings -o myPolicySetBinding
 -n ws-security -p myPolicySetBinding.xml
```
# **What to do next**

Make a note of the policy set that is associated to the binding; you will need this information when you import the policy set and binding. This command displays the policy set associated with a binding:

```
mqsireportproperties myBroker -c PolicySetBindings -o myPolicySetBinding -n associatedPolicySet
```
This displays:

```
PolicySetBindings myPolicySetBinding associatedPolicySet='myPolicySet' 
BIP8071I: Successful command completion.
```
**Note:** To export a policy set with more than one policy, you must run the **mqsireportproperties** command once for each policy. For example, a policy set might contain a WS-Security policy and a WS-RM policy.

# <span id="page-2684-0"></span>**Message flow security and security profiles**

IBM App Connect Enterprise provides a security manager for implementing message flow security, so that end-to-end processing of a message through a message flow is secured based on an identity carried in that message instance.

For details of the supported external providers and the operation of the message flow security manager, see "Message flow security [overview"](#page-2561-1) on page 2550. For information about the token types that are supported by the SOAP nodes and by external security providers, see ["Identity"](#page-2565-0) on page 2554.

When the message flow is a web service implemented by using "SOAP [nodes"](#page-822-1) on page 811 and the identity is to be taken from the ["WS-Security"](#page-2661-0) on page 2650 SOAP headers, the SOAP nodes are the Policy Enforcement Point (PEP) and the external provider defined by the ["Security](#page-2563-0) profiles" on page 2552 is the Policy Decision Point (PDP).

The following configuration is required to implement message flow security based on an identity carried in WS\_Security tokens.

- ["Policy](#page-2673-0) sets" on page 2662 define the type of tokens used for the identity.
	- To work with a Username and Password identity, configure the policy and binding for Username token ["Authentication"](#page-2663-1) on page 2652.
	- To work with a X.509 Certificate identity, configure the policy and binding for X.509 certificate token ["Authentication"](#page-2663-1) on page 2652.

In the Policy Set Binding, set the X.509 certificate Authentication Token certificates mode to Trust Any. You set it this way (and not to Trust Store) so that the certificate is passed to the security provider defined by the Security Profile. Setting it to Trust Store will cause the certificate to be validated in the local Integration node Trust Store. For more details, see Policy Sets and Policy Set Bindings editor: Authentication and Protection Tokens panel.

- To work with a SAML assertion token, configure the policy and binding for SAML token ["Authentication"](#page-2663-1) on page 2652.
- The message flow security operation and external provider are defined by the ["Security](#page-2563-0) profiles" on page [2552](#page-2563-0)

As an alternative to message flow security and an external PDP, the integration node's truststore can be used as a local PDP for X.509 certificate authentication. For WS-Security signing and encryption using only the local integration node capability, you must configure the integration node's truststore. For details, see "Viewing and setting keystore and truststore runtime properties at [integration](#page-2678-0) node level" on page [2667](#page-2678-0), or "Viewing and setting keystore and truststore runtime properties at [integration](#page-2680-0) server level " on page [2669](#page-2680-0).

Kerberos based WS-Security is supported in the SOAP nodes. When you use Kerberos for security, the SOAP node's WS-Security processing links directly with the host's Kerberos infrastructure. The integration node host must be configured for Kerberos, providing a krb.conf file to define the Kerberos Key Distribution Center (KDC) and default realm. A Kerberos keytab file must also be configured. For more information about configuring Kerberos, see your host's Kerberos documentation.

To work with Kerberos WS-Security in SOAP nodes, create a policy set and bindings specifying Kerberos symmetric encryption tokens on the Message Level Protection panel; see Policy Sets and Policy Set Bindings editor: Message Level Protection panel. Also configure the required settings on the Kerberos settings panel, as described in Policy Sets and Policy Set Bindings editor: Kerberos settings panel, and then associate this policy set and bindings with the SOAP node. You can also associate SOAP nodes with a security profile that sets only propagation, so that Kerberos can be used to:

- Extract the service principal as a Username token from SOAP input nodes
- Propagate the Kerberos Key Distribution Center (KDC) credentials as a Username and password to SOAP request nodes.

# <span id="page-2685-0"></span>**WS-Security capabilities**

Web service security capabilities are supported by the integration node.

Web service security mechanisms are defined by OASIS standards. See OASIS Standard for [WS-Security](http://www.oasis-open.org/specs/index.php#wssv1.1) [Specification](http://www.oasis-open.org/specs/index.php#wssv1.1)

For information about the token profile standards, see:

- OASIS Web Services Security [Username](http://docs.oasis-open.org/wss/v1.1/wss-v1.1-spec-pr-UsernameTokenProfile-01.pdf) Token Profile
- OASIS Web Services Security X.509 [Certificate](http://docs.oasis-open.org/wss/v1.1/wss-v1.1-spec-pr-x509TokenProfile-01.pdf) Token Profile
- OASIS Web Services Security [Kerberos](http://docs.oasis-open.org/wss/v1.1/wss-v1.1-spec-os-KerberosTokenProfile.pdf) Token Profile

SAML pass-through support is provided, which enables interoperability with WS-Security SAML profiles, without performing subject confirmation processing. This means that it does not provide validation of the trust relationship between the SAML subject and message content signatures. For information about the SAML token profile standards, see:

- OASIS Web [Services](http://docs.oasis-open.org/wss/v1.1/wss-v1.1-spec-os-SAMLTokenProfile.pdf) Security SAML Token Profile 1.1
- [SAML V2 Specification](http://saml.xml.org/saml-specifications)

LTPA pass-through support is also provided, which enables LTPA binary tokens to be passed to an external Security Token Service (STS) for processing.

For more information about using the token profiles, see the following topics:

- "Username token [capabilities"](#page-2686-0) on page 2675
- "X.509 certificate token [capabilities"](#page-2688-0) on page 2677
- "SAML token [capabilities"](#page-2691-0) on page 2680
- "Kerberos token [capabilities"](#page-2693-0) on page 2682
- "LTPA token [capabilities"](#page-2695-0) on page 2684

# <span id="page-2686-0"></span>**Username token capabilities**

This topic describes WS-Security username token capabilities of the integration node.

For details of using WS-Security username token, see the following capabilities:

- "Username token [capabilities](#page-2686-1) for encryption, decryption, signing, and verifying" on page 2675
- "Username token capabilities for [authentication](#page-2686-2) and authorization" on page 2675
- "Username token [capabilities](#page-2687-0) for identity mapping" on page 2676
- "Username token capabilities for extraction and [propagation"](#page-2687-1) on page 2676

### <span id="page-2686-1"></span>*Username token capabilities for encryption, decryption, signing, and verifying*

For web services, you cannot complete encryption, decryption, signing, and verification by using username tokens.

The username token is not applicable, or supported, for the following in any configuration or direction:

- Encryption
- Decryption
- Signing
- Verification

#### <span id="page-2686-2"></span>*Username token capabilities for authentication and authorization*

For web services, you can complete authentication and authorization by using a Web Services Security username token.

For authentication, the Web Services Security username token must include both the username and the optional password.

The Web Services Security username token ["Authentication"](#page-2662-1) on page 2651 and ["Authorization"](#page-2573-0) on page [2562](#page-2573-0) is supported only in the following configuration:

Capability

- Authenticate
- Authorize

Policy Enforcement Point (PEP) and direction

• In (provider)

node

Configured with a security policy and binding that defines that a Web Services Security username token is present for authentication; see ["Authentication"](#page-2663-1) on page 2652. You can use the default policy and binding WSS10Default; see "Default policy set and [bindings"](#page-2674-0) on page 2663.

Configured with a security profile defining the Policy Decision Point (PDP); see the [PDP](#page-2686-3) section that follows.

<span id="page-2686-3"></span>Trust Store or PDP

• LDAP

Configured by using an LDAP security profile specifying authentication, authorization, or both; see ["Creating](#page-2595-1) a security profile for LDAP" on page 2584. For authentication, both a username and password are required.

• WS-Trust v1.3 STS

Configured by using a WS-Trust v1.3 STS security profile specifying authentication, authorization or both; see ["Creating](#page-2599-0) a security profile for WS-Trust V1.3 (TFIM V6.2)" on page 2588. For authentication, both a username and password are required.

• TFIM V6.1

Configured by using a TFIM security profile specifying authentication, authorization or both; see ["Creating](#page-2600-0) a security profile for TFIM V6.1" on page 2589. For authentication, both a username and password are required.

# <span id="page-2687-0"></span>*Username token capabilities for identity mapping*

For web services, you can map an identity by using a username token.

"Identity [mapping"](#page-2575-0) on page 2564 from a username identity token to a mapped username identity token is supported only in the following configurations:

Capability

• Identity mapping

Policy Enforcement Point (PEP) and direction

• In (provider)

node

Configured with a security policy and binding that defines that a username taken is present. You can use the default policy and binding WSS10Default; see "Default policy set and [bindings"](#page-2674-0) on page 2663.

Configured with a security profile defining the external Policy Decision Point (PDP); see the [PDP](#page-2687-2) section that follows.

<span id="page-2687-2"></span>Trust store or PDP

• WS-Trust v1.3 STS

Configured by using a WS-Trust v1.3 STS security profile that specifies identity mapping; see ["Creating](#page-2599-0) a security profile for [WS-Trust](#page-2599-0) V1.3 (TFIM V6.2)" on page 2588.

• TFIM V6.1

Configured by using a TFIM security profile that specifies identity mapping; see ["Creating](#page-2600-0) a security [profile](#page-2600-0) for TFIM V6.1" on page 2589.

#### <span id="page-2687-1"></span>*Username token capabilities for extraction and propagation*

This topic describes integration node capability for extraction, propagation, or both using a username token in web services.

The extraction of username into the Properties folder source ["Identity"](#page-2565-0) on page 2554 fields, is supported in the following configurations:

Capability

• Extraction

Policy Enforcement Point (PEP) and direction

• In (provider)

node

Configured with a security policy and binding which defines that a username taken is present. You can use the default policy and binding WSS10Default; see "Default policy set and [bindings"](#page-2674-0) on page 2663.

Configured with a security profile that defines propagation; see ["Creating](#page-2595-0) a security profile" on page [2584](#page-2595-0)

The propagation of a username token into the SOAP WS-Security header, from the token present in either the mapped or the source identity fields in the properties folder, is supported in the following configuration. See ["Identity"](#page-2565-0) on page 2554.

Capability

• Propagate

Policy Enforcement Point (PEP) and direction

• Out (consumer)

node node

Configured with a security profile that defines propagation; for example, Default Propagation. See ["Security](#page-2563-0) profiles" on page 2552

# <span id="page-2688-0"></span>**X.509 certificate token capabilities**

Various WS-Services Security X.509 certificate token profile standards are supported by IBM App Connect Enterprise.

For details of using the X.509 certificates, see the following capabilities:

- "X.509 certificate token capabilities for [encryption"](#page-2688-1) on page 2677
- "X.509 certificate token capabilities for [decryption"](#page-2689-0) on page 2678
- "X.509 certificate token [capabilities](#page-2689-1) for signing" on page 2678
- "X.509 certificate token [capabilities](#page-2690-0) for verifying" on page 2679
- "X.509 certificate token capabilities for [authentication"](#page-2690-1) on page 2679
- "X.509 certificate token capabilities for [authorization"](#page-2690-2) on page 2679
- "X.509 certificate token [capabilities](#page-2691-1) for identity mapping" on page 2680
- "X.509 certificate token capabilities for extraction and [propagation"](#page-2691-2) on page 2680

# <span id="page-2688-1"></span>*X.509 certificate token capabilities for encryption*

For web services, you can complete encryption by using an X.509 certificate token.

X.509 certificate token encryption for providing message ["Confidentiality"](#page-2663-2) on page 2652 on outgoing SOAP messages from the integration node is supported in the following configurations:

Capability

• Encrypt (by using a partner public key)

Policy Enforcement Point (PEP) and direction

• Out (consumer)

node node

• Out (provider)

node

Configured with a policy set and binding defining the message ["Confidentiality"](#page-2665-0) on page 2654.

Trust Store or Policy Decision Point (PDP)

• Integration node Truststore; for more details, see "Viewing and setting keystore and [truststore](#page-2678-0) runtime properties at [integration](#page-2678-0) node level" on page 2667.

Encryption is not supported with external PDPs such as TFIM or LDAP.

# <span id="page-2689-0"></span>*X.509 certificate token capabilities for decryption*

For web services, you can complete decryption by using an X.509 certificate token.

X.509 certificate token decryption for incoming SOAP message ["Confidentiality"](#page-2663-2) on page 2652 is supported in the following configurations:

Capability

• Decrypt (by using an integration node private key)

Policy Enforcement Point (PEP) and direction.

• In (provider)

node

• In (consumer)

node node

Configured with a policy set and binding defining the message ["Confidentiality"](#page-2665-0) on page 2654.

Trust Store or Policy Decision Point (PDP).

• Integration node Truststore; for details, see "Viewing and setting keystore and [truststore](#page-2678-0) runtime properties at [integration](#page-2678-0) node level" on page 2667.

Decryption is not supported with external PDPs such as TFIM or LDAP.

### <span id="page-2689-1"></span>*X.509 certificate token capabilities for signing*

For web services, you can use an X.509 certificate token for signing.

X.509 certificate token signing for outgoing SOAP message ["Integrity"](#page-2663-3) on page 2652 is supported in the following configurations:

Capability

• Sign (by using an integration node private key)

Policy Enforcement Point (PEP) and direction

• Out (consumer)

node node

• Out (provider)

node

Configured with a policy set and binding defining the message ["Integrity"](#page-2666-1) on page 2655.

Trust Store or Policy Decision Point (PDP)

• Integration node Truststore; for details, see "Viewing and setting keystore and [truststore](#page-2678-0) runtime properties at [integration](#page-2678-0) node level" on page 2667.

Signing is not supported with an external PDP such as TFIM or LDAP.

# <span id="page-2690-0"></span>*X.509 certificate token capabilities for verifying*

For web services, you can verify a signing by using an X.509 certificate token profile.

X.509 certificate token verification of the ["Integrity"](#page-2663-3) on page 2652 of a signed incoming SOAP message is supported in the following configurations:

Capability

• Verify signature (by using a partner public key)

Policy Enforcement Point (PEP) and direction

• In (provider)

node

• In (consumer)

node node

Configured with a policy set and binding defining the message ["Integrity"](#page-2666-1) on page 2655

Trust Store or Policy Decision Point (PDP)

• Integration node Trust store; for details, see "Viewing and setting keystore and [truststore](#page-2678-0) runtime properties at [integration](#page-2678-0) node level" on page 2667.

Signature verification is not supported with an external PDP, such as TFIM or LDAP.

# <span id="page-2690-1"></span>*X.509 certificate token capabilities for authentication*

For web services, you can complete authentication by using an X.509 certificate token.

The X.509 certificate token ["Authentication"](#page-2662-1) on page 2651 of an incoming SOAP message is supported in the following configurations:

Capability

• Authenticate

Policy Enforcement Point (PEP) and direction

• In (provider)

node

Configured with a policy set and binding defining the certificate ["Authentication"](#page-2663-1) on page 2652.

Optionally configured with a security profile defining an external Policy Decision Point (PDP); see the [PDP](#page-2690-3) section that follows.

<span id="page-2690-3"></span>Trust Store or PDP

- Integration node Trust store; for details, see "Viewing and setting keystore and [truststore](#page-2678-0) runtime properties at [integration](#page-2678-0) node level" on page 2667.
- WS-Trust v1.3 STS

Configured by using a WS-Trust v1.3 STS security profile specifying authentication; see ["Creating](#page-2599-0) a security profile for [WS-Trust](#page-2599-0) V1.3 (TFIM V6.2)" on page 2588.

• TFIM V6.1

Configured by using a TFIM security profile specifying authentication; for details, see ["Creating](#page-2600-0) a [security](#page-2600-0) profile for TFIM V6.1" on page 2589.

Certificate authentication with an external LDAP PDP is not supported.

# <span id="page-2690-2"></span>*X.509 certificate token capabilities for authorization*

The X.509 certificate token is not supported for authorization in any configuration or direction.

# <span id="page-2691-1"></span>*X.509 certificate token capabilities for identity mapping*

For web services, you can map an identity by using an X.509 certificate token.

The integration node supports "Identity [mapping"](#page-2575-0) on page 2564 from an X.509 certificate token in an incoming SOAP message header to username tokens in the following configurations:

Capability

• Identity mapping

Policy Enforcement Point (PEP) and direction

• In (provider)

node

Configured with a policy set and binding defining the certificate ["Authentication"](#page-2663-1) on page 2652.

Configured with a security profile defining an external Policy Decision Point (PDP); see the [PDP](#page-2691-3) section that follows.

<span id="page-2691-3"></span>Trust Store or PDP

• TFIM V6.1

Configured by using a TFIM security profile specifying identity mapping; for details, see ["Creating](#page-2600-0) a [security](#page-2600-0) profile for TFIM V6.1" on page 2589.

• WS-Trust v1.3 STS (TFIM V6.2)

Configured by using a WS-Trust v1.3 STS security profile specifying identity mapping; for details, see ["Creating](#page-2599-0) a security profile for WS-Trust V1.3 (TFIM V6.2)" on page 2588.

Identity mapping is not supported with LDAP, or at outbound nodes.

Username tokens only can be propagated.

# <span id="page-2691-2"></span>*X.509 certificate token capabilities for extraction and propagation*

This topic describes integration node web services capability for extraction and propagation X.509 certificate token.

The integration node does not support propagation of an X.509 certificate.

The X.509 certificate token extraction is supported in the following configurations:

Capability

• Extraction

Policy Enforcement Point (PEP) and direction

• In (provider)

node

Configured with a policy set and binding defining the X.509 certificate is present; see ["Implementing](#page-2663-0) [WS-Security"](#page-2663-0) on page 2652.

Configured with a security profile defining propagation; see the ["Security](#page-2563-0) profiles" on page 2552.

# <span id="page-2691-0"></span>**SAML token capabilities**

This topic describes WS-Security SAML token capabilities of the integration node.

The integration node provides SAML pass-through support, which means that the mechanisms for subject confirmation are not enforced. The SAML token is extracted and passed to an external Security Token Service (STS) for validation. The STS to be used is specified on a security profile.

For information about using WS-Security SAML tokens, see the following topics:

• "SAML token [capabilities](#page-2692-0) for encryption, decryption, signing, and verifying" on page 2681

- "SAML token capabilities for [authentication](#page-2692-1) and authorization" on page 2681
- "SAML token [capabilities](#page-2692-2) for identity mapping" on page 2681
- "SAML token capabilities for extraction and [propagation"](#page-2693-1) on page 2682

# <span id="page-2692-0"></span>*SAML token capabilities for encryption, decryption, signing, and verifying*

The integration node provides SAML pass-through support, which means that the encryption, decryption, signing, and verifying mechanisms for achieving SAML subject confirmation are not enforced by the broker.

# <span id="page-2692-1"></span>*SAML token capabilities for authentication and authorization*

For web services, you can complete authentication and authorization using a SAML token.

The SAML token ["Authentication"](#page-2662-1) on page 2651 and ["Authorization"](#page-2573-0) on page 2562 are supported only in the following configuration:

Capability

- Authenticate
- Authorize

Policy Enforcement Point (PEP) and direction

• In (provider)

node

Configured with a security policy set and binding that defines that a SAML pass-through 1.1 or SAML pass-through 2.0 token is present for authentication; see ["Authentication"](#page-2663-1) on page 2652. The integration node provides only SAML pass-through support, which means that the SAML token is extracted and passed to an external Security Token Service (STS) for validation. The STS to be used is specified in a security profile. The STS processing can be used to implement authentication based on the SAML principal, and authorization based on SAML attributes.

Configured with a security profile defining the Policy Decision Point (PDP); see the [PDP](#page-2692-3) section that follows.

<span id="page-2692-3"></span>Trust Store or PDP

• WS-Trust v1.3 STS

Configured by using a WS-Trust v1.3 STS security profile specifying authentication, authorization or both; see ["Creating](#page-2599-0) a security profile for WS-Trust V1.3 (TFIM V6.2)" on page 2588.

# <span id="page-2692-2"></span>*SAML token capabilities for identity mapping*

This topic describes the integration node web services capability for identity mapping using a SAML token.

"Identity [mapping"](#page-2575-0) on page 2564 from a SAML identity token to a mapped SAML identity token is supported only in the following configurations:

Capability

• Identity mapping

Policy Enforcement Point (PEP) and direction

• In (provider)

node

Configured with a security policy set and bindings that specifies a SAML pass-though 1.1 or SAML passthrough 2.0 authentication token.

Configured with a security profile defining the external Policy Decision Point (PDP); see the [PDP](#page-2692-4) section that follows.

<span id="page-2692-4"></span>Trust store or PDP

• WS-Trust v1.3 STS

Configured by using a WS-Trust v1.3 STS security profile that specifies identity mapping; see ["Creating](#page-2599-0) a security profile for [WS-Trust](#page-2599-0) V1.3 (TFIM V6.2)" on page 2588.

# <span id="page-2693-1"></span>*SAML token capabilities for extraction and propagation*

This topic describes integration node capability for extraction, propagation, or both using a SAML token in web services.

The extraction of a SAML token into the Properties folder source ["Identity"](#page-2565-0) on page 2554 fields, is supported in the following configurations:

Capability

• Extraction

Policy Enforcement Point (PEP) and direction

• In (provider)

node

Configured with a security policy set and bindings that specifies a SAML pass-though 1.1 or SAML passthrough 2.0 authentication token.

Configured with a security profile that defines propagation; see ["Creating](#page-2595-0) a security profile" on page [2584](#page-2595-0)

The propagation of a SAML token into the SOAP WS-Security header, from the token present in either the mapped or the source identity fields in the properties folder, is supported in the following configuration. For more information, see ["Identity"](#page-2565-0) on page 2554.

Capability

• Propagate

Policy Enforcement Point (PEP) and direction

• Out (consumer)

node node

Configured with a security profile that defines propagation. For more information, see ["Security](#page-2563-0) profiles" on page [2552](#page-2563-0).

Configured with a security policy set and bindings that specifies SAML pass-though 1.1 or SAML passthrough 2.0 authentication token.

# <span id="page-2693-0"></span>**Kerberos token capabilities**

This topic describes WS-Security Kerberos token capabilities of the integration node.

For details of using WS-Security Kerberos tokens, see the following topics:

- "Kerberos token [capabilities](#page-2693-2) for encryption, decryption, signing, and verifying" on page 2682
- "Kerberos token capabilities for [authentication](#page-2694-0) and authorization" on page 2683
- "Kerberos token [capabilities](#page-2694-1) for identity mapping" on page 2683
- "Kerberos token capabilities for extraction and [propagation"](#page-2695-1) on page 2684

# <span id="page-2693-2"></span>*Kerberos token capabilities for encryption, decryption, signing, and verifying*

You can use Kerberos tokens for encryption, decryption, signing, and verifying.

Kerberos token encryption for providing message ["Confidentiality"](#page-2663-2) on page 2652 and ["Integrity"](#page-2663-3) on page [2652](#page-2663-3) on outgoing SOAP messages from the integration node is supported in the following configurations: Capability

- Encrypt, by using a Kerberos Key Distribution Center (KDC)
- Decrypt, by using the Kerberos keytab file

Policy Enforcement Point (PEP) and direction

• In (provider)

node

• In (consumer)

node node

Configured with a policy set and binding defining the message ["Integrity"](#page-2666-1) on page 2655

• Out (consumer)

node node

• Out (provider)

node

Configured with a Kerberos policy set and binding.

Trust Store or Policy Decision Point (PDP)

• Kerberos KDC.

# <span id="page-2694-0"></span>*Kerberos token capabilities for authentication and authorization*

This topic describes the integration node web services capability for authentication, authorization, or both using a Kerberos token.

Kerberos is not applicable to authorization. Kerberos token encryption for providing message ["Authentication"](#page-2663-1) on page 2652 on outgoing SOAP messages from the integration node is supported in the following configurations:

Capability

• Authenticate using a Kerberos keytab file.

Policy Enforcement Point (PEP) and direction

• In (provider)

node

• In (consumer)

node node

Configured with a policy set and binding defining the message ["Integrity"](#page-2666-1) on page 2655

Trust Store or Policy Decision Point (PDP)

• Kerberos keytab file.

# <span id="page-2694-1"></span>*Kerberos token capabilities for identity mapping*

This topic describes integration node web services capability for identity mapping using a Kerberos token.

Kerberos tickets from SOAP nodes are not supported for token mapping with an external Security Token Service (STS) configured in the security profile.

On the Inbound route, with SOAPInput and SOAPAsyncResponse nodes, the presence of a security profile with propagation enabled causes the Kerberos Service Principal Name (SPN) to be placed in the properties tree as a Username token.

On the Outbound route, with SOAPRequest and SOAPAsyncRequest nodes, identity propagation can be used to provide the Kerberos Key Distribution Center (KDC) credentials. Arrange for the KDC credentials to be set as a Username and password token in the properties tree and associate the SOAP node with a security profile that specifies propagation; otherwise the KDC credentials are obtained using the Kerberos resource credentials that are created using the **mqsisetdbparms** command.

# <span id="page-2695-1"></span>*Kerberos token capabilities for extraction and propagation*

This topic describes integration node capability for extraction, propagation, or both using a Kerberos token in web services.

Kerberos tickets from SOAP nodes are not supported for token extraction and propagation with an external Security Token Service (STS) configured in the security profile.

On the Inbound route, with SOAPInput and SOAPAsyncResponse nodes, the presence of a security profile with propagation enabled causes the Kerberos Service Principal Name (SPN) to be placed in the properties tree as a Username token.

On the Outbound route, with SOAPRequest and SOAPAsyncRequest nodes, identity propagation can be used to provide the Kerberos Key Distribution Center (KDC) credentials. Arrange for the KDC credentials to be set as a Username and password token in the properties tree and associate the SOAP node with a security profile that specifies propagation; otherwise the KDC credentials are obtained using the Kerberos resource credentials that are created using the **mqsisetdbparms** command.

# <span id="page-2695-0"></span>**LTPA token capabilities**

This topic describes WS-Security LTPA token capabilities of the integration node.

The integration node provides LTPA pass-through support, which means that the LTPA token is extracted and passed to an external Security Token Service (STS) for validation. The STS to be used is specified on a security profile.

For information about using WS-Security LTPA tokens, see the following topics:

- "LTPA token [capabilities](#page-2695-2) for encryption, decryption, signing, and verifying" on page 2684
- "LTPA token capabilities for [authentication](#page-2695-3) and authorization" on page 2684
- "LTPA token [capabilities](#page-2696-0) for identity mapping" on page 2685
- "LTPA token capabilities for extraction and [propagation"](#page-2696-1) on page 2685

# <span id="page-2695-2"></span>*LTPA token capabilities for encryption, decryption, signing, and verifying*

This topic describes integration node web services capability for encryption, decryption, signing, and verifying using LTPA tokens.

The LTPA token is not applicable, or supported, for the following in any configuration or direction:

- Encryption
- Decryption
- Signing
- Verifying

#### <span id="page-2695-3"></span>*LTPA token capabilities for authentication and authorization*

For web services, you can complete authentication and authorization using an LTPA token.

The LTPA token ["Authentication"](#page-2662-1) on page 2651 and ["Authorization"](#page-2573-0) on page 2562 are supported only in the following configuration:

Capability

- Authenticate
- Authorize

Policy Enforcement Point (PEP) and direction

• In (provider)

node

Configured with a security policy set and binding that defines that an LTPA token is present for authentication; see ["Authentication"](#page-2663-1) on page 2652. The integration node provides only LTPA passthrough support, which means that the LTPA token is extracted and passed to an external Security Token Service (STS) for validation. The STS to be used is specified in a security profile. The STS processing can be used to implement authentication and authorization based on the LTPA principal and realm.

Configured with a security profile defining the Policy Decision Point (PDP); see the [PDP](#page-2696-2) section that follows.

<span id="page-2696-2"></span>Trust Store or PDP

• WS-Trust v1.3 STS

Configured by using a WS-Trust v1.3 STS security profile specifying authentication, authorization or both; see ["Creating](#page-2599-0) a security profile for WS-Trust V1.3 (TFIM V6.2)" on page 2588.

# <span id="page-2696-0"></span>*LTPA token capabilities for identity mapping*

This topic describes the integration node web services capability for identity mapping using an LTPA token.

"Identity [mapping"](#page-2575-0) on page 2564 from or to an LTPA identity token is supported only in the following configurations:

Capability

• Identity mapping

Policy Enforcement Point (PEP) and direction

• In (provider)

node

Configured with a security policy set and bindings that specifies an LTPA pass-through authentication token.

Configured with a security profile defining the external Policy Decision Point (PDP); see the [PDP](#page-2696-3) section that follows.

<span id="page-2696-3"></span>Trust store or PDP

• WS-Trust v1.3 STS

Configured by using a WS-Trust v1.3 STS security profile that specifies identity mapping; see ["Creating](#page-2599-0) a security profile for [WS-Trust](#page-2599-0) V1.3 (TFIM V6.2)" on page 2588.

# <span id="page-2696-1"></span>*LTPA token capabilities for extraction and propagation*

This topic describes integration node capability for extraction, propagation, or both using an LTPA token in web services.

The extraction of an LTPA token into the Properties folder source ["Identity"](#page-2565-0) on page 2554 fields, is supported in the following configurations:

Capability

• Extraction

Policy Enforcement Point (PEP) and direction

• In (provider)

node

Configured with a security policy set and bindings that specifies an LTPA pass-though authentication token.

Configured with a security profile that defines propagation; see ["Creating](#page-2595-0) a security profile" on page [2584](#page-2595-0)

The propagation of an LTPA token into the SOAP WS-Security header, from the token present in either the mapped or the source identity fields in the properties folder, is supported in the following configuration. For more information, see ["Identity"](#page-2565-0) on page 2554.

Capability

• Propagate

Policy Enforcement Point (PEP) and direction

• Out (consumer)

node node

Configured with a security profile that defines propagation. For more information, see ["Security](#page-2563-0) profiles" on page [2552](#page-2563-0).

Configured with a security policy set and bindings that specifies an LTPA pass-through authentication token.

