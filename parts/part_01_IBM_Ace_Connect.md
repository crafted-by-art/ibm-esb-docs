# Part 1: IBM App Connect Enterprise 12.0 User Guide

**Navigation:** [Index](../index.md) | [Next: Part 2 (Chapters 3-4)](part_02_IBM_Ace_Connect.md)

## Contents of Part 1 (Chapters 1-2)
- Chapter 1: Planning your IBM App Connect Enterprise solution
- Chapter 2: Migrating

---

IBM App Connect Enterprise 12.0

# *IBM App Connect Enterprise 12.0; User Guide*

![](_page_0_Picture_2.jpeg)

#### **Note**

Before using this information and the product it supports, read the information in ["Notices"](#page-3088-0) on page [3077](#page-3088-0).

| Chapter<br>1.<br>Planning<br>your<br>IBM<br>App<br>Connect<br>Enterprise solution                                                                                                                     | 1  |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----|
| Finding<br>the<br>latest<br>information                                                                                                                                                               | 1  |
| Understanding<br>your<br>data<br>and<br>message<br>processing<br>requirements1                                                                                                                        |    |
| Choosing<br>your<br>IBM<br>App<br>Connect<br>Enterprise<br>edition<br>and<br>operation<br>mode                                                                                                        | 2  |
| Operation<br>modes3                                                                                                                                                                                   |    |
| Restrictions<br>that<br>apply<br>in<br>each<br>operation<br>mode                                                                                                                                      | 5  |
| License<br>requirements                                                                                                                                                                               | 5  |
| Installing<br>IBM<br>License<br>Service<br>and<br>adding<br>annotations<br>for<br>IBM<br>App<br>Connect<br>Enterprise                                                                                 |    |
| containers6                                                                                                                                                                                           |    |
| Planning an IBM<br>App<br>Connect<br>Enterprise<br>environment                                                                                                                                        | 8  |
| Planning<br>the<br>high-level<br>infrastructure8                                                                                                                                                      |    |
| Business<br>planning11                                                                                                                                                                                |    |
| Cloud<br>overview12                                                                                                                                                                                   |    |
| Performance<br>planning16                                                                                                                                                                             |    |
| Planning<br>for<br>security17                                                                                                                                                                         |    |
| Replicating<br>your<br>environment<br>for<br>multiple<br>users17                                                                                                                                      |    |
|                                                                                                                                                                                                       |    |
| Chapter<br>2.<br>Migrating                                                                                                                                                                            | 19 |
| Preparing<br>for<br>migration                                                                                                                                                                         | 19 |
| Supported<br>migration<br>paths20                                                                                                                                                                     |    |
| Migration<br>planning                                                                                                                                                                                 | 20 |
| Behavioral<br>changes<br>in<br>Version<br>12.0                                                                                                                                                        | 22 |
| IBM MQ<br>and<br>migration                                                                                                                                                                            | 28 |
| IBM<br>App<br>Connect<br>Enterprise<br>migration<br>options29                                                                                                                                         |    |
| Example<br>migration<br>scenarios                                                                                                                                                                     | 29 |
| Performing<br>pre-migration<br>tasks41                                                                                                                                                                |    |
| Backing<br>up<br>resources<br>before<br>migration41                                                                                                                                                   |    |
| Updating ODBC definitions42                                                                                                                                                                           |    |
| Running the Transformation<br>Advisor<br>tool44                                                                                                                                                       |    |
| Migrating<br>to<br>IBM<br>App<br>Connect<br>Enterprise 12.057                                                                                                                                         |    |
| Performing<br>extract<br>migration<br>of<br>an<br>integration<br>node<br>or<br>integration<br>server57                                                                                                |    |
| Performing<br>parallel<br>migration<br>for<br>an<br>integration<br>node61                                                                                                                             |    |
| Migrating<br>development<br>resources62                                                                                                                                                               |    |
| Performing<br>post-migration<br>tasks                                                                                                                                                                 | 64 |
| Setting<br>up<br>a<br>command<br>environment64                                                                                                                                                        |    |
| Reconfiguring<br>administration<br>security                                                                                                                                                           | 65 |
| Setting<br>up<br>a<br>global<br>cache65                                                                                                                                                               |    |
| Migrating<br>deployable<br>resources                                                                                                                                                                  | 66 |
|                                                                                                                                                                                                       |    |
| Chapter<br>3.<br>Installing<br>and<br>uninstalling<br>IBM<br>App<br>Connect<br>Enterprise69                                                                                                           |    |
| Installing<br>IBM<br>App<br>Connect<br>Enterprise69                                                                                                                                                   |    |
| Coexistence<br>of<br>IBM<br>App<br>Connect<br>Enterprise 12.0<br>with<br>previous<br>versions                                                                                                         | 70 |
| Preparing<br>the<br>system71                                                                                                                                                                          |    |
| Installing<br>the<br>software75                                                                                                                                                                       |    |
| Setting<br>up<br>a<br>command<br>environment83                                                                                                                                                        |    |
| Configuring<br>your<br>IBM<br>App<br>Connect<br>Enterprise<br>installation<br>to<br>conform<br>to<br>your<br>license                                                                                  | 85 |
| Configuring<br>the<br>web<br>user<br>interface87                                                                                                                                                      |    |
| Applying<br>service<br>to<br>IBM<br>App<br>Connect<br>Enterprise90<br>Applying<br>service<br>to<br>an<br>integration<br>node<br>that<br>starts<br>under<br>the<br>control<br>of<br>an<br>IBM MQ queue |    |
| manager92                                                                                                                                                                                             |    |
|                                                                                                                                                                                                       |    |

| Uninstalling<br>IBM<br>App<br>Connect<br>Enterprise93                                                                           |         |
|---------------------------------------------------------------------------------------------------------------------------------|---------|
| Uninstalling<br>on<br>Windows                                                                                                   | 93      |
| Uninstalling<br>on<br>Linux and UNIX<br>systems94                                                                               |         |
| Uninstalling<br>language<br>packs<br>from<br>the<br>IBM<br>App<br>Connect<br>Enterprise<br>Toolkit94                            |         |
| Installing<br>and<br>uninstalling<br>complementary<br>products96                                                                |         |
| Installing<br>IBM MQ96                                                                                                          |         |
| Installing<br>IBM<br>License<br>Metric<br>Tool                                                                                  | 100     |
|                                                                                                                                 |         |
| Chapter<br>4.<br>Configuring<br>IBM<br>App<br>Connect<br>Enterprise103                                                          |         |
| Configuring<br>the<br>IBM<br>App<br>Connect<br>Enterprise<br>Toolkit103                                                         |         |
| Starting<br>the<br>App<br>Connect<br>Enterprise<br>Toolkit104                                                                   |         |
| Changing IBM<br>App<br>Connect<br>Enterprise<br>Toolkit<br>preferences                                                          | 105     |
| Changing<br>workbench<br>capabilities                                                                                           | 106     |
| Configuring<br>CVS<br>to<br>run<br>with<br>the<br>IBM<br>App<br>Connect<br>Enterprise<br>Toolkit107                             |         |
| Configuring<br>the<br>IBM<br>App<br>Connect<br>Enterprise<br>Toolkit<br>to<br>run<br>Rational<br>ClearCase107                   |         |
| Creating<br>a<br>working<br>set                                                                                                 | 108     |
| Integrating<br>the<br>Rational<br>Team<br>Concert client with the IBM<br>App<br>Connect<br>Enterprise<br>Toolkit                | 109     |
| Configuring<br>App<br>Connect<br>Enterprise<br>to<br>run<br>on<br>premises<br>(on<br>a<br>physical<br>or<br>virtual<br>machine) | 110     |
| Configuring<br>App<br>Connect<br>Enterprise<br>to<br>run<br>in<br>a<br>container111                                             |         |
| Configuring<br>App<br>Connect<br>Enterprise<br>to<br>run<br>in<br>Docker                                                        | 111     |
| Docker<br>support<br>on<br>Linux<br>systems                                                                                     | 112     |
| Stopping<br>an<br>IBM<br>App<br>Connect<br>Enterprise<br>Docker<br>container112                                                 |         |
| Building a sample IBM<br>App<br>Connect<br>Enterprise<br>image<br>using<br>Docker113                                            |         |
| Configuring<br>integration<br>nodes                                                                                             | 113     |
| Creating<br>an<br>integration<br>node                                                                                           | 114     |
| Configuring<br>an<br>integration<br>node<br>by<br>modifying<br>the<br>node.conf.yaml<br>file                                    | 118     |
| Verifying<br>an<br>integration<br>node120                                                                                       |         |
| Configuring<br>integration<br>nodes<br>for<br>high<br>availability120                                                           |         |
| Deleting<br>an<br>integration<br>node165                                                                                        |         |
| Configuring<br>an<br>integration<br>node<br>as<br>an<br>IBM MQ<br>service166                                                    |         |
| Starting<br>and<br>stopping<br>an<br>integration<br>node<br>as<br>an<br>IBM MQ<br>service                                       | 166     |
| Configuring<br>integration<br>servers                                                                                           | 167     |
| Creating<br>an<br>integration<br>server                                                                                         | 168     |
| Configuring<br>an<br>integration<br>server<br>by<br>modifying<br>the<br>server.conf.yaml<br>file172                             |         |
| Deleting<br>an<br>integration<br>server175                                                                                      |         |
| Configuring<br>encrypted<br>security<br>credentials                                                                             | 177     |
| Configuring<br>security<br>credentials<br>for<br>an<br>independent<br>integration<br>server<br>in<br>the<br>server.conf.yaml    | file178 |
| Configuring<br>a<br>default<br>application<br>for<br>an<br>integration<br>server181                                             |         |
| Configuring<br>the<br>environment<br>to<br>access<br>external<br>applications<br>and<br>resources                               | 182     |
| Configuring<br>databases182                                                                                                     |         |
| Configuring<br>properties<br>to<br>connect<br>to<br>external<br>resources                                                       | 208     |
| Configuring<br>internal<br>resources<br>required<br>by<br>message<br>flows                                                      | 229     |
| Configuring<br>the<br>storage<br>of<br>events<br>for<br>aggregation<br>nodes229                                                 |         |
| Configuring<br>the<br>storage<br>of<br>events<br>for<br>Collector nodes                                                         | 231     |
| Configuring<br>the<br>storage<br>of<br>events<br>for<br>Resequence nodes                                                        | 232     |
| Configuring<br>the<br>storage<br>of<br>events<br>for<br>timeout<br>nodes                                                        | 234     |
| Configuring<br>the<br>XPath<br>cache235                                                                                         |         |
| Configuring<br>monitoring<br>event<br>sources<br>by<br>using<br>a<br>monitoring<br>profile                                      | 236     |
| Changing locales                                                                                                                | 237     |
|                                                                                                                                 |         |
| Changing<br>your<br>locale<br>on<br>Linux and UNIX<br>systems237                                                                |         |
| Changing<br>your<br>locale<br>on<br>Windows239<br>Code<br>page<br>converters239                                                 |         |
|                                                                                                                                 |         |
| Chapter<br>5.<br>Administering<br>IBM<br>App<br>Connect<br>Enterprise243                                                        |         |
| Managing<br>integration<br>nodes                                                                                                | 243     |
| Connecting<br>to<br>an<br>integration<br>node<br>by<br>creating<br>a<br>.broker file244                                         |         |
| Connecting<br>to<br>an<br>integration<br>node<br>by<br>using<br>the<br>Toolkit                                                  | 245     |

| Starting<br>and<br>stopping<br>an<br>integration<br>node247                                                                           |     |
|---------------------------------------------------------------------------------------------------------------------------------------|-----|
| Viewing<br>integration<br>node<br>properties249                                                                                       |     |
| Managing<br>integration<br>servers                                                                                                    | 249 |
| Starting<br>an<br>integration<br>server                                                                                               | 250 |
| Stopping<br>an<br>integration<br>server254                                                                                            |     |
| Connecting<br>to<br>an<br>integration<br>server<br>by<br>using<br>the<br>Toolkit                                                      | 255 |
| Connecting<br>to<br>an<br>independent<br>integration<br>server<br>from<br>the<br>Toolkit<br>by<br>specifying<br>a<br>userid<br>and    |     |
| password256                                                                                                                           |     |
| Viewing<br>integrations<br>by<br>using<br>an<br>IBM<br>App<br>Connect<br>Dashboard258                                                 |     |
| Starting<br>an<br>IBM<br>App<br>Connect<br>Dashboard<br>by<br>using<br>the<br>command258<br>Dashboard                                 |     |
|                                                                                                                                       |     |
| Logging<br>in<br>and<br>out<br>of<br>an<br>IBM<br>App<br>Connect<br>Dashboard260                                                      |     |
| Configuring<br>an<br>integration<br>server<br>to<br>connect<br>to<br>an<br>IBM<br>App<br>Connect<br>Dashboard261                      |     |
| Creating<br>connections<br>in<br>an<br>IBM<br>App<br>Connect<br>Dashboard264                                                          |     |
| Viewing<br>integration<br>servers<br>that<br>are<br>connected<br>to<br>an<br>IBM<br>App<br>Connect<br>Dashboard                       | 266 |
| Viewing<br>the<br>state<br>of<br>integration<br>servers<br>that<br>are<br>connected<br>to<br>an<br>IBM<br>App<br>Connect<br>Dashboard | 268 |
| Viewing<br>information<br>from<br>deployed<br>resources<br>in<br>an<br>IBM<br>App<br>Connect<br>Dashboard                             | 269 |
| Sharing<br>connection<br>information<br>with<br>other<br>users<br>in<br>an<br>IBM<br>App<br>Connect<br>Dashboard                      | 270 |
| Managing<br>resources                                                                                                                 | 271 |
| Managing data caching271                                                                                                              |     |
| Listing<br>database<br>connections314                                                                                                 |     |
| Quiescing a database                                                                                                                  | 314 |
| Using<br>a<br>JDBC<br>connection<br>pool<br>to<br>manage<br>database<br>resources<br>used<br>by<br>an<br>integration<br>server315     |     |
| Managing<br>deployed<br>resources316                                                                                                  |     |
| Setting<br>the<br>start<br>mode<br>of<br>message<br>flows<br>and<br>applications<br>at<br>run<br>time316                              |     |
| Starting<br>or<br>stopping<br>deployed<br>resources                                                                                   | 317 |
| Viewing<br>version<br>information<br>and<br>custom<br>keyword<br>values<br>in<br>your<br>deployed<br>solutions                        | 319 |
| Deleting<br>deployed<br>resources                                                                                                     | 319 |
| Deleting<br>deployed<br>policies322                                                                                                   |     |
| Managing<br>a<br>deployed<br>REST<br>API323                                                                                           |     |
| Overriding<br>properties<br>at<br>run<br>time<br>with<br>policies324                                                                  |     |
| Policies<br>overview                                                                                                                  | 324 |
| Creating<br>policies<br>with<br>the<br>IBM<br>App<br>Connect<br>Enterprise<br>Toolkit327                                              |     |
| Overriding<br>deployed<br>policies<br>at<br>run<br>time<br>with<br>the<br>overrides<br>directory                                      | 328 |
| Configuring<br>a<br>default<br>policy<br>project329                                                                                   |     |
| Viewing<br>administration<br>activity<br>in<br>the<br>admin<br>log330                                                                 |     |
| Filtering<br>admin<br>log<br>entries<br>in<br>the<br>web<br>user<br>interface331                                                      |     |
| Writing<br>admin<br>log<br>entries<br>to<br>a<br>file                                                                                 | 332 |
| Configuring<br>administration<br>logging                                                                                              | 333 |
|                                                                                                                                       |     |
| Managing<br>resources<br>by<br>using<br>the<br>administration<br>REST<br>API                                                          | 334 |
| Administering<br>integration<br>servers<br>by<br>using<br>the<br>administration<br>REST<br>API                                        | 335 |
| Using<br>trace<br>through<br>the<br>administration<br>REST<br>API345                                                                  |     |
| Monitoring<br>by<br>using<br>the<br>administration<br>REST<br>API                                                                     | 364 |
| Administering<br>applications,<br>REST<br>APIs,<br>and<br>integration<br>services<br>by<br>using<br>the<br>administration             |     |
| REST<br>API388                                                                                                                        |     |
| Administering<br>message<br>flows<br>by<br>using<br>the<br>administration<br>REST<br>API417                                           |     |
| Using<br>resources<br>statistics<br>through<br>the<br>administration<br>REST<br>API432                                                |     |
| Setting<br>message<br>flow<br>user-defined<br>properties<br>at<br>run<br>time<br>by<br>using<br>the<br>administration<br>REST         |     |
| API436                                                                                                                                |     |
| Updating<br>the<br>HTTPS<br>Connector<br>resource<br>manager<br>by<br>using<br>the<br>administration<br>REST<br>API440                |     |
| Managing<br>resources<br>by<br>using<br>the<br>IBM<br>Integration<br>API444                                                           |     |
| Configuring<br>an<br>environment<br>for<br>developing<br>and<br>running<br>custom<br>integration<br>applications444                   |     |
| Connecting<br>to<br>an<br>integration<br>node<br>from<br>a<br>custom<br>integration<br>application447                                 |     |
| Navigating<br>integration<br>nodes<br>and<br>integration<br>node<br>resources449                                                      |     |
| Deploying<br>resources<br>to<br>the<br>integration<br>node452                                                                         |     |
| Managing<br>integration<br>nodes<br>by<br>using<br>JavaCompute nodes454                                                               |     |
| Creating<br>objects455                                                                                                                |     |
| Developing<br>applications<br>using<br>the<br>IBM<br>Integration<br>API:<br>Example<br>code455                                        |     |
| The IBM<br>Integration<br>API samples467                                                                                              |     |

| Managing<br>resources<br>by<br>using<br>the<br>IBM<br>App<br>Connect<br>Enterprise<br>web<br>user<br>interface469<br>Applying<br>a<br>user-defined<br>property<br>override<br>in<br>the<br>IBM<br>App<br>Connect<br>Enterprise<br>web<br>user |            |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|
| interface<br>Removing<br>a<br>user-defined<br>property<br>override<br>in<br>the<br>IBM<br>App<br>Connect<br>Enterprise<br>web<br>user<br>interface                                                                                            | 469<br>470 |
| Update<br>the<br>message<br>flow<br>thread<br>pool<br>by<br>using<br>the<br>IBM<br>App<br>Connect<br>Enterprise<br>web<br>user                                                                                                                |            |
| interface                                                                                                                                                                                                                                     | 472        |
| Administering<br>Java applications473                                                                                                                                                                                                         |            |
| Tuning<br>JVM<br>parameters473                                                                                                                                                                                                                |            |
| Configuring<br>class<br>loaders<br>for<br>Java<br>user-defined<br>nodes473                                                                                                                                                                    |            |
| Configuring<br>class<br>loaders<br>for<br>JavaCompute nodes473                                                                                                                                                                                |            |
| Configuring<br>class<br>loaders<br>for<br>ESQL<br>routines                                                                                                                                                                                    | 474        |
| Changing<br>the<br>location<br>of<br>the<br>IBM<br>App<br>Connect<br>Enterprise<br>working<br>directory                                                                                                                                       | 474        |
| Changing<br>the<br>location<br>of<br>the<br>working<br>directory<br>on<br>Windows<br>systems474                                                                                                                                               |            |
| Changing<br>the<br>location<br>of<br>the<br>working<br>directory<br>on<br>Linux                                                                                                                                                               | 475        |
| Backing up the IBM<br>App<br>Connect<br>Enterprise<br>Toolkit<br>workspace476                                                                                                                                                                 |            |
| Backing<br>up<br>resources477                                                                                                                                                                                                                 |            |
| Backing<br>up<br>the<br>integration<br>node477<br>Restoring<br>the<br>integration<br>node                                                                                                                                                     | 478        |
| Chapter<br>6.<br>Developing<br>integration<br>solutions                                                                                                                                                                                       | 481        |
| Developing<br>message<br>flows                                                                                                                                                                                                                | 482        |
| Message<br>flows<br>overview483                                                                                                                                                                                                               |            |
| Managing<br>message<br>flow<br>resources572                                                                                                                                                                                                   |            |
| Designing<br>a<br>message<br>flow583                                                                                                                                                                                                          |            |
| Defining<br>message<br>flow<br>content614                                                                                                                                                                                                     |            |
| Testing<br>and<br>troubleshooting<br>message<br>flows647                                                                                                                                                                                      |            |
| Message<br>flow<br>behavior690                                                                                                                                                                                                                |            |
| Connecting client applications737                                                                                                                                                                                                             |            |
| Routing<br>messages1233                                                                                                                                                                                                                       |            |
| Transforming<br>and<br>enriching<br>messages1249                                                                                                                                                                                              |            |
| Processing<br>events1819                                                                                                                                                                                                                      |            |
| Handling<br>errors<br>in<br>message<br>flows                                                                                                                                                                                                  | 1883       |
| Developing<br>integration<br>tests1891                                                                                                                                                                                                        |            |
| Integration<br>testing<br>overview1893                                                                                                                                                                                                        |            |
| Developing<br>integration<br>tests<br>by<br>using<br>the<br>IBM<br>App<br>Connect<br>Enterprise<br>Toolkit1894                                                                                                                                |            |
| Generating<br>tests<br>from<br>recorded<br>messages<br>in<br>a<br>message<br>flow1908                                                                                                                                                         |            |
| Testing<br>a<br>sequence<br>of<br>message<br>flow<br>nodes<br>in<br>a<br>single<br>test<br>case                                                                                                                                               | 1912       |
| Editing<br>a<br>message<br>assembly1921                                                                                                                                                                                                       |            |
| Running<br>integration<br>tests1932                                                                                                                                                                                                           |            |
| Example<br>message<br>flow<br>node<br>tests1938                                                                                                                                                                                               |            |
| Developing<br>integration<br>solutions<br>from<br>scratch1941                                                                                                                                                                                 |            |
| Resource<br>management<br>overview1942                                                                                                                                                                                                        |            |
| Creating<br>an<br>application                                                                                                                                                                                                                 | 1963       |
| Creating<br>resources<br>in<br>an<br>application1964                                                                                                                                                                                          |            |
| Creating<br>a<br>library                                                                                                                                                                                                                      | 1964       |
| Creating<br>resources<br>in<br>a<br>library1965                                                                                                                                                                                               |            |
| Creating<br>a<br>broker<br>schema1966                                                                                                                                                                                                         |            |
| Creating<br>a<br>solution<br>based<br>on<br>WSDL<br>or<br>XSD<br>files                                                                                                                                                                        | 1967       |
| Creating<br>a<br>solution<br>based<br>on<br>an<br>existing<br>message<br>set1968                                                                                                                                                              |            |
| Creating<br>an<br>integration<br>project1969                                                                                                                                                                                                  |            |
| Creating<br>resources<br>in<br>an<br>integration<br>project1970                                                                                                                                                                               |            |
| Converting<br>existing<br>projects<br>to<br>applications<br>and<br>libraries1970                                                                                                                                                              |            |
| Converting<br>between<br>applications<br>and<br>libraries1974                                                                                                                                                                                 |            |
| Referencing<br>resources<br>from<br>a<br>container                                                                                                                                                                                            | 1975       |
| Focusing<br>on<br>an<br>application<br>or<br>library                                                                                                                                                                                          | 1981       |
| Deleting an<br>integration<br>project                                                                                                                                                                                                         | 1982       |

| Chapter<br>7.<br>Deploying<br>integration<br>solutions                                                                          | 2463       |
|---------------------------------------------------------------------------------------------------------------------------------|------------|
|                                                                                                                                 |            |
| Packaging<br>and<br>distributing<br>user-defined<br>extensions2449                                                              |            |
| Developing<br>user-defined<br>exits                                                                                             | 2443       |
| Developing<br>user-defined<br>parsers2434                                                                                       |            |
| Developing<br>user-defined<br>nodes2371                                                                                         |            |
| Developing<br>connectors2351                                                                                                    |            |
| Implementing<br>the<br>supplied<br>user-defined<br>extension<br>samples2350                                                     |            |
| User-defined<br>extensions<br>overview                                                                                          | 2321       |
| Developing<br>user-defined<br>extensions2321                                                                                    |            |
| Importing<br>files<br>from<br>the<br>file<br>system<br>into<br>the<br>IBM<br>App<br>Connect<br>Enterprise<br>Toolkit            | 2319       |
| Applying<br>a<br>Quick<br>Fix<br>to<br>a<br>task<br>list<br>error2318                                                           |            |
| Message<br>Sets:<br>Working<br>with<br>message<br>sets                                                                          | 2247       |
| Working<br>with<br>JSON<br>schema<br>files2245                                                                                  |            |
| Working<br>with<br>XML<br>schema<br>files2242                                                                                   |            |
| Working<br>with<br>DFDL<br>schema<br>files2220                                                                                  |            |
| How<br>to<br>model<br>data<br>with<br>DFDL2213                                                                                  |            |
| Modeling<br>different<br>data<br>formats2207                                                                                    |            |
| Message<br>modeling<br>overview2134                                                                                             |            |
| Constructing<br>message<br>models                                                                                               | 2133       |
| User-defined<br>patterns                                                                                                        | 2067       |
| Getting<br>patterns<br>from<br>the<br>GitHub<br>repository2067                                                                  |            |
| Using<br>patterns2058                                                                                                           |            |
| Patterns2057                                                                                                                    |            |
| Developing<br>integration<br>solutions<br>by<br>using<br>patterns2056                                                           |            |
| Pushing<br>REST<br>APIs<br>to<br>IBM API Connect2046                                                                            |            |
| Packaging<br>and<br>deploying<br>a<br>REST<br>API                                                                               | 2045       |
| Creating<br>a<br>new<br>REST<br>API<br>that<br>uses<br>artifacts<br>from<br>an<br>existing<br>REST<br>API2044                   |            |
| Permitting<br>web<br>browsers<br>to<br>access<br>a<br>REST<br>API<br>by<br>using<br>CORS                                        | 2043       |
| Securing<br>a<br>REST<br>API<br>by<br>using<br>HTTP<br>Basic<br>Authentication                                                  | 2042       |
| Securing<br>a<br>REST<br>API<br>by<br>using<br>HTTPS2041                                                                        |            |
| Handling<br>non-JSON<br>data<br>in<br>a<br>REST<br>API                                                                          | 2039       |
| Implementing<br>an<br>error<br>handler<br>in<br>a<br>REST<br>API                                                                | 2038       |
| Implementing<br>an<br>operation<br>for<br>REST<br>APIs<br>based<br>on<br>OpenAPI<br>3.0<br>documents                            | 2034       |
| documents                                                                                                                       | 2030       |
| Implementing<br>an<br>operation<br>in<br>a<br>REST<br>API<br>by<br>using<br>the<br>REST<br>API<br>Editor<br>for<br>Swagger<br>2 |            |
| Defining<br>resources,<br>models,<br>and<br>operations<br>in<br>a<br>REST<br>API<br>by<br>using<br>the<br>OpenAPI               | editor2029 |
| Defining<br>resources,<br>models,<br>and<br>operations<br>in<br>a<br>REST<br>API<br>by<br>using<br>the<br>REST<br>API<br>Editor | 2025       |
| Creating<br>a<br>REST<br>API2019                                                                                                |            |
| Restrictions<br>on<br>OpenAPI<br>3.0<br>documents2019                                                                           |            |
| OpenAPI 3.0                                                                                                                     | 2018       |
| Restrictions<br>on<br>Swagger<br>documents                                                                                      | 2018       |
| Swagger2015                                                                                                                     |            |
| REST<br>APIs                                                                                                                    | 2013       |
| Developing<br>integration<br>solutions<br>by<br>using<br>REST<br>APIs                                                           | 2011       |
| Integration<br>service<br>JavaScript client API1995                                                                             |            |
| Generating<br>an<br>integration<br>service<br>SOAP/HTTP<br>binding1995                                                          |            |
| Implementing an integration<br>service<br>error<br>handler<br>subflow1994                                                       |            |
| Implementing an<br>integration<br>service<br>operation1993                                                                      |            |
| Defining<br>the<br>operations<br>in<br>a<br>service<br>interface                                                                | 1989       |
| Creating<br>an<br>integration<br>service<br>from<br>a<br>Business<br>Process<br>Manager<br>integration<br>service1988           |            |
| Creating<br>an<br>integration<br>service based on a WSDL file1987                                                               |            |
| Creating<br>an<br>integration<br>service<br>from<br>scratch1986                                                                 |            |
| Integration<br>service<br>editor1985                                                                                            |            |
| Developing<br>integration<br>solutions<br>by<br>using<br>integration<br>services1984                                            |            |
| Exporting<br>XSD<br>schema<br>files<br>from<br>an<br>application<br>or<br>library1983                                           |            |
| Deleting a schema1983                                                                                                           |            |

| Deploying<br>integration<br>solutions<br>during<br>development                                        | 2464        |
|-------------------------------------------------------------------------------------------------------|-------------|
| Deployment<br>rules<br>and<br>guidelines2465                                                          |             |
| Packaging<br>integration<br>solutions                                                                 | 2465        |
| Version<br>and<br>keyword<br>information<br>for<br>deployable<br>resources2466                        |             |
| Creating<br>a<br>BAR file                                                                             | 2469        |
| Preparing<br>packaged<br>solutions<br>for<br>deployment2476                                           |             |
| Editing<br>configurable<br>properties<br>in<br>a<br>BAR file                                          | 2477        |
| Configuring<br>a<br>message<br>flow<br>at<br>deployment<br>time<br>with<br>user-defined<br>properties | 2478        |
| Adding<br>multiple<br>instances<br>of<br>a<br>message<br>flow<br>to<br>a<br>BAR file                  | 2479        |
| Deploying<br>integration<br>solutions<br>to<br>a<br>production<br>environment2480                     |             |
| Deploying<br>a<br>BAR<br>file<br>by<br>using<br>the<br>web<br>user<br>interface2480                   |             |
| Deploying<br>a<br>BAR<br>file<br>by<br>using<br>the<br>IBM<br>App<br>Connect<br>Enterprise<br>Toolkit | 2481        |
| Precompiling<br>and<br>deploying<br>a<br>BAR<br>file<br>by<br>using<br>the<br>mqsibar<br>command      | 2481        |
| Deploying<br>a<br>BAR<br>file<br>by<br>using<br>the<br>command<br>mqsideploy                          | 2482        |
| Deploying<br>a<br>BAR<br>file<br>by<br>using<br>the<br>IBM<br>Integration<br>API                      | 2483        |
| Deploying<br>a<br>BAR<br>file<br>to<br>IBM App Connect on IBM Cloud2484                               |             |
| Deploying<br>a<br>BAR<br>file<br>to<br>IBM App Connect<br>in<br>containers2484                        |             |
| Checking<br>the<br>results<br>of<br>deployment2485                                                    |             |
| Redeploying<br>integration<br>solutions<br>to<br>a<br>production<br>environment2487                   |             |
| Refreshing<br>the<br>contents<br>of<br>a<br>BAR file                                                  | 2488        |
|                                                                                                       |             |
| Chapter<br>8.<br>Security2491                                                                         |             |
| Security<br>overview2491                                                                              |             |
| Authorization<br>for<br>configuration<br>tasks                                                        | 2492        |
| Security<br>exits                                                                                     | 2492        |
| Public<br>key<br>cryptography2492                                                                     |             |
| Digital<br>certificates2493                                                                           |             |
| Digital<br>signatures2496                                                                             |             |
| Administration<br>security2497                                                                        |             |
| Administration<br>security<br>overview                                                                | 2497        |
| Setting<br>up<br>administration<br>security2504                                                       |             |
| Message<br>flow<br>security                                                                           | 2550        |
| Message<br>flow<br>security<br>overview2550                                                           |             |
| Setting<br>up<br>message<br>flow<br>security2583                                                      |             |
| Security<br>for<br>runtime<br>components                                                              | 2632        |
| Creating<br>user<br>IDs2633                                                                           |             |
| Controlling<br>access<br>to<br>IBM<br>App<br>Connect<br>Enterprise2633                                |             |
| Implementing<br>SSL<br>authentication                                                                 | 2635        |
| Security<br>for<br>the<br>IBM<br>App<br>Connect<br>Enterprise<br>Toolkit                              | 2648        |
| Routing<br>requests<br>through<br>an<br>HTTP<br>proxy<br>server<br>that<br>has<br>authentication      | enabled2649 |
| WS-Security2650                                                                                       |             |
| WS-Security<br>mechanisms                                                                             | 2651        |
| Implementing<br>WS-Security2652                                                                       |             |
| Kerberos-based<br>WS-Security2655                                                                     |             |
| Policy<br>sets2662                                                                                    |             |
| Message<br>flow<br>security<br>and<br>security<br>profiles2673                                        |             |
| WS-Security<br>capabilities                                                                           | 2674        |
|                                                                                                       |             |
| Chapter<br>9.<br>Performance,<br>monitoring,<br>and<br>workload<br>management                         | 2687        |
| Performance                                                                                           | 2688        |
| Performance<br>planning                                                                               | 2688        |
| Message<br>flow<br>design<br>and<br>performance2689                                                   |             |
| Code<br>design<br>and<br>performance2690                                                              |             |
| Analyzing<br>message<br>flow<br>performance2699                                                       |             |
| Analyzing<br>resource<br>performance                                                                  |             |
|                                                                                                       | 2739        |
| Tuning<br>the<br>integration<br>node2762<br>Troubleshooting<br>performance<br>problems2766            |             |

| Message<br>flow<br>monitoring2771                                                                                 |               |
|-------------------------------------------------------------------------------------------------------------------|---------------|
| Message<br>flow<br>monitoring<br>overview                                                                         | 2772          |
| Configuring<br>monitoring<br>for<br>message<br>flows2788                                                          |               |
| Configuring<br>and<br>subscribing<br>to<br>performance<br>and<br>monitoring<br>events2807                         |               |
| Configuring<br>the<br>publication<br>of<br>event<br>messages2807                                                  |               |
| Configuring<br>the<br>built-in<br>MQTT<br>pub/sub<br>broker                                                       | 2811          |
| Subscribing<br>to<br>event<br>message<br>topics2813                                                               |               |
| IBM<br>App<br>Connect<br>Enterprise<br>event<br>messages2816                                                      |               |
| Monitoring<br>business<br>transactions                                                                            | 2817          |
| Business<br>transaction<br>monitoring<br>overview                                                                 | 2818          |
| Configuring<br>business<br>transaction<br>monitoring2820                                                          |               |
| Enabling<br>security<br>for<br>business<br>transaction<br>monitoring2824                                          |               |
| Creating<br>a<br>business<br>transaction<br>definition2826                                                        |               |
| Starting<br>and<br>stopping<br>a<br>business<br>transaction<br>definition                                         | 2827          |
| Updating<br>a<br>business<br>transaction<br>definition2828                                                        |               |
| Deleting<br>a<br>business<br>transaction<br>definition2830                                                        |               |
| Viewing<br>the<br>results<br>of<br>business<br>transaction<br>monitoring2830                                      |               |
| Example<br>business<br>transaction<br>policy                                                                      | 2833          |
| Recording,<br>viewing,<br>and<br>replaying<br>data2834                                                            |               |
| Record<br>and<br>replay                                                                                           | 2835          |
| Enabling<br>security<br>for<br>record<br>and<br>replay                                                            | 2835          |
| Recording<br>data2837                                                                                             |               |
| Viewing<br>recorded<br>data                                                                                       | 2849          |
| Replaying<br>data                                                                                                 | 2850          |
| Using<br>multiple<br>integration<br>nodes<br>and<br>multiple<br>independent<br>integration<br>servers<br>for      | record<br>and |
| replay                                                                                                            | 2851          |
| Disabling and enabling Recording                                                                                  | 2853          |
| Activity<br>Logs                                                                                                  | 2854          |
| Activity<br>Log<br>overview2854                                                                                   |               |
| Viewing<br>and<br>setting<br>runtime<br>properties<br>for<br>Activity<br>Logs2855                                 |               |
| Viewing<br>Activity<br>Logs<br>for<br>message<br>flows<br>in<br>the<br>web<br>user<br>interface2856               |               |
| Writing<br>Activity<br>Logs<br>to<br>files<br>or<br>to<br>Logstash<br>in<br>an<br>ELK<br>stack                    | 2857          |
| Activity<br>Logs<br>structure<br>and<br>types                                                                     | 2858          |
| Reporting<br>logs<br>and<br>monitoring<br>events<br>to<br>a<br>Logstash<br>input<br>in<br>an<br>ELK<br>stack      | 2869          |
| Configuring<br>integration<br>servers<br>to<br>send<br>logs<br>and<br>events<br>to<br>Logstash<br>in<br>an<br>ELK | stack<br>2870 |
| Workload<br>management2873                                                                                        |               |
| Configure<br>a<br>message<br>flow<br>to<br>cause<br>notification<br>threshold<br>messages<br>to<br>be             | published2874 |
| Setting<br>the<br>maximum<br>rate<br>for<br>a<br>message<br>flow2877                                              |               |
|                                                                                                                   |               |
| Chapter<br>10.<br>Troubleshooting<br>and<br>support2879                                                           |               |
| Troubleshooting<br>overview2879                                                                                   |               |
| Recording<br>the<br>symptoms<br>of<br>the<br>problem2879                                                          |               |
| Re-creating<br>the<br>problem2880                                                                                 |               |
| Eliminating<br>possible<br>causes2880                                                                             |               |
| Making<br>initial<br>checks2880                                                                                   |               |
| Did<br>you<br>log<br>off<br>Windows while IBM<br>App<br>Connect<br>Enterprise<br>components<br>were               | active?2881   |
| Are<br>the<br>Linux and UNIX<br>environment<br>variables<br>set<br>correctly?2881                                 |               |
| Are<br>there<br>any<br>error<br>messages<br>or<br>return<br>codes<br>that<br>explain<br>the<br>problem?           | 2882          |
| Can<br>you<br>see<br>all<br>of<br>your<br>files<br>and<br>folders?2882                                            |               |
| Can<br>you<br>reproduce<br>the<br>problem?2883                                                                    |               |
| Has<br>the<br>message<br>flow<br>run<br>successfully<br>before?2883                                               |               |
| Have<br>you<br>made<br>any<br>changes<br>since<br>the<br>last<br>successful<br>run?2884                           |               |
| Is<br>there<br>a<br>problem<br>with<br>descriptive<br>text<br>for<br>a<br>command?                                | 2885          |
| Is<br>there<br>a<br>problem<br>with<br>a<br>database?                                                             | 2885          |
| Is<br>there<br>a<br>problem<br>with<br>the<br>network?                                                            | 2885          |
| Does<br>the<br>problem<br>affect<br>all<br>users?                                                                 | 2886          |
| Have<br>you<br>recently<br>changed<br>a<br>password?2886                                                          |               |

| Have<br>you<br>applied<br>any<br>service<br>updates?2886                                             |              |  |  |
|------------------------------------------------------------------------------------------------------|--------------|--|--|
| Do<br>you<br>have<br>a<br>component<br>that<br>is<br>running<br>slowly?                              | 2887         |  |  |
| Dealing<br>with<br>problems2887                                                                      |              |  |  |
| Resolving<br>problems<br>when<br>you<br>install<br>IBM<br>App<br>Connect<br>Enterprise               | 2888         |  |  |
| Resolving<br>problems<br>when<br>you<br>uninstall<br>IBM<br>App<br>Connect<br>Enterprise             |              |  |  |
| Resolving<br>problems<br>when<br>running<br>commands                                                 |              |  |  |
| Resolving<br>problems<br>when<br>creating<br>resources                                               | 2890<br>2893 |  |  |
| Resolving<br>problems<br>when<br>renaming<br>resources                                               | 2895         |  |  |
| Resolving<br>problems<br>when<br>starting<br>an<br>integration<br>node                               | 2895         |  |  |
| Resolving<br>problems<br>when<br>starting<br>resources                                               | 2899         |  |  |
|                                                                                                      |              |  |  |
| Resolving<br>problems<br>that<br>occur<br>when<br>migrating<br>or<br>importing<br>resources2905      |              |  |  |
| Resolving<br>problems<br>when<br>stopping<br>resources                                               | 2909         |  |  |
| Resolving<br>problems<br>when<br>deleting<br>resources                                               | 2911         |  |  |
| Resolving<br>problems<br>when<br>developing<br>message<br>flows                                      | 2911         |  |  |
| Resolving<br>problems<br>when<br>deploying<br>message<br>flows<br>or<br>message<br>sets2953          |              |  |  |
| Resolving<br>problems<br>that<br>occur<br>when<br>debugging<br>message<br>flows2962                  |              |  |  |
| Resolving<br>diagnostic<br>data<br>collection<br>errors                                              | 2967         |  |  |
| Resolving<br>problems<br>when<br>developing<br>message<br>models                                     | 2967         |  |  |
| Resolving<br>problems<br>when<br>using<br>messages2974                                               |              |  |  |
| Resolving<br>problems<br>when<br>you<br>are<br>writing<br>business<br>rules2987                      |              |  |  |
| Resolving<br>problems<br>when<br>you<br>use<br>the<br>IBM<br>App<br>Connect<br>Enterprise<br>Toolkit | 2987         |  |  |
| Resolving<br>problems<br>when<br>using<br>Data<br>Analysis2998                                       |              |  |  |
| Resolving<br>problems<br>when<br>using<br>databases2998                                              |              |  |  |
| Resolving<br>problems<br>when<br>using<br>publish/subscribe3007                                      |              |  |  |
| Resolving<br>problems<br>with<br>performance3010                                                     |              |  |  |
| Resolving<br>problems<br>when<br>you<br>monitor<br>message<br>flows3013                              |              |  |  |
| Resolving<br>problems<br>when<br>developing<br>custom<br>integration<br>applications                 | 3015         |  |  |
| Resolving<br>problems<br>when<br>using<br>an<br>MQ<br>Service                                        | 3016         |  |  |
| Resolving<br>problems<br>with<br>user-defined<br>extensions3017                                      |              |  |  |
| Using logs                                                                                           | 3023         |  |  |
| Windows:<br>Viewing<br>the<br>local<br>error<br>log3023                                              |              |  |  |
| Linux and UNIX<br>systems:<br>Configuring<br>the<br>syslog<br>daemon                                 | 3024         |  |  |
| Viewing<br>the<br>Eclipse<br>error<br>log3025                                                        |              |  |  |
| Viewing<br>the<br>exception<br>log3026                                                               |              |  |  |
| Using<br>trace3026                                                                                   |              |  |  |
| User<br>trace3027                                                                                    |              |  |  |
|                                                                                                      |              |  |  |
| Service<br>trace                                                                                     | 3032         |  |  |
| Interpreting<br>trace                                                                                | 3036         |  |  |
| Clearing<br>old<br>information<br>from<br>trace<br>files                                             | 3037         |  |  |
| ODBC<br>trace                                                                                        | 3037         |  |  |
| IBM<br>Integration<br>API<br>trace3038                                                               |              |  |  |
| Switching<br>Trace<br>nodes<br>on<br>and<br>off                                                      | 3038         |  |  |
| Using dumps and abend files3039                                                                      |              |  |  |
| Checking<br>for<br>dumps                                                                             | 3039         |  |  |
| Checking<br>for<br>abend<br>files                                                                    | 3040         |  |  |
| Contacting<br>your<br>IBM<br>Support<br>Center3040                                                   |              |  |  |
| Collecting<br>diagnostics                                                                            | 3041         |  |  |
| Searching<br>knowledge<br>bases                                                                      | 3042         |  |  |
| Getting<br>product<br>fixes                                                                          | 3042         |  |  |
| Contacting IBM<br>Software<br>Support                                                                | 3043         |  |  |
| Determine<br>the<br>effect<br>of<br>the<br>problem<br>on<br>your<br>business3043                     |              |  |  |
| Describe<br>your<br>problem<br>and<br>gather<br>background<br>information3044                        |              |  |  |
| Submit<br>your<br>problem<br>to<br>IBM<br>Software<br>Support                                        | 3044         |  |  |
|                                                                                                      |              |  |  |
|                                                                                                      |              |  |  |

# **Chapter 11. IBM App Connect [Enterprise on IBM](#page-3056-0) z/OS Container Extensions**

| (zCX)                                                                                 | 3045 |
|---------------------------------------------------------------------------------------|------|
| Provisioning<br>an<br>IBM<br>z/OS<br>Container<br>Extensions<br>(zCX)<br>instance3046 |      |

| Installing<br>and<br>configuring<br>IBM<br>App<br>Connect<br>Enterprise on zCX3046<br>Customizing<br>the<br>JCL                   | 3048 |
|-----------------------------------------------------------------------------------------------------------------------------------|------|
| Creating<br>an<br>IBM<br>App<br>Connect<br>Enterprise<br>Integration<br>Server<br>Docker<br>image<br>on<br>IBM<br>z/OS Container  |      |
| Extensions<br>(zCX)<br>by<br>using<br>the<br>supplied<br>JCL3049                                                                  |      |
| Loading<br>a<br>Docker<br>image<br>from<br>a<br>.tar<br>file<br>on<br>the<br>z/OS<br>UNIX<br>System<br>Services<br>file<br>system | 3051 |
| Building<br>your<br>own<br>Docker<br>image3052                                                                                    |      |
| Administering<br>IBM<br>App<br>Connect<br>Enterprise on IBM<br>z/OS<br>Container<br>Extensions<br>(zCX)<br>by<br>using<br>JCL     | 3053 |
| Starting<br>an<br>integration<br>server<br>on<br>IBM<br>z/OS<br>Container<br>Extensions<br>(zCX)<br>by<br>using<br>JCL            | 3054 |
| Stopping<br>an<br>integration<br>server<br>on<br>IBM<br>z/OS<br>Container<br>Extensions<br>(zCX)<br>by<br>using<br>JCL3054        |      |
| Deleting<br>an<br>integration<br>server<br>on<br>IBM<br>z/OS<br>Container<br>Extensions<br>(zCX)<br>by<br>using<br>JCL3055        |      |
| Running IBM<br>App<br>Connect<br>Enterprise<br>commands<br>on<br>IBM<br>z/OS<br>Container<br>Extensions<br>(zCX)<br>by            |      |
| using JCL3055                                                                                                                     |      |
| Administering<br>IBM<br>App<br>Connect<br>Enterprise on IBM<br>z/OS<br>Container<br>Extensions<br>(zCX)<br>by<br>using<br>IBM     |      |
| z/OS<br>console<br>commands3056                                                                                                   |      |
| Copying<br>the<br>started<br>task<br>to<br>the<br>procedures<br>library3057                                                       |      |
| Starting<br>an<br>integration<br>server<br>on<br>IBM<br>z/OS<br>Container<br>Extensions<br>(zCX)<br>by<br>using<br>IBM<br>z/OS    |      |
| console<br>commands                                                                                                               | 3058 |
| Stopping<br>an<br>integration<br>server<br>on<br>IBM<br>z/OS<br>Container<br>Extensions<br>(zCX)<br>by<br>using<br>IBM<br>z/OS    |      |
| console<br>commands                                                                                                               | 3058 |
| Deleting<br>an<br>integration<br>server<br>on<br>IBM<br>z/OS<br>Container<br>Extensions<br>(zCX)<br>by<br>using<br>IBM<br>z/OS    |      |
| console<br>commands                                                                                                               | 3059 |
| Running IBM<br>App<br>Connect<br>Enterprise<br>commands<br>on<br>IBM<br>z/OS<br>Container<br>Extensions<br>(zCX)<br>by            |      |
| using IBM<br>z/OS<br>console<br>commands3059                                                                                      |      |
| Planning<br>and<br>customization<br>tasks<br>on<br>z/OS                                                                           | 3061 |
| Environment<br>variables<br>in<br>STDENV<br>and<br>BIPENVS                                                                        | 3062 |
| Configuring<br>access<br>to<br>Integration<br>Servers<br>running<br>in<br>IBM<br>z/OS<br>Container<br>Extensions<br>(zCX)         | 3071 |
| Troubleshooting<br>on<br>IBM<br>z/OS<br>Container<br>Extensions<br>(zCX)3073                                                      |      |
| Applying<br>maintenance<br>to<br>IBM<br>App<br>Connect<br>Enterprise on IBM<br>z/OS<br>Container<br>Extensions<br>(zCX)3074       |      |
| Notices3077                                                                                                                       |      |
| Programming<br>interface<br>information                                                                                           | 3078 |
|                                                                                                                                   |      |

[Trademarks............................................................................................................................................3078](#page-3089-1)

# <span id="page-12-0"></span>**Chapter 1. Planning your IBM App Connect Enterprise solution**

Use the topics in this section to help you plan your implementation of IBM® App Connect Enterprise.

# <span id="page-12-1"></span>**Finding the latest information**

Access the latest information for IBM App Connect Enterprise, including system requirements and product documentation.

# **About this task**

The following information is provided:

#### **System requirements web page**

For the latest details of hardware requirements, operating systems, and software requirements on all supported platforms, visit the IBM App Connect Enterprise system [requirements](https://www.ibm.com/support/pages/node/6456781) web page.

#### **readme.html file**

The product readme.html file is frequently updated and includes information about last-minute changes and known problems and work-arounds. You can find the current readme file at [https://](https://www.ibm.com/support/pages/node/318359) [www.ibm.com/support/pages/node/318359.](https://www.ibm.com/support/pages/node/318359)

#### **Supporting programs for web page**

For a list of supporting program versions for IBM App Connect Enterprise 12.0, IBM App Connect Enterprise for Developers 12.0, and IBM App Connect Standard 12.0, see [Supporting](https://www.ibm.com/support/pages/node/6453471) programs for [IBM App Connect.](https://www.ibm.com/support/pages/node/6453471)

#### **Online documentation**

The main source of product documentation is online at <https://www.ibm.com/docs/app-connect/12.0>, which is also accessible from the IBM App Connect Enterprise Toolkit with an internet connection.

# <span id="page-12-2"></span>**Understanding your data and message processing requirements**

It is important to be clear about your processing requirements, and to understand what you want IBM App Connect Enterprise to do for your business.

# **About this task**

In a typical IT environment there are many interacting components, each with a role to play, and it is important that you are able to clearly define the role of IBM App Connect Enterprise in the broader environment. A key design decision is how much business logic to implement within your message flows. IBM App Connect Enterprise enables you to implement large amounts of processing within a message flow, and implementations can vary significantly from the simple routing of messages to complex validation and transformation. Some implementations also read data from a database and use that data to populate messages. Regardless of the amount of function that you decide to implement in a message flow, it is important to have clear boundaries between pieces of application processing.

Several different processing styles are commonly used with IBM App Connect Enterprise, and it is important to understand the ones that are most relevant to you, such as:

#### **Request Reply**

This is the most common type of processing, and enables two applications to communicate, even if they use different data formats. For example, a message flow transforms a request message from Application 1 into a format that Application 2 can understand. The output of the first message flow is then sent to Application 2, which processes the request and issues a reply. The reply is processed in a second message flow, which converts the response message into a format that Application 1 can understand.

#### **Aggregation**

This type of processing is often used to invoke one or more back-end systems and coordinate replies. It is a more complex form of a Request Reply case, in which all the replies from the intermediate applications must be collected together before the reply message for the original request can be sent. For example, this type of processing could be used to book a holiday, in which a flight, hotel, and a car are required, and all must be successfully processed before the holiday confirmation can be sent.

#### **Routing**

Routing is used to redirect messages, and one or more copies of a message can be sent to one or more destinations.

#### **Transformation**

This type of processing involves the use of one or more transformation technologies such as Compute, JavaCompute, XMLT, or Mapping node. In this type of processing the input message is processed according to some business rules, and there might also be a change of message format or protocol.

#### **File processing**

The use of files is one of the most common methods of storing data. You can create message flows to process data in files, accepting data in files as input message data, and producing output message data for file-based destinations.

#### **Database handling**

You can configure your message flows to access and manipulate business data in databases.

#### **Web services**

IBM App Connect Enterprise can be used as both a consumer and provider of web services.

#### **Transport switching**

You can use this type of processing to switch between transports such as HTTP and JMS.

For information about how to choose the appropriate edition of IBM App Connect Enterprise to suit your requirements, see "Choosing your IBM App Connect [Enterprise](#page-13-0) edition and operation mode" on page [2](#page-13-0). For more information about the capabilities provided by IBM App Connect Enterprise, see features.

# <span id="page-13-0"></span>**Choosing your IBM App Connect Enterprise edition and operation mode**

The capability and capacity provided by IBM App Connect Enterprise vary according to the operation mode in which your integration servers are running, and your entitlement to run in a particular mode depends on the edition of the product that you have purchased.

# **About this task**

You can choose the mode of operation based on the functionality and capacity that you require. You must ensure that your use and configuration of the product conforms to the license agreement that you have purchased. Some features of IBM App Connect Enterprise have specific requirements, such as the availability of an additional product, such as a database.

The following topics describe the features that are available, together with additional requirements and restrictions:

- features
- ["Operation](#page-14-0) modes" on page 3
- ["Restrictions](#page-16-0) that apply in each operation mode" on page 5

For more information about the license requirements for each operation mode, see ["License](#page-16-1) [requirements"](#page-16-1) on page 5.

# <span id="page-14-0"></span>**Operation modes**

The operation mode that you can use for your integration servers is determined by the license that you purchase.

The following modes are supported:

- ["Advanced](#page-14-1) mode" on page 3. All features are enabled and no restrictions or limits are imposed. This mode is the default mode, unless you have the Developer Edition.
- ["Nonproduction](#page-14-2) mode" on page 3. All features are enabled and no functional limits are imposed, but you can use the product for evaluation, development, and test purposes only.
- ["Nonproductionfree](#page-15-0) mode" on page 4. All features are enabled and no functional limits are imposed, but you can use the product for development and functional testing purposes only (not for performance, scalability, or security testing).
- ["Developer](#page-15-1) mode" on page 4. All features are enabled, but you can use the product for evaluation, development, and test purposes only. Developer Edition is limited to one message (transaction) per second at the message flow level.
- ["Standard](#page-15-2) mode" on page 4. All features are enabled. If you are using an integration node, you can associate only one integration server with it, but the number of message flows that you can deploy to it is unlimited.

Operation modes typically restrict the number of message flow nodes that are available, and integration server capacity, but many features are available across all modes of operation. For an overview of the main IBM App Connect Enterprise capabilities, see features.

You must ensure that your integration servers are running in the operation mode for which you have purchased a license.

If you have purchased a license for the full package or the Standard Edition, your integration servers are automatically created in advanced mode unless you specify the correct mode for your license.

Change the mode of your integration node to conform to your license if necessary; see ["Changing](#page-97-0) the [operation](#page-97-0) mode" on page 86. You can also report the current mode of your integration node; see ["Checking](#page-98-1) the operation mode" on page 87.

The IBM App Connect Enterprise Toolkit remains the same in all modes. All the capabilities of the IBM App Connect Enterprise Toolkit are available in all modes. If you try to deploy too many message flows or integration servers for the mode, or try to use a message flow node that is not valid in the mode, the operation is rejected, and an error message is displayed indicating the reason for the failure; see ["Restrictions](#page-16-0) that apply in each operation mode" on page 5. Restrictions for a given mode also apply to the use of message flows generated by IBM App Connect Enterprise patterns.

If you intend to use the IBM App Connect Enterprise features that require MQ functionality, you can install and use IBM MQ within the terms of your IBM App Connect Enterprise license. For more information about using IBM MQ with IBM App Connect Enterprise, see ["Installing](#page-107-1) IBM MQ" on page 96.

# <span id="page-14-1"></span>**Advanced mode**

In advanced mode, all features are enabled, and there are no operational limits on the creation of integration servers or on the number of flows that are deployed to an individual integration server. If you want to use all or most of the features available, your integration servers must operate in this mode, and you therefore require the full license. If you do not specify another mode, your integration servers have the mode set to the default value, which is advanced.

# <span id="page-14-2"></span>**Nonproduction mode**

In nonproduction mode, all features are enabled. You can use all available function, and no limits are imposed on the number of resources that you can create or the rate at which messages can be processed. The functions that are available in nonproduction mode are the same as in advanced mode, but nonproduction mode can be used for evaluation, development, and test purposes only. When you are

ready to move to a production environment, you will need to obtain the full IBM App Connect Enterprise license and change your integration servers to advanced mode.

# <span id="page-15-0"></span>**Nonproductionfree mode**

In nonproductionfree mode, all features are enabled. You can use all available function, and no limits are imposed on the number of resources that you can create or the rate at which messages can be processed. The functions that are available in nonproductionfree mode are the same as in advanced mode, but nonproductionfree mode can be used for development and functional testing purposes only. For non-functional testing (including performance, scalability, and security testing), you must use nonproduction mode and obtain a license for that mode. When you are ready to move to a production environment, you will need to obtain the full IBM App Connect Enterprise license and change your integration servers to advanced mode. For more information about license agreements, contact your IBM representative.

# <span id="page-15-1"></span>**Developer mode**

In developer mode, all features are enabled. You can use all available function, and you are not limited in the number of resources that you can create and maintain. IBM App Connect Enterprise for Developers (Developer Edition) is provided for evaluation, development, and test purposes only.

Developer Edition is limited to one message (transaction) per second at the message flow level. Each message flow is able to process one message per second, irrespective of the number of input nodes that are attached to the message flow, or the number of additional instances. When using Developer Edition, if a policy is deployed to increase the message rate throughput above one message per second, a message is reported in the syslog and event log stating that the message rate cannot be changed in Developer Edition. The policy that is deployed has no effect on the message rate.

You can download Developer Edition at no charge from [https://www.ibm.com/marketing/iwm/iwm/web/](https://www.ibm.com/marketing/iwm/iwm/web/dispatcher.do?source=swg-wmbfd) [dispatcher.do?source=swg-wmbfd](https://www.ibm.com/marketing/iwm/iwm/web/dispatcher.do?source=swg-wmbfd), and you are free to use it for as long as you require, within the terms of the license. There is no expiry period for the Developer Edition license.

When you have installed Developer Edition, if you subsequently purchase a license and install the full version of IBM App Connect Enterprise, any Developer mode integration servers that are started with the full version are treated as Advanced mode integration servers. In this case, you must also modify the operation mode of these integration servers by using the **mqsimode** command to reflect the license that you have purchased. For more information, see ["Changing](#page-97-0) the operation mode" on page 86.

# <span id="page-15-2"></span>**Standard mode**

In standard mode, all features are enabled. Use this edition if you expect to use all or most of the features that are available, but intend to configure a limited environment because of low capacity requirements.

You can use all the available functions, but are limited in the number of resources that you can create and maintain. You can associate only one integration server with an integration node; for more information, see ["Restrictions](#page-16-0) that apply in each operation mode" on page 5. If you attempt to exceed the limits of this mode, the deployment is rejected.

# **Development and unit test**

Your license also covers use of the product for development and unit test purposes, but check the license to ensure that you conform to any restrictions for development and unit test. You can view the license for IBM App Connect Enterprise by visiting the Software license [agreements](http://www.ibm.com/software/sla/sladb.nsf/search/) search website. Search for "IBM App Connect Enterprise" and choose the license that applies to the version you are using.

Contact your IBM representative if you want further details about license agreements, or if you want to purchase additional licenses or change the type of license that you have purchased.

# **Integration with Tivoli License Manager**

If you use IBM Tivoli ® License Manager to control and manage your licensed software products, you must ensure that you choose the correct license for the IBM App Connect Enterprise edition that you have purchased. For more information, see ["Installing](#page-111-0) IBM License Metric Tool" on page 100.

# <span id="page-16-0"></span>**Restrictions that apply in each operation mode**

The operation mode in which you are running your installation of IBM App Connect Enterprise determines how many integration servers you can use, and the purposes for which you can use the product.

# **Advanced mode**

All features are enabled, and there is no limit to the number of integration servers or the number of message flows that can be deployed to each integration server.

For more information about the features that are available in IBM App Connect Enterprise, see features.

# **Nonproduction mode**

All features are enabled, and no limits are imposed on the number of resources that you can create or the rate at which messages can be processed. The functions that are available in nonproduction mode are the same as in advanced mode, but nonproduction mode can be used for evaluation, development, and test purposes only.

### **Nonproductionfree mode**

All features are enabled, and no limits are imposed on the number of resources that you can create or the rate at which messages can be processed. The functions that are available in nonproductionfree mode are the same as in advanced mode, but nonproductionfree mode can be used for development and functional testing purposes only. For non-functional testing (including performance, scalability, and security testing), you must use nonproduction mode and obtain a license for that mode.

### **Developer mode**

All features are enabled for an unlimited time, but you can use the product for evaluation purposes only (within the terms of the license). IBM App Connect Enterprise for Developers, which is also known as Developer Edition, is restricted to processing one message (transaction) per second. For more information, see ["Operation](#page-14-0) modes" on page 3.

# **Standard mode**

All features are enabled. If you are using an integration node, you can associate only one integration server with it, but the number of message flows that you can deploy to it is unlimited.

# <span id="page-16-1"></span>**License requirements**

You must ensure that your use and configuration of the product conforms to the license agreement that you have purchased.

The following list shows the IBM App Connect Enterprise operation modes that can be used with each of the IBM App Connect Enterprise license agreements:

**IBM App Connect Enterprise for Developers (Developer Edition)** developer mode

**IBM App Connect Enterprise Standard Edition**

standard mode

**IBM App Connect Enterprise (unrestricted license)** advanced mode

developer mode

standard mode

For more information, see ["Operation](#page-14-0) modes" on page 3.

If you choose to change your license agreement from a full license to one of the specialized licenses, you might find that your current configuration is no longer supported. For further details about what features are available for each license, and how to configure your environment, see technical overview.

You can upgrade to the full license from another edition, if appropriate, by purchasing another license.

When you purchase a license for IBM App Connect Enterprise, your license entitles you to install and use IBM MQ, which enables you to use the IBM App Connect Enterprise features that require MQ functionality. For more information about using IBM MQ with IBM App Connect Enterprise, see ["Installing](#page-107-1) IBM MQ" on [page](#page-107-1) 96.

You can view the full license for IBM App Connect Enterprise by visiting the Software license [agreements](http://www.ibm.com/software/sla/sladb.nsf/search/) [search](http://www.ibm.com/software/sla/sladb.nsf/search/) website. Search for "IBM App Connect Enterprise" and choose the license that applies to the version you are using.

You can view licenses after installation in your chosen language in directory *install\_dir*/server/ license/. Terms and conditions are also supplied for third-party products that are used by IBM App Connect Enterprise. The file containing these details is stored in the same license subdirectory when you install one or more runtime components.

Contact your IBM representative if you want further details about license agreements, or if you want to purchase additional licenses or change the type of license that you have purchased.

# <span id="page-17-0"></span>**Installing IBM License Service and adding annotations for IBM App Connect Enterprise containers**

If you create your own container with IBM App Connect Enterprise, you must install an IBM License Service operator and add annotations to your container to ensure that you comply with the IBM licensing requirements.

License Service is required for monitoring and measuring license usage of IBM App Connect Enterprise in accordance with the pricing rule for containerized environments. You must deploy License Service on all clusters where IBM App Connect Enterprise is installed. Manual license measurements are not allowed. License annotations let you track usage based on the limits defined on the container, rather than on the underlying machine. You configure your clients to deploy the container with specific annotations that the IBM License Service then uses to track usage.

The integrated licensing solution collects and stores the license usage information, which can be used for audit purposes and for tracking license consumption in cloud environments. The solution works in the background and does not require any configuration. Only one instance of the License Service is deployed per cluster regardless of the number of Cloud Paks and containerized products that you have installed on the cluster.

You must deploy License Service on each cluster where IBM App Connect Enterprise is installed. License Service can be deployed on any Kubernetes cluster. For more information about License Service, including how to install and use it, see the License Service [documentation](https://ibm.biz/license_service4containers).

To ensure license reporting continuity for license compliance purposes, ensure that License Service is successfully deployed and periodically verify whether it is active. For example, to validate whether License Service is deployed and running on the cluster, you can log in to the cluster and run the following command:

`kubectl get pods --all-namespaces | grep ibm-licensing | grep -v operator`

The following response is a confirmation of successful deployment:

1/1 Running

For more information about the supported environments and installation instructions, see the [ibm](https://www.ibm.com/links?url=https%3A%2F%2Fgithub.com%2FIBM%2Fibm-licensing-operator)[licensing-operator](https://www.ibm.com/links?url=https%3A%2F%2Fgithub.com%2FIBM%2Fibm-licensing-operator) page on GitHub. For further information about IBM container licenses, see the [IBM](https://www.ibm.com/software/passportadvantage/containerlicenses.html) [Container](https://www.ibm.com/software/passportadvantage/containerlicenses.html) Licenses page on Passport Advantage.

IBM License Service is installed on the Kubernetes cluster where the IBM App Connect Enterprise container is deployed, and pod annotations are used to track usage. Clients must be configured to deploy the pod with specific annotations that the IBM License Service uses. Based on your entitlement and capabilities deployed within the container, use one or more of the following annotations:

- "IBM App Connect [Enterprise"](#page-18-0) on page 7
- "IBM App Connect Enterprise for [non-production"](#page-18-1) on page 7
- "IBM App Connect Enterprise for [Developers"](#page-19-2) on page 8

<span id="page-18-0"></span>Each of your annotations must contain a single product metric.

### **IBM App Connect Enterprise**

Use one of the following annotations for IBM App Connect Enterprise to specify your chosen product metric, which can be either VIRTUAL\_PROCESSOR\_CORE or PROCESSOR\_VALUE\_UNIT, but not both:

**VPC:**

```
productName: "IBM App Connect Enterprise"
productID: "b8b6252aa88b4cd996c4b7aca350d2fe"
productMetric: "VIRTUAL_PROCESSOR_CORE"
productChargedContainers : "All"
```
#### **PVU:**

```
productName: "IBM App Connect Enterprise"
productID: "b8b6252aa88b4cd996c4b7aca350d2fe"
productMetric: "PROCESSOR_VALUE_UNIT"
productChargedContainers : "All"
```
# <span id="page-18-1"></span>**IBM App Connect Enterprise for non-production**

Use one of the following annotations for IBM App Connect Enterprise for non-production to specify your chosen product metric, which can be VIRTUAL\_PROCESSOR\_CORE, PROCESSOR\_VALUE\_UNIT, or FREE:

**VPC:**

```
productName: "IBM App Connect Enterprise for non-production"
productID: "eb5b5e73f62b4dcf8c434c6274a158a7"
productMetric: "VIRTUAL_PROCESSOR_CORE"
productChargedContainers : "All"
```
**PVU:**

```
productName: "IBM App Connect Enterprise for non-production"
productID: "eb5b5e73f62b4dcf8c434c6274a158a7"
productMetric: "PROCESSOR_VALUE_UNIT"
productChargedContainers : "All"
```
**FREE:**

```
productName: "IBM App Connect Enterprise for non-production"
productID: "eb5b5e73f62b4dcf8c434c6274a158a7"
productMetric: "FREE"
```
You cannot specify multiple product metrics in the same annotation.

# <span id="page-19-2"></span>**IBM App Connect Enterprise for Developers**

Use the following annotation for IBM App Connect Enterprise for Developers:

```
productName: "IBM App Connect Enterprise for Developers - FREE"
productID: "53ec37b661cb40e693639822785f02f2"
productMetric: "FREE"
```
# <span id="page-19-0"></span>**Planning an IBM App Connect Enterprise environment**

When you start to plan your IBM App Connect Enterprise environment, you must first consider the design of your system infrastructure. A major consideration when you are planning to use IBM App Connect Enterprise is how it will fit into your overall system architecture, and it is important to understand the movement of data around your whole system.

# **About this task**

It is also important to understand the high-level goals of the system that you are building, and to be clear about the functional requirements. For example, IBM App Connect Enterprise has extremely powerful routing and transformation capabilities, but it is not designed to function as an application server whose primary function is data processing that involves a high number of complex calculations.

Another important consideration is whether you require a highly available (HA) system that can withstand the failure of an individual integration server or integration node. For more information about high availability, see ["Configuring](#page-131-1) integration nodes for high availability" on page 120.

The capability and capacity of your integration nodes is partly determined by the operation mode in which the integration nodes are running, and this is determined by the IBM App Connect Enterprise license that you have purchased. For more information, see features and ["Operation](#page-14-0) modes" on page 3.

The following topics describe these factors.

# <span id="page-19-1"></span>**Planning the high-level infrastructure**

When you are planning to use IBM App Connect Enterprise, consider your complete system of products as a whole and ensure that the flow of data throughout the system is carefully planned.

# **About this task**

It is important to understand how IBM App Connect Enterprise will fit into the overall system of products in your business, and to be clear about the movement of data around the whole system. It is also important to understand the high-level goals of the system and your functional requirements, so that you can ensure that you are planning to use IBM App Connect Enterprise in a way that will gain the maximum benefit. For example, IBM App Connect Enterprise has powerful routing and transformation capabilities, but it is not designed to function as an application server whose primary function is data processing with a high number of complex calculations. Therefore, it is important to fully understand the role of the product within your overall IT system, in order to use it to its full advantage.

Some common considerations are listed here to assist with your planning.

- Consider whether you need to install IBM MQ to access more IBM App Connect Enterprise functions. For example, if you want global transaction management in your solution. For more information about what functions require access to IBM MQ, see "IBM App Connect [Enterprise](#page-20-0) features requiring [supplementary](#page-20-0) products" on page 9.
- If you are planning to use databases, check the database documentation for information about connections, and the limits or restrictions that might apply. For example, there might be a limit to the maximum number of connections that are allowed at any one time.

The following topics describe some additional factors to consider when you plan your implementation of IBM App Connect Enterprise:

- "IBM App Connect Enterprise features requiring [supplementary](#page-20-0) products" on page 9
- "Naming [conventions](#page-21-0) for integration nodes and associated resources" on page 10

# <span id="page-20-0"></span>**IBM App Connect Enterprise features requiring supplementary products**

IBM App Connect Enterprise has no mandatory prerequisites; however, a subset of capabilities require access to other products.

These features affect the main IBM App Connect Enterprise product operations, not your applications. For information about how these products integrate with IBM App Connect Enterprise, see technical overview. For more information about IBM App Connect Enterprise features that have specific requirements, such as a particular mode of operation, product licenses, or access to additional products, see features.

The following table shows the products and systems that are required for specific capabilities in IBM App Connect Enterprise:

| Capabilities                                                                                 | Required<br>system                                                                                                                                             |
|----------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| IBM MQ capabilities:                                                                         | IBM MQ                                                                                                                                                         |
| •<br>MQ nodes                                                                                |                                                                                                                                                                |
| •<br>MQ FTE nodes                                                                            |                                                                                                                                                                |
| •<br>CD nodes                                                                                |                                                                                                                                                                |
| •<br>Sequence<br>nodes                                                                       |                                                                                                                                                                |
| •<br>Timeout nodes                                                                           |                                                                                                                                                                |
| •<br>Aggregate<br>nodes                                                                      |                                                                                                                                                                |
| •<br>Collector<br>nodes                                                                      |                                                                                                                                                                |
| •<br>SAP<br>nodes<br>(if<br>transactional<br>support<br>is<br>required<br>in<br>the<br>flow) |                                                                                                                                                                |
| •<br>Record-Replay<br>capability                                                             |                                                                                                                                                                |
| •<br>Global<br>transaction<br>support                                                        |                                                                                                                                                                |
| •<br>HTTP<br>proxy<br>servlet                                                                |                                                                                                                                                                |
| •<br>Multi-instance<br>integration<br>nodes                                                  |                                                                                                                                                                |
| Database capabilities:                                                                       | For<br>a<br>full<br>list<br>of<br>compatible<br>databases,<br>review<br>the                                                                                    |
| Database nodes                                                                               | Detailed<br>System<br>Requirements in the IBM App<br>Connect<br>Enterprise<br>system<br>requirements<br>for<br>your<br>operating<br>system.                    |
| Security<br>profiles                                                                         | Any<br>of<br>the<br>following<br>systems<br>or<br>protocols:                                                                                                   |
|                                                                                              | Lightweight<br>Directory<br>Access<br>Protocol<br>(LDAP)<br>Tivoli<br>Federated<br>Identity<br>Manager<br>(TFIM)<br>Microsoft<br>Active<br>Directory<br>(MSAD) |

Review the following sections to learn what is required to use these capabilities.

# **IBM MQ**

On distributed systems, IBM MQ is not provided as part of the IBM App Connect Enterprise installation package; however, when you purchase a license for IBM App Connect Enterprise, your license entitles you to install and use IBM MQ. If you choose to use the IBM App Connect Enterprise features that require MQ functionality, you can install and use IBM MQ within the terms of the license. You can install IBM MQ at any time.

The following functions require access to system queues on a queue manager that is specified on the integration node:

- Sequence nodes
- Timeout nodes
- Aggregate nodes
- Collector nodes
- Record-Replay capability
- CD nodes
- HTTP proxy

If you want to use these functions, you must specify a queue manager for the integration node, and then explicitly define a set of MQ objects for that queue manager. For more information, see command.

For information about the supported versions of IBM MQ, see the *Detailed System Requirements* in the IBM App Connect Enterprise system [requirements](https://www.ibm.com/support/pages/node/6456781) for your operating system.

#### **Database capabilities**

You can connect a number of databases with IBM App Connect Enterprise. To learn more about databases, see ["Databases](#page-1142-0) overview" on page 1131.

### **Security profiles**

Security profiles form part of optional message flow security. To learn more about security profiles, see ["Security](#page-2563-0) profiles" on page 2552.

# <span id="page-21-0"></span>**Naming conventions for integration nodes and associated resources**

Establish a naming convention for all the IBM App Connect Enterprise resources in your integration node environment to ensure that names are unique, and that users that create new resources can be confident of not introducing duplication or confusion.

Consider the names that you use for your integration nodes and resources:

#### **Integration nodes**

When you create an integration node, give it a name that is unique within your integration node environment. You must use the same name for that integration node when you create it on the system in which it is installed, by using the command **mqsicreatebroker**. Integration node names are case-sensitive, except on Windows platforms.

#### **Databases**

Ensure that the databases that you use for application data, which are accessed through your deployed message flows, are uniquely named throughout your network, so that confusion and errors are avoided by all your users.

#### **Integration servers**

Each integration server name must be unique within an integration node.

#### **Message flows and message processing nodes**

Each message processing node must be unique within the message flow it is assigned to. Nodes within the same message flow must not share the same name, even if they are of different types. For example, if you include two MQOutput nodes in a single message flow, provide a unique name for each one.

Message flow names must be unique within the integration node. All references to that name are always to the same message flow. If you assign the same message flow to more than one integration node, you must ensure that you maintain unique message flow names across those integration nodes.

#### **Message sets and messages**

Each message name must be unique within the message set to which it belongs.

Message set names must be unique within the integration node. All references to that name are always to the same message set. If you assign the same message set to more than one integration node, you must ensure that you maintain unique message set names across those integration nodes.

#### **IBM MQ objects**

If you are using IBM MQ services and objects with your IBM App Connect Enterprise resources, you must consider what conventions to adopt for IBM MQ object names. If you already have an IBM MQ naming convention, use a compatible extension of this convention for IBM App Connect Enterprise resources.

Ensure that every queue manager name is unique within your network of interconnected queue managers, even if some queue managers are not in your IBM App Connect Enterprise network. Unique naming ensures that each queue manager can unambiguously identify the target queue manager that a message must be sent to, and that IBM App Connect Enterprise applications can also interact with IBM MQ applications.

IBM MQ supports a number of objects that are defined to queue managers. These objects (queues, channels, and processes) also have naming conventions and restrictions. For more information about IBM MQ naming conventions, see the topic *Naming IBM MQ objects* in the IBM MQ product documentation.

# <span id="page-22-0"></span>**Business planning**

Consider the role of IBM App Connect Enterprise in your overall business solution, and understand the potential benefits and limitations based on your functional and business requirements.

# **About this task**

It is important to understand the capability and capacity that you require from your system. The capability and capacity of your integration nodes are partly determined by the operation mode in which they are running, and this is determined by the IBM App Connect Enterprise license that you have purchased. For information about the features and modes of operation provided in each edition, see ["Choosing](#page-13-0) your IBM App Connect [Enterprise](#page-13-0) edition and operation mode" on page 2.

It is also important to consider the most suitable technology for your business; this varies between projects and organizations, and there are various factors to consider when assessing your requirements:

- The pool of development skills available. For example, if your developers are already skilled in the use of ESQL, you might want to continue using this transformation technology. However, if you have strong Java™ skills, the JavaCompute node might be the better choice, rather than having to teach your Java developers ESQL.
- The ease with which you can teach developers a new development language. For example, if you have many developers it might be not be viable to teach all of them ESQL, and you might choose instead to educate only a few people who can then develop common functions or procedures.
- The skills of individual people. If your developers have relatively little experience with IBM App Connect Enterprise, you might find that the graphical interface provided by the Mapping node is more suitable than other transformation technologies.
- Asset reuse. If you are an existing user of IBM App Connect Enterprise, you might already have large amounts of ESQL code that you would like to reuse. You might also have other resources that you want to reuse, such as Java classes for key business processing, style sheets, or mappings. You might want to use these as the core of message flow processing and extend the processing with one of the other technologies.
- Performance. If message throughput is a prime consideration, you might choose to use ESQL or Java. For more information about designing your system for optimum performance, see ["Message](#page-2700-0) flow design and [performance"](#page-2700-0) on page 2689 and "Code design and [performance"](#page-2701-0) on page 2690.

• Solution scalability, cost and flexibility. You might have an existing network infrastructure that you want to use, or you might want to take advantage of IBM App Connect Enterprise cloud capabilities. For more information on choosing a solution for your installation, see "Cloud [overview"](#page-23-0) on page 12.

For more information about factors to consider when planning your IBM App Connect Enterprise solution, see the following topics:

- "Planning an IBM App Connect Enterprise [environment"](#page-19-0) on page 8
- "Planning the high-level [infrastructure"](#page-19-1) on page 8
- ["Understanding](#page-12-2) your data and message processing requirements" on page 1
- ["Performance](#page-27-0) planning" on page 16
- ["Planning](#page-28-0) for security" on page 17

# <span id="page-23-0"></span>**Cloud overview**

When you are deciding on your environment for IBM App Connect Enterprise, consider your requirements and how you might want to implement a cloud solution.

Depending on your requirements, you might benefit from reduced operating costs and deployment flexibility for IBM App Connect Enterprise when compared to a static installation.

Using a cloud vendor usually has a higher operating cost than using a static network-based solution, but less upfront capital is required and parts of the infrastructure are automated. Review the following graph as an example of how this can reduce costs overall:

![](_page_23_Figure_11.jpeg)

While the cost equivalent in computing power is slightly higher than using your own server, you pay for as much resource as you use, thereby reducing the average cost over a period of time. There are many different financial models for cloud vendors that offer different services.

You can use your own cloud solution, if you have the appropriate skills within your organization to ensure maximum cost-efficiency of your resource use.

# **Types of cloud**

You can choose how much control you retain over your cloud installation by deciding whether you want your solution to be *on premises* or *off premises*, and whether that cloud is public or private.

• An on-premises (or private) cloud is accessed and used by solely one organization. If you use a private cloud, you maintain absolute control of the maintenance and configuration, but setting up a private cloud requires significant technical skills, scrutiny of security implementation, time, and resources.

- An off premises (or public) cloud is a cloud that is available to multiple organizations, who each use parts of the cloud privately or publicly. There is little to no architectural difference to public or private clouds, except for extra and different security considerations for your services. The maintenance, configuration, and security of the hosting servers are controlled by the hosting vendor.
- A hybrid cloud service contains both on premises and off premises elements. For example, you might host client-sensitive data on premises in a private cloud, but connect to an application that is hosted in a public cloud that processes some of that data.

See the following diagram for a visual representation of the relationship between these concepts:

![](_page_24_Figure_3.jpeg)

You can use IBM App Connect Enterprise in any of these configurations. For example, you might have a traditional installation of IBM App Connect Enterprise privately on premises, but deploy some of your integration servers in the cloud.

# **Cloud technologies**

By using cloud technologies, you can choose to abstract parts of your network setup so that the physical components are instead virtual. You can then manipulate the non-physical components to meet the needs of your solution without the associated cost overheads of a physical change, such as changing physical servers or operating system.

This abstraction is collectively known as *XaaS* or *Everything as a Service*, and you can create any part of XaaS at different levels of system architecture.

For a cloud installation of IBM App Connect Enterprise, you can benefit from:

- [Infrastructure](#page-25-0) as a Service (IaaS). IaaS is used and maintained by system architects, or the equivalent in your organization.
- [Platform](#page-26-0) as a Service (PaaS). PaaS is used and maintained by application developers, or the equivalent in your organization.

Review these topics to learn about each level of XaaS and the advantages of using each layer with IBM App Connect Enterprise.

**Note:** Each level of XaaS is independent. You do not have to use any of these concepts together in an installation.

You can still install IBM App Connect Enterprise by using the provided installation images to a private file system. You might want to do this if you have a small-scale solution that is unlikely to change in size. To review what is required for a standard installation, see "Installing IBM App Connect [Enterprise"](#page-80-1) on page [69](#page-80-1).

# <span id="page-25-0"></span>**Infrastructure as a Service**

Learn what Infrastructure as a Service (IaaS) is, and how you might benefit from using IaaS with IBM Integration Bus.

Infrastructure as a Service acts as the equivalent to computing hardware by using virtual machines. An IaaS configuration reduces the cost overhead of managing many servers, whether on premises or off premises, as you do not need to manually configure each system. For example, you can apply security patches to all virtual machines simultaneously by using a script.

The advantage of using IaaS with IBM App Connect Enterprise is to create a scalable solution that does not require increasing configuration as it grows in size. By configuring scripts, you can scale and change attributes as required, instead of manually recoding the system infrastructure.

You can use IaaS on premises or off premises, but the primary benefit of IaaS is the ability to use a vendor to reduce the costs of maintaining and configuring the physical machines. If you want to use IaaS on premises, consider the skill availability of system architects in your organization to configure your architecture, and the associated costs.

The benefits of using an IaaS configuration are:

- Flexible (or elastic) hosting. An IaaS provider can provision new virtual machines for you quickly.
- If you use an IaaS provider, remove the responsibility and associated effort of applying fixes, security patches, and other upgrades.
- Removes or reduces capital expenditure on hardware and human resources.

Considerations for using IaaS are:

- If you use IaaS without [PaaS,](#page-26-0) the lack of dynamic scalability: you must predict your peak usage in advance.
- Choosing an IaaS vendor with the right cost model for your usage.
- The capability of the vendor to meet your ongoing business requirements.
- Security and data compliance, if you have restrictions for data use and sharing.
- Dependency on the IaaS vendor for uptime and potentially recovery.
- Requires new and different security measures.

For an example of an IaaS-based IBM App Connect Enterprise solution, review the following business context:

A retail company uses an IBM App Connect Enterprise solution that uses the IBM Retail Pack for its transaction system. The company knows that its peak message processing period is December. Their previous solution used their own on-premises servers, which met the peak demand. However, during the rest of the year, the full capacity of the servers was not used, but the company still had to pay the associating operating and maintenance costs for the entire year.

The retail company changes its infrastructure to an IaaS solution. The retail company now pays an IaaS provider for public cloud servers. The retail company pays the IaaS vendor monthly, by capacity required. The company pays for more IaaS capacity for December only to meet its peak demands. As the company now use less resources across most of the year, this solution is a cheaper option.

![](_page_26_Figure_0.jpeg)

The graph shows how a static solution remains the same cost throughout one year, but the IaaS solution cost is consistently lower, except during peak usage. The result is that the retail company has capacity that it requires during its peak period, but does not continue to pay for that extra capacity for the rest of the year.

# <span id="page-26-1"></span>*Chef*

Chef software is an open source configuration management tool that you can use to create parts of an Infrastructure as a Service (IaaS). You can use Chef scripts to provision an IBM App Connect Enterprise installation.

Chef scripts, which are called *recipes*, are made of reusable definitions that are written in the Ruby programming language. Chef recipes that perform related functions are grouped in a single container, called a cookbook. Cookbooks and recipes automate common infrastructure tasks. The recipe definitions describe what your infrastructure consists of, and how each part of your infrastructure is deployed, configured, and managed. Chef applies these definitions to servers, to produce an automated infrastructure.

By using Chef, you can create scalable infrastructure with minimal configuration to maintain. Chef scripts form part of a recipe for your infrastructure configuration that is understood by multiple systems, services, and languages. By using Chef to configure your infrastructure deployment, you do not have to rewrite code if you change part of the underlying infrastructure, such as changing data service provider.

To learn more about Chef concepts, see the online Chef documentation About [Cookbooks](https://docs.chef.io/cookbooks.html) - Chef Docs.

# <span id="page-26-0"></span>**Platform as a Service**

Learn what Platform as a Service (PaaS) is, and how you might benefit from using PaaS with IBM App Connect Enterprise.

A PaaS cloud configuration automates the execution environment and solution deployment. For example, acting as an operating system that supports IBM App Connect Enterprise. A typical PaaS provider consists of many servers that each provide customized environments, and can dynamically allocate resources to that environment where and when they are required.

Applications are deployed into this environment, and are often charged by usage or capacity, which means that you pay only for as much as you use or specify, which can greatly reduce operating costs.

The benefits of using a PaaS configuration are:

- Reconfiguring and maintenance of the environment is faster and requires significantly less effort.
- If you use a PaaS provider, maintenance and optimization are provided, requiring less developer time.
- Dynamically scalable. PaaS automatically increases or decreases resources, which are based on demand. You usually pay only for the resources that are used.

Considerations for using PaaS are:

- Choosing a PaaS vendor with the right cost model for your usage.
- Whether the PaaS provider has any restrictions on what type of content and applications are allowed.
- What frameworks, languages and databases are supported.
- Vendor lock-in, and choosing standard or proprietary technologies. If your provider uses proprietary technologies, you might find it harder to switch vendors.
- Security and data compliance, if you have restrictions for data use and sharing.
- Dependency on the PaaS vendor for aspects of security and uptime.
- Requires new and different security measures.

# <span id="page-27-0"></span>**Performance planning**

When you design your IBM App Connect Enterprise environment and the associated resources, the decisions that you make can affect the performance of your applications.

# **About this task**

If you are planning to create and maintain a small, stand-alone system with limited requirements for availability and performance, it is possible to achieve this relatively quickly. However, if you are planning a large or complex system, or if you have specific requirements for high availability or performance, it is worth taking time to understand the factors that can influence your design and the techniques that you can use to optimize it. As a starting point, consider the following aspects of your system and understand how these factors can influence performance:

#### **Message flows**

A message flow includes an input node that receives a message from an application over a particular protocol; for example, IBM MQ. The message must be parsed by the input node, and the performance impact of this parsing varies according to the parser that is used and the number of parses required. You can reduce the impact of parsing by using some optimization techniques such as parsing avoidance or partial parsing. For more information about parsing, see "Parsing and [message](#page-2708-0) flow [performance"](#page-2708-0) on page 2697.

The number and length of message flows have implications for performance, and it is important to keep the number of nodes to a minimum. See "Message flow design and [performance"](#page-2700-0) on page 2689 for more information about optimizing message flow performance. Other aspects of processing in a message flow that might affect performance are the amount, efficiency, and complexity of ESQL, access to databases, and how many message tree copies are made. For more guidance about these factors, see "Code design and [performance"](#page-2701-0) on page 2690.

It is also important to consider how you split your business logic; how much work should the application do, and how much should the message flow do? Every interaction between an application and a message flow involves I/O and message parsing, and therefore adds to processing time. Design your message flows, and design or restructure you applications, to minimize these interactions.

#### **Messages and message models**

The type, format, and size of the messages that are processed can have a significant effect on the performance of a message flow. For example, if you process persistent messages, they must be stored for safekeeping.

If you do not plan to interrogate the structure, you can use the BLOB domain.

If you are working with general text or binary messages, then you need to create a DFDL (or MRM) model to describe the message. The organization of the model can have a significant effect on performance. For fields that are choices, are optional, or are in arrays, the model must identify the field as efficiently as possible. Use tags (named initiators in DFDL) if they are available. To resolve a choice, DFDL provides a direct dispatch mechanism, which avoids parsing each branch in turn if there is a field that indicates which branch to take. If you are using a DFDL discriminator, ensure that the discriminator is placed so that it is evaluated as early as possible. While regular expressions can be used to identify and extract fields, they are generally slower than other techniques.

If you are working in XML, be aware that it can be verbose, and therefore produce large messages. However, XML message content is easier to understand than other formats, such as binary fixedlength format.

For more information about these factors, see Performance considerations for regular expressions in TDS messages.

#### **Integration node configuration**

You can create and configure one or more integration nodes, on one or more computers, and for each integration node you can create multiple integration servers, and multiple message flows. Your configuration decisions can influence message flow performance, and how efficiently messages can be processed.

For more information about these factors, see "Tuning the [integration](#page-2773-0) node" on page 2762, and "Optimizing message flow [throughput"](#page-2774-0) on page 2763.

# <span id="page-28-0"></span>**Planning for security**

It is important to be aware of security issues when you are planning to install and use IBM App Connect Enterprise.

# **About this task**

On Linux® and UNIX systems, you must complete security tasks before you install IBM App Connect Enterprise. On Windows systems, security tasks are completed during and after installation.

After installation, refer to one of the following documents for further security considerations:

• For Windows, Linux and UNIX systems, see ["Creating](#page-2644-0) user IDs" on page 2633.

For an introduction to various aspects of security, see "Security [overview"](#page-2502-1) on page 2491.

# <span id="page-28-1"></span>**Replicating your environment for multiple users**

You can ensure that your environment is more easily reproducible by using scripting and virtualization, in addition to documentation.

# **About this task**

You can create environment instances by using Chef scripts to automate installation. For more information about Chef, see ["Chef"](#page-26-1) on page 15.

#### **Procedure**

- 1. Download the IBM App Connect Enterprise installation images.
- 2. Download the Chef Cookbook for IBM App Connect Enterprise from [GitHub.](https://github.com/ot4i-cookbooks/ibm_integration_bus)
- 3. Add the IBM App Connect Enterprise cookbook to the Chef server.

Alternatively, if you are using Chef solo, add the cookbook to your file system.

4. Set the recipe attributes to point to the FTP or HTTP server.

5. Run the Chef scripts.

# <span id="page-30-0"></span>**Chapter 2. Migrating**

To migrate an integration server or integration node from IBM App Connect Enterprise 11.0 or IBM Integration Bus 10.0 to IBM App Connect Enterprise 12.0, plan your migration strategy, perform premigration tasks, migrate your domain components, or server configuration and resources, then complete post-migration tasks.

# **Before you begin**

**Tip:** Check for migration information updates on the IBM App Connect [Enterprise](https://www.ibm.com/support/home/product/N745722N02959K75/IBM_App_Connect_Enterprise) support web page.

# **About this task**

Video: IBM App Connect Enterprise - Migration and Extraction

In this demo, Ben Thompson gives an overview of migrating from IBM Integration Bus V10 to IBM App Connect Enterprise V11.

#### **Note:**

This video was created for App Connect Enterprise 11.0, but also applies to App Connect Enterprise 12.0.

# <span id="page-30-1"></span>**Preparing for migration**

Plan the order and extent of the migration of components and resources to IBM App Connect Enterprise 12.0.

# **About this task**

To prepare for migration, complete the following steps.

# **Procedure**

1. Check that your current installation of IBM App Connect Enterprise Version 11.0 or IBM Integration Bus 10.0 is at a supported level for migration (see ["Supported](#page-31-0) migration paths" on page 20).

For the latest details of all supported levels of hardware and software, see the [IBM App Connect](https://www.ibm.com/support/pages/node/6456781) Enterprise system [requirements](https://www.ibm.com/support/pages/node/6456781) website.

- 2. Some function that was available in IBM Integration Bus is not currently available in IBM App Connect Enterprise 12.0; elements of this function are to be made available in fix pack updates. For details of which commands, policy types, and other resources are unavailable in IBM App Connect Enterprise at this fix pack release, see the Frequently asked questions about website.
- 3. Determine your migration priorities by following the steps in ["Migration](#page-31-1) planning" on page 20.
- 4. Review the options that are available to install IBM App Connect Enterprise 12.0 components on the same computer as components from IBM App Connect Enterprise Version 11.0 or IBM Integration Bus 10.0 (see ["Coexistence](#page-81-0) of IBM App Connect Enterprise 12.0 with previous versions" on page 70).
- 5. Learn about new and changed function in Version 12.0 by reading What's new in ?.

These changes might affect how you want to use your migrated components in the future.

6. Review the IBM MQ configuration options that you can include in your migration plan in ["IBM MQ and](#page-39-0) migration to IBM App Connect [Enterprise](#page-39-0) 12.0" on page 28.

These changes might affect your choice of integration node migration option.

7. Review the options for migrating your integration nodes and integration servers, and decide whether to use extract migration or parallel migration (see "IBM App Connect [Enterprise](#page-40-0) migration options" on [page](#page-40-0) 29).

8. Review the technical changes in behavior in Version 12.0 in ["Behavioral](#page-33-0) changes in Version 12.0" on [page](#page-33-0) 22.

These changes might affect your post-migration development tasks.

9. Check the requirements for other products on which Version 12.0 components might depend.

If you configured your message flows to use external resources, such as databases or event monitoring applications, you might have to modify your configuration. You can find details of supported versions of complementary products on the IBM App Connect Enterprise system [requirements](https://www.ibm.com/support/pages/node/6456781) web page.

# **What to do next**

After you plan your migration, complete the pre-migration tasks by following the instructions in "Performing [pre-migration](#page-52-0) tasks" on page 41.

# <span id="page-31-0"></span>**Supported migration paths**

You can migrate to IBM App Connect Enterprise 12.0 from IBM App Connect Enterprise Version 11.0 and IBM Integration Bus 10.0.

**Note:** For the latest details of all supported levels of hardware and software, see the [IBM App Connect](https://www.ibm.com/support/pages/node/6456781) Enterprise system [requirements](https://www.ibm.com/support/pages/node/6456781) website.

You can migrate from IBM App Connect Enterprise 11.0 or IBM Integration Bus 10.0 to either the Advanced Edition or Standard Edition of IBM App Connect Enterprise 12.0; do not migrate integration nodes or servers to the Developer Edition.

You can use either parallel or extract migration to migrate integration nodes and managed integration servers to IBM App Connect Enterprise 12.0, as described in ["Performing](#page-72-0) parallel migration for an [integration](#page-72-0) node " on page 61 and ["Performing](#page-68-1) extract migration of an integration node or integration [server"](#page-68-1) on page 57.

Independent integration servers that were created in IBM App Connect Enterprise 11.0 can be started in IBM App Connect Enterprise 12.0 without the need to migrate them or their resources. However, integration server work directories are typically created as transient rather than long-term artifacts, and many users prefer to rebuild them when moving from one version to another.

You can use the IBM Integration Explorer view of the IBM App Connect Enterprise Toolkit to add connections for integration servers and integration nodes. IBM App Connect Enterprise Toolkit Version 12.0 supports Version 12.0 integration servers and integration nodes only. Connections to integration servers and integration nodes that are running on previous releases are not supported.

# <span id="page-31-1"></span>**Migration planning**

The order in which you migrate your IBM App Connect Enterprise 11.0 or IBM Integration Bus 10.0 environment depends on whether your priority is to include new development features, take advantage of new operational features, or simply implement a fully supported version of IBM App Connect Enterprise 12.0.

If you are migrating from IBM Integration Bus 10.0, your existing environment might consist of any of the following components:

- Integration nodes that support production applications
- Build systems that create deployable resources from the development source files
- Integration nodes that are used for testing applications
- Integration nodes that are used for developing applications
- Instances of the IBM Integration Toolkit

The order in which you migrate your environment to IBM App Connect Enterprise 12.0 is likely to depend on which of the following factors is most important to you:

- ["Supported](#page-32-0) version or new operational features" on page 21
- "New [application](#page-32-1) features" on page 21

In both circumstances, you can use parallel migration. If you are migrating an integration server, you can use the **mqsiextractcomponents** command to migrate the configuration and resources that exist for your integration server to IBM App Connect Enterprise 12.0.

# <span id="page-32-0"></span>**Supported version or new operational features**

If your priority in migrating to IBM App Connect Enterprise 12.0 is simply to have an environment that is at a fully-supported version of IBM App Connect Enterprise 12.0, and you do not need to use any of the new Version 12.0 features immediately, there is a minimum number of steps you must complete.

If your priority in migrating to IBM App Connect Enterprise 12.0 is to use the new Version 12.0 operational features, you can update your integration nodes first. You can use existing development environments and application build processes, and deploy your existing BAR files until you are ready to migrate your development resources.

In either scenario, you migrate the components of your environment in the following order:

- 1. Migrate the integration nodes that support your test environment.
- 2. Implement new Version 12.0 operational functionality on your test environment or, at a minimum, update existing operational functionality:
	- If you are using IBM Integration Explorer in your existing IBM Integration Bus environment, define new operational procedures that use the web user interface. You cannot use previous versions of IBM Integration Explorer to administer IBM App Connect Enterprise 12.0.
	- If you are using scripts to administer your existing environment, update any scripts that use commands that connect to integration nodes. The parameters in IBM Integration Bus 10.0 that are used by commands that connect to integration nodes have changed in Version 12.0.
- 3. Migrate the integration nodes that support your production environment.
- 4. Implement new Version 12.0 operational functionality on your production environment or, at a minimum, update existing operational functionality.
- 5. If you have any integration nodes that support your development environment, migrate these integration nodes to Version 12.0.
- 6. Update your build system to create Version 12.0 deployable resources. If required, update build scripts to take advantage of new Version 12.0 operational functionality but, at a minimum, update any scripts that use commands that connect to integration nodes.
- 7. Install IBM App Connect Enterprise 12.0 on your developer workstations. If you cannot migrate all developer workstations at the same time, you must create separate development streams. You cannot use Version 12.0 development tools to build applications for an environment that is running a previous version of IBM App Connect Enterprise or IBM Integration Bus.
- 8. Import development resources from your previous Toolkit.

To migrate integration nodes, use parallel migration (see "IBM App Connect [Enterprise](#page-40-0) migration options" on [page](#page-40-0) 29).

When you have imported all the development resources, you can uninstall the previous versions of IBM Integration Toolkit, and any integration nodes that you do not want to migrate.

# <span id="page-32-1"></span>**New application features**

If your priority in migrating to IBM App Connect Enterprise 12.0 is to develop applications that take advantage of new functions and features in Version 12.0, you can install a new development environment alongside your existing development environment, and create new build, test, and production environments to support your Version 12.0 development.

In this scenario, you migrate the components of your environment in the following order:

- 1. Install IBM App Connect Enterprise 12.0 on your developer workstations. To maintain existing applications in your existing environment while you are building new applications for Version 12.0, you must run two development streams. You cannot use Version 12.0 development tools to build applications for an environment that is running a previous version of IBM App Connect Enterprise or IBM Integration Bus.
- 2. If you are updating an existing application, import development resources from your previous Toolkit.
- 3. Develop applications that take advantage of the Version 12.0 features.
- 4. Create a new build system that creates Version 12.0 deployable resources. You can use build scripts from your previous version but you must update any scripts that use commands that connect to integration nodes. The parameters in IBM Integration Bus 10.0 that are used by commands that connect to integration nodes have changed in Version 12.0.
- 5. Create one or more IBM App Connect Enterprise 12.0 integration nodes to support the testing of the Version 12.0 applications.
- 6. Update existing operational functionality:
	- If you are using IBM Integration Explorer in your existing IBM Integration Bus environment, define new operational procedures that use the web user interface. You cannot use previous versions of IBM Integration Explorer to administer IBM App Connect Enterprise 12.0.
	- If you are using scripts to administer your existing environment, update any scripts that use commands that connect to integration nodes.
- 7. Deploy Version 12.0 applications to the Version 12.0 testing environment as required.
- 8. Create one or more IBM App Connect Enterprise 12.0 integration nodes to support production use of the Version 12.0 applications.
- 9. Deploy Version 12.0 applications to the Version 12.0 production environment as required.
- 10. Migrate or deprecate applications from the original environment as required.

This type of migration is known as parallel migration (see "IBM App Connect [Enterprise](#page-40-0) migration [options"](#page-40-0) on page 29).

When all applications are migrated to Version 12.0, you can uninstall the original environment.

# <span id="page-33-0"></span>**Behavioral changes in Version 12.0**

Depending on your current version of IBM Integration Bus or App Connect Enterprise, IBM App Connect Enterprise 12.0 might introduce technical changes in behavior. These changes might affect your postmigration development tasks.

Review the following changes to see how your post-migration development tasks might be affected:

- ["Platform](#page-34-0) support" on page 23
- "Policies control and update message flow and message flow node [properties"](#page-34-1) on page 23
- "Nodes that are no longer [available"](#page-34-2) on page 23
- "IBM App Connect Enterprise 12.0 REST [administration](#page-34-3) API (REST API) Version 2 is available to issue [administration](#page-34-3) commands" on page 23
- "Keystore format for [administration](#page-35-0) security" on page 24
- "Additional options for [administration](#page-35-1) security" on page 24
- ["Administration](#page-35-2) scripts might need to be updated" on page 24
- ["Publication](#page-36-0) of statistics to the web user interface is enabled by default" on page 25
- "UUIDs are not assigned to the integration node, integration server, [application,](#page-36-1) or message flow [components"](#page-36-1) on page 25
- "Message flow [monitoring"](#page-36-2) on page 25
- "LDAP [authentication](#page-36-3) and local passwords" on page 25.
- "HTTPConnector and [HTTPSConnector](#page-37-0) policies" on page 26

# <span id="page-34-0"></span>**Platform support**

IBM App Connect Enterprise 12.0 is available on:

- Windows
- Linux
- AIX®

For more information about the operating systems that are supported, see IBM App Connect [Enterprise](https://www.ibm.com/software/reports/compatibility/clarity-reports/report/html/softwareReqsForProduct?deliverableId=9305DA803ED511E7BE8E09C6CE305F89&osPlatforms=Linux%7CWindows&duComponentIds=D002%7CS001&optionalCapIds=341%7C7%7C47%7C9%7C1%7C131%7C39%7C8%7C184%7C27%7C186%7C15%7C26) 12.0 system [requirements](https://www.ibm.com/software/reports/compatibility/clarity-reports/report/html/softwareReqsForProduct?deliverableId=9305DA803ED511E7BE8E09C6CE305F89&osPlatforms=Linux%7CWindows&duComponentIds=D002%7CS001&optionalCapIds=341%7C7%7C47%7C9%7C1%7C131%7C39%7C8%7C184%7C27%7C186%7C15%7C26).

### <span id="page-34-1"></span>**Policies control and update message flow and message flow node properties**

In IBM Integration Bus 10.0, configurable services were used to control and update connection properties and other operational properties of message flows and message flow nodes at run time. In IBM App Connect Enterprise 12.0, you can use policies for these tasks.

You can migrate your existing configurable policies by using the **mqsiextractcomponents** command. If you are performing parallel migration, you need to create policies to replace your configurable services.

<span id="page-34-2"></span>For more information, see ["Overriding](#page-335-0) properties at run time with policies" on page 324.

# **Nodes that are no longer available**

Your message flows from earlier versions work in IBM App Connect Enterprise 12.0. However, a number of message flow nodes are not available in Version 12.0; if your earlier message flows include them, consider reworking them.

The following nodes are not available in IBM App Connect Enterprise 12.0:

- DataDelete node
- DataInsert node
- DataUpdate node
- Extract node.
- Mapping node from WebSphere® Message Broker Version 7.0 and earlier versions
- MQOptimizedFlow node
- Real-timeOptimizedFlow node
- Warehouse node

If you try to use a message flow that contains any of these nodes, the message flow does not start and message BIP2355 is written to the syslog. The message mapping (.msgmap) on these nodes can be viewed but they cannot be deployed to the run time environment in IBM App Connect Enterprise 12.0.

<span id="page-34-3"></span>For more information, see Built-in nodes.

# **IBM App Connect Enterprise 12.0 REST administration API (REST API) Version 2 is available to issue administration commands**

IBM App Connect Enterprise 12.0 does not include the IBM Integration API. Instead, you can use the REST API (Version 2) that is provided in IBM App Connect Enterprise 12.0 to issue administration commands.

For more information, see "Managing resources by using the [administration](#page-345-0) REST API" on page 334.

# **Web user interface extended to support administration tasks**

IBM App Connect Enterprise 12.0 does not include IBM Integration Explorer. Instead, the web user interface is extended to support integration node administration tasks such as creating and managing integration servers, and deploying and managing resources.

<span id="page-35-0"></span>For more information, see web user interface.

# **Keystore format for administration security**

The certificate store for use in securing the REST Administration port, which is used by the Web User Interface and IBM App Connect Enterprise Toolkit must be a .pem .p12 or .pfx format. This certificate store cannot be in JKS format, and hence must be a separate certificate store from the certificate store that used by the integration server for things such as HTTPS message flow nodes.

<span id="page-35-1"></span>For more information, see "Authorizing users for [administration"](#page-2527-0) on page 2516.

# **Additional options for administration security**

In IBM App Connect Enterprise 12.0, you have two options for configuring administration security. As in previous versions, you can configure queue-based permissions by using IBM MQ queues on the queue manager that is specified on the integration node. Alternatively, you can configure file-based permissions on your integration node, which you set by using the **mqsichangefileauth** command.

If you configure administration security, then you perform parallel migration to integration nodes that are not configured with queue managers, you must reconfigure your administration security to use file-based permissions. Any security permissions that are set before migration are not retained after migration.

<span id="page-35-2"></span>For more information, see "Authorizing users for [administration"](#page-2527-0) on page 2516.

# **Administration scripts might need to be updated**

A number of commands are not available in this release. In addition, some parameters for administration commands that connect to integration nodes and integration servers were changed. For more information, see commands. The **MQBrokerConnectionParameters** IBM Integration API class is also deprecated (see the Javadoc for the IBM [Integration](../com.ibm.etools.mft.cmp.doc/index.html) API).

# **IBM App Connect Enterprise Toolkit help topics might include details of function that is not available to you**

By default, the IBM App Connect Enterprise Toolkit is now configured to use online product documentation to provide context-sensitive help from the latest information that is available. In previous versions, the Toolkit contained local help documentation, which was not automatically updated when new information became available. The way that help is displayed in the IBM App Connect Enterprise Toolkit is not changed. However, the content of the IBM App Connect Enterprise section of the online product documentation is updated when fix packs are made available. If you do not deploy the latest fix pack, the help information might include details of function that is not available to you.

If you do not want to access the online product documentation, you can download and install a local source of product documentation. For more information about local documentation options, see Adding documentation to the IBM App Connect Enterprise Toolkit.

# **Message maps: change in behavior**

In IBM App Connect Enterprise 12.0, the behavior of the **Assign** transform in the Graphical Data Mapping editor has been corrected when you assign an empty string to an element.

- In previous versions of IBM Integration Bus, when you perform an **Assign** transform on a target element that is defined as **xsd:string**, the Graphical Data Mapping editor sets the internal NULL value in the message tree for that element.
- In IBM App Connect Enterprise 12.0, when you perform an **Assign** transform on a target element that is defined as **xsd:string**, the Graphical Data Mapping editor sets the element value to the empty string '' value.

For message formats such as XML, this change in behavior has no impact on the message flow. However, if your message flow has logic that tests that the value of an element is the internal NULL value, you must modify the test to look for the empty string value. Alternatively, you must modify the map to use the new **iib:nullvalue()** function. To call the new function, you use a **Custom XPath** transform.

# **Message maps are validated at deployment time**

In IBM App Connect Enterprise 12.0, message maps are prepared for execution on deployment instead of when the first message flows through the Mapping node. For more information, see Deploying message maps.

# **Java isolation is active and cannot be disabled**

Previous versions of IBM Integration Bus did not support Java isolation in applications. All Java that was deployed to the execution group was loaded into a single class loader, which was used by all JavaCompute nodes in all applications. This behavior precluded the use of duplicate classes.

When you create an application in IBM Integration Bus 10.0, Java isolation is enabled by default. For each application, a Java class loader is built that contains only the Java that is deployed in that application and any included static libraries.

When you create an application in IBM App Connect Enterprise 11.0 or later, Java isolation is active and you cannot disable it.

# <span id="page-36-0"></span>**Publication of statistics to the web user interface is enabled by default**

When an integration node or integration server is created in IBM App Connect Enterprise Version 11.0.0.8 or later, the publication of resource statistics and message flow snapshot statistics is activated by default. The publication of archive statistics is turned off by default. The **publicationOn** property in the server.conf.yaml or node.conf.yaml file is explicitly set to active and the **outputFormat** property is set to json, which enables the publication of snapshot data to the web user interface. The **reportingOn** property is explicitly set to true, which enables resource statistics for the integration node or server to be published automatically to the web user interface.

For integration nodes and servers that were created before IBM App Connect Enterprise Version 11.0.0.8, the publication of all statistics was turned off by default. To enable the publication of statistics for integration nodes or servers that were created before V11.0.0.8, edit the relevant .conf.yaml file and activate the **publicationOn** and **reportingOn** properties, as required.

For more information, see "Managing resource statistics [collection"](#page-2752-0) on page 2741 and ["Configuring](#page-2740-0) the collection of message flow statistics by using a .yaml [configuration](#page-2740-0) file" on page 2729.

# <span id="page-36-1"></span>**UUIDs are not assigned to the integration node, integration server, application, or message flow components**

In IBM App Connect Enterprise 11.0 and later, UUIDs are not assigned to the integration node, integration server, application, or message flow components. When these fields are displayed (in monitoring events, for example), they are set to all zeros.

<span id="page-36-2"></span>For more information, see "The [monitoring](#page-2789-0) event" on page 2778.

# **Message flow monitoring**

Monitoring events are issued in a new format that provides additional information. However, the format that was used in IBM Integration Bus 10.0 can also be used in IBM App Connect Enterprise 12.0 by editing the eventFormat property in the Monitoring.MessageFlow section of the .conf.yaml file.

<span id="page-36-3"></span>For more information, see "Activating [monitoring"](#page-2815-0) on page 2804.

# **LDAP authentication and local passwords**

If a web user account has a local password, and LDAP authentication is enabled, the local password is ignored. When LDAP authentication is enabled, all web user logins must be authenticated by using LDAP. Any local passwords are ignored. For more information, see "Enabling LDAP [authentication"](#page-2522-0) on page [2511](#page-2522-0) and command - , , and systems.

# <span id="page-37-0"></span>**HTTPConnector and HTTPSConnector policies**

HTTPConnector and HTTPSConnector policies were deprecated in IBM App Connect Enterprise 11.0 Fix Pack 5 and are not supported in IBM App Connect Enterprise 12.0. If you try to deploy one of these policy types in IBM App Connect Enterprise 12.0, you see an error and the policies are not loaded or used. Instead, configure the HTTPConnector or HTTPSConnector Resource Manager section of the server.conf.yaml file.

# <span id="page-37-1"></span>**Enhanced flexibility in interactions with IBM MQ**

Greater flexibility was introduced in IBM Integration Bus 10.0 in its interactions with IBM MQ. IBM App Connect Enterprise 12.0 maintains this enhanced flexibility.

You can configure local or client connections to IBM MQ, enabling your integration nodes to get messages from, or put messages to, queues on a local or remote queue manager. You can configure either a local or client connection between your integration node and your queue manager, depending on the configuration of your existing architecture. If your IBM MQ queue manager is running on the same machine as your integration node, you can specify a local connection to the queue manager. Alternatively, if the IBM MQ queue manager that you want to connect to is hosted on a separate machine from IBM App Connect Enterprise, you can configure a client connection from your integration node so that it can access the messages on the remote queue manager.

When you configure a connection from an MQ node to an IBM MQ queue manager, you can optionally configure the connection to use a security identity for authentication, SSL for confidentiality, or both. The security identity, which passes user name and password security credentials to the queue manager, can be used on connections to local or remote queue managers. For connections to remote queue managers, you can choose whether to use the SSL protocol to provide confidentiality on the client connection. IBM App Connect Enterprise supports a subset of the SSL functionality that is supported by IBM MQ. For more information, see ["Connecting](#page-758-0) to a secured IBM MQ queue manager" on page 747.

**Note:** You cannot use a secured queue manager as the local default queue manager for an integration node or an integration server.

You can get messages from, or put messages to, IBM MQ queues on local or remote queue managers, by configuring the connection properties of the following MQ nodes:

- node
- node
- node
- node

Alternatively, you can specify a queue manager to be associated with the integration node by using the **-q** parameter on the **mqsicreatebroker** command. This queue manager is used by default for MQ processing in the message flow if no queue manager is specified explicitly on the MQ node. This queue manager is also used by some message flow nodes that require a queue manager to be specified on the integration node, such as the event-driven processing nodes used for aggregation, timeout, message collection, and message sequencing. The **-q** parameter specifies the name of a queue manager, but it does not create the queue manager automatically. You must define and start the queue manager as separate tasks, in addition to specifying it with the **mqsicreatebroker** command.

Message flows can contain multiple MQInput and MQOutput nodes, each of which can access different queue managers specified in the MQ node. For more information, see node and node.

IBM MQ is not a prerequisite for using IBM App Connect Enterprise, which means that you can develop and deploy applications with IBM App Connect Enterprise independently of IBM MQ. However, some IBM App Connect Enterprise features require access to IBM MQ, including the MQ nodes and the event-driven processing nodes that are used for aggregation and timeout flows, message collections, and message sequences. IBM MQ is not provided as part of the IBM App Connect Enterprise installation package;

however, when you purchase a license for IBM App Connect Enterprise, your license entitles you to install IBM MQ for use by App Connect Enterprise, within the terms of the license.

The following IBM App Connect Enterprise features require IBM MQ Server to be installed on the same machine as the integration node, and they are available for use only if you specify a queue manager on the integration node:

- Queue-based administration security (MQ is not required for file-based security)
- Global transactionality
- FTEInput and FTEOutput nodes
- CDInput and CDOutput nodes
- Integration nodes with HTTP listeners
- HTTP proxy servlet
- High availability configurations

The integration node listener requires access to IBM MQ Server, so you must install it if you want to use an integration node listener to manage HTTP messages in your HTTP or SOAP flows. However, if you use HTTP nodes or SOAP nodes with the integration server embedded listener, they do not require access to IBM MQ.

The following IBM App Connect Enterprise features require access to system queues on a local queue manager (running on the same machine as the integration node) for the storage and retrieval of state information:

- Queue-based administration security (system queues are not required for *file-based* security).
- Integration node HTTP listener.
- HTTP proxy servlet.

The following IBM App Connect Enterprise features require access to system queues on a either a local or remote queue manager for the storage and retrieval of state information:

- Record and replay.
- Event-driven processing nodes (aggregate, collector, sequence, resequence, and timeout nodes).

For information about creating the system queues, see ["Creating](#page-110-0) the default system queues on an IBM MQ queue [manager"](#page-110-0) on page 99.

On Linux and AIX systems only, you must also configure the IBM MQ environment that you want the integration node to use before you start it. If you do not set the environment, your integration node might not run in the expected location. For more information, see "Setting the IBM MQ [environment](#page-95-0) on Linux and AIX" on [page](#page-95-0) 84.

The MQInput, MQOutput, MQGet, and MQReply nodes require that IBM MQ is installed either locally or remotely, but they do not require a queue manager to be specified on the integration node unless you want to use this queue manager by default for your local MQ connection. For more information, see ["Configuring](#page-755-0) a local connection to IBM MQ" on page 744 and ["Configuring](#page-756-0) a client connection to IBM MQ" on [page](#page-756-0) 745.

The SAPInput, SAPReply, and SAPRequest nodes require that either IBM MQ Client or Server is installed on the same machine as the integration node, and they require a queue manager to be specified on the integration node.

For a list of the main IBM App Connect Enterprise features, including information about the features that require the installation of IBM MQ Client or Server, see features.

For a summary of the features that are new to IBM App Connect Enterprise 12.0, see What's new in ?.

# <span id="page-39-0"></span>**IBM MQ and migration to IBM App Connect Enterprise 12.0**

During migration, you might want to configure IBM App Connect Enterprise 12.0 to take advantage of the increased flexibility that was introduced in IBM Integration Bus 10.0 for its interactions with IBM MQ.

Greater flexibility was introduced in IBM Integration Bus 10.0 in its interactions with IBM MQ; IBM App Connect Enterprise 12.0 maintains this enhanced flexibility. See "Enhanced flexibility in [interactions](#page-37-1) with IBM MQ " on [page](#page-37-1) 26 and "IBM MQ [topologies"](#page-750-0) on page 739.

In IBM Integration Bus 10.0, the integration layer of your architecture must contain IBM MQ (or IBM MQ) queue managers. If you have queues that you use in integration applications, you must have an existing IBM MQ (or IBM MQ) topology in which application messages are routed to the queue manager that is specified on the integration node by using IBM MQ (or IBM MQ) channels, remote queue definitions, and distributed messaging. It might be possible to simplify your system so that your message flows interact directly with remote queue managers, which might simplify the topology that you need to manage. This simplification requires that you redesign your message flows and your topology, and is more than just a migration of your existing solution. However, you might want to include these activities as part of your migration plans.

To determine which components of your existing deployment are using capabilities that require IBM MQ or (IBM MQ) queue managers to be a part of the integration layer of your IBM App Connect Enterprise 12.0 architecture, and which components are using capabilities that can integrate with IBM MQ application queues on a remote queue manager, see ["Installing](#page-107-1) IBM MQ" on page 96.

Depending on whether you can change your IBM MQ topology during the migration process, you have the following options for migrating integration nodes:

- Create a new Version 12.0 integration node and associate the integration node with a new queue manager. Add the new queue manager into your IBM MQ network, migrate the applications from the original integration node, and redirect application queues as required (parallel migration).
- Create a new Version 12.0 integration node and associate the integration node with the same queue manager as the original integration node. Migrate the applications from the original integration node, and keep the IBM MQ application endpoints and IBM MQ topology the same (parallel migration).

**Note:** This option cannot be used if your integration node has message flows that contain the following message flow nodes:

- AggregateControl
- AggregateReply
- AggregateRequest
- Collector
- Sequence
- Resequence
- TimeoutControl
- TimeoutNotification

These nodes use MQ queues to save state, which cannot be shared between integration nodes.

• Create a new Version 12.0 integration node and do not associate the integration node with a queue manager. Migrate the applications from the original integration node, and configure message flows that require IBM MQ queues to connect to specified queue managers, either by directly configuring the message flow or by using a policy (parallel migration).

For more information, see "IBM App Connect [Enterprise](#page-40-0) migration options" on page 29.

# <span id="page-40-0"></span>**IBM App Connect Enterprise migration options**

IBM App Connect Enterprise 12.0 supports parallel migration and extract migration to migrate your application logic to Version 12.0 systems.

If you want to reproduce the integration node function on another computer, you can use *parallel migration* to associate the application logic on your existing integration node with a separate Version 12.0 integration node. For more information, see ["Performing](#page-72-0) parallel migration for an integration node " on [page](#page-72-0) 61.

By using *extract migration*, you can migrate the configuration and resources of existing integration nodes and servers to IBM App Connect Enterprise 12.0, as described in ["Performing](#page-68-1) extract migration of an [integration](#page-68-1) node or integration server" on page 57.

Independent integration servers that were created in IBM App Connect Enterprise 11.0 can be started in IBM App Connect Enterprise 12.0, without the need to migrate them or their resources. However, integration server work directories are typically created as transient rather than long-term artifacts, and many users prefer to rebuild them when moving from one version to another.

# **Restrictions**

Consider the following restrictions before you decide whether to use parallel migration for your integration nodes.

#### **IBM MQ enhancements**

Greater flexibility was introduced in IBM Integration Bus 10.0 in its interactions with IBM MQ; IBM App Connect Enterprise 12.0 maintains this enhanced flexibility. Ensure that you are using a supported version of IBM MQ to take advantage of the greater flexibility.

If you use parallel migration, you can install and configure an IBM App Connect Enterprise 12.0 deployment that takes advantage of the IBM MQ flexibility, and then move your applications into the Version 12.0 deployment.

For more information, see "IBM MQ and migration to IBM App Connect [Enterprise](#page-39-0) 12.0" on page [28](#page-39-0).

#### **Maintaining administration security**

If you have administration security configured in your current environment by using IBM MQ queues, and you perform parallel migration, you must re-create the equivalent administration security settings by using file-based permissions on your new integration nodes (see ["Authorizing](#page-2527-0) users for [administration"](#page-2527-0) on page 2516).

# <span id="page-40-1"></span>**Example migration scenarios**

Example migration scenarios demonstrate how to migrate message flows and applications from IBM Integration Bus 10.0 to IBM App Connect Enterprise 12.0.

• "Migrating an integration node with [configurable](#page-41-0) services " on page 30

This scenario shows how to migrate an IBM Integration Bus 10.0 integration node that has configurable services for external resources. The Version 10.0 node also has a specific user ID and password that is associated with one or more resources by using the **mqsisetdbparms** command.

• "Migrating an [integration](#page-42-0) node with multiple integration servers" on page 31

This scenario uses the **mqsiextractcomponents** command to migrate an IBM Integration Bus 10.0 integration node with multiple integration servers to IBM App Connect Enterprise 12.0 independent integration servers.

• "Migrating an integration server that contains [applications](#page-44-0) and a shared library" on page 33

This scenario shows how to migrate an IBM Integration Bus 10.0 integration server with applications and a shared library to IBM App Connect Enterprise 12.0.

• "Migrating an SAP [integration](#page-45-0) flow" on page 34

This scenario shows how to migrate an SAP integration flow that runs on IBM Integration Bus 10.0.

# <span id="page-41-0"></span>**Migrating an integration node with configurable services**

Migrate an IBM Integration Bus 10.0 integration node that has configurable services for external resources, and a specific user ID and password that is associated with one or more resources by using the **mqsisetdbparms** command.

#### **About this task**

In this scenario, a simple flow that contains a FileInput node and a FileOutput node is deployed to an IBM Integration Bus 10.0 integration server, then to an integration node. An FtpServer configurable server has been created by using the following command:

```
mqsicreateconfigurableservice MigrationNode -c FtpServer -o FtpServer01 
-n serverName,scanDelay,transferMode,connectionType,securityIdentity 
-v one.hursley.abc.com:123,20,Binary,ACTIVE,myftp
```

| (Palette<br>Web Services                                 | A                 | Flow Exerciser: 0 9 11 | 0 0                                                                               |  |
|----------------------------------------------------------|-------------------|------------------------|-----------------------------------------------------------------------------------|--|
| Q SCA                                                    |                   |                        |                                                                                   |  |
| WebSphere Adapters                                       |                   |                        |                                                                                   |  |
| Routing                                                  |                   |                        |                                                                                   |  |
| NET                                                      | P                 | File Input             | File Output                                                                       |  |
| Graph   User Defined Properties                          |                   |                        |                                                                                   |  |
|                                                          |                   |                        |                                                                                   |  |
| Properties & Problems @ Outline @ Tasks @ Deployment Log |                   |                        |                                                                                   |  |
|                                                          |                   |                        |                                                                                   |  |
| File Input Node Properties - File Input                  |                   |                        |                                                                                   |  |
| Description                                              |                   |                        |                                                                                   |  |
| Basic                                                    | Remote Transfer   | J                      |                                                                                   |  |
| Input Message Parsing                                    | Transfer protocol | FTP                    |                                                                                   |  |
| Parser Options                                           | Server and port   | ftpbroker              |                                                                                   |  |
| Polling                                                  |                   |                        | e.q. ftp.server.com:21 (if port not specified 21 is assumed for FTP, 22 for SFTP) |  |
| Retry                                                    |                   |                        |                                                                                   |  |
| Records and Elements                                     | Security identity | myftp                  |                                                                                   |  |

The following steps describe how to migrate the flow to IBM App Connect Enterprise 12.0.

# **Procedure**

1. Back up the IBM Integration Bus 10.0 integration node by using the **mqsibackupbroker** command.

mqsibackupbroker *IntegrationNode* -d *directory*

A file with a name in the format intNodeName\_yyMMdd\_HHmmss.zip is created in the specified directory.

2. In IBM App Connect Enterprise 12.0, use the **mqsicreatebroker** command to create a new integration node.

mqsicreatebroker *IntegrationNode*

3. Start the integration node by running the command mqsistart *IntegrationNode*.

4. Create the directory structure servers\IntegrationServer under the integration node work path (\$MQSI\_WORKPATH). For example, on Windows: C:\ProgramData\IBM\MQSI\components\IntegrationNode

```
\servers\IntegrationServer.
```
- 5. Stop the integration node by running the command mqsistop IntegrationNode.
- 6. Use the **mqsiextractcomponents** command to migrate the IBM Integration Bus 10.0 integration server and resources to IBM App Connect Enterprise 12.0.

All deployed resources are migrated under the /run directory: C:\ProgramData\IBM\MQSI \components\IntegrationNode\servers\IntegrationServer\run.

During migration, the IBM Integration Bus 10.0 configurable services are converted to policies in IBM App Connect Enterprise 12.0. The policy project resides in the /run subfolder in the work directory. No value was specified for the policy\_project\_name; therefore, policies are created in a policy project called DefaultPolicies. For example, if the FTPServer configurable service name is ftpbroker, a policy file with name ftpbroker.policyxml is created under the run \DefaultPolicies folder in the work path.

7. Start the integration node by running the command mqsistart *V12BRK*.

You might see the following error message in the event viewer:

```
File node "File Output" in message flow "FileInOutFlow". The remote user identifier supplied
 as "myftp" is invalid.
The user identifier supplied by a securityIdentity is not valid. Either the user identifier
 is missing, or no securityIdentity definition exists, or the securityIdentity registry
 information could not be read due to a permissions problem. FTP processing for this node has
 been disabled.
Ensure that the securityIdentity is correctly defined using the mqsisetdbparms command.
```
Currently, the **mqsiextractcomponents** command does not migrate the credentials that are set by using the **mqsisetdbparms** command in IBM Integration Bus 10.0. Therefore, you need to set the security identity and other credentials by running the **mqsisetdbparms** again in IBM App Connect Enterprise 12.0:

mqsisetdbparms *V12BRK* -n ftp::myftp -u *user* -p *password*

8. Restart the IBM App Connect Enterprise 12.0 integration node by running the **mqsistop** command, followed by the **mqsistart** command.

# <span id="page-42-0"></span>**Migrating an integration node with multiple integration servers**

Use the **mqsiextractcomponents** command to migrate an IBM Integration Bus 10.0 integration node with multiple integration servers to IBM App Connect Enterprise 12.0 independent integration servers.

# **Procedure**

- 1. Create an application with a few message flows in the IBM Integration Bus 10.0 Toolkit.
- 2. Create an integration node called Migration Node.
- 3. Create three integration servers called MigrationServer1, Migrationserver2, and MigrationServer3.
- 4. Deploy the application to all of the three integration servers.
- 5. Back up the integration node by using the **mqsibackupbroker** command:

mqsibackupbroker MigrationNode -d C:\temp\

- 6. Copy the broker backup file to the IBM App Connect Enterprise 12.0 server for migration.
- 7. In IBM App Connect Enterprise 12.0, use the **mqsiextractcomponents** command to create three independent integration servers:

```
mqsiextractcomponents --source-integration-node MigrationNode --source-integration-server
 MigrationServer1 --backup-file C:\temp\MigrationNode_181114_120112.zip --target-work-
directory C:\temp\MigrationServer1 --default-application DefApp
```

```
mqsiextractcomponents --source-integration-node MigrationNode --source-integration-server
 MigrationServer2 --backup-file C:\temp\MigrationNode_181114_120112.zip --target-work-
directory C:\temp\MigrationServer2 --default-application DefApp
mqsiextractcomponents --source-integration-node MigrationNode --source-integration-server
 MigrationServer3 --backup-file C:\temp\MigrationNode_181114_120112.zip --target-work-
directory C:\temp\MigrationServer3 --default-application DefApp
```
**Note:** We specify the –default-application DefApp option to ensure that any message flows that are deployed as independent projects are moved into the default application DefApp. In IBM App Connect Enterprise 12.0, all resources must be part of an application.

8. Start the independent integration server by using the **IntegrationServer** command:

IntegrationServer --name MigrationServer1 --work-dir C:\temp\MigrationServer1

- 9. To demonstrate that the configurable services that were defined for the IBM Integration Bus 10.0 integration nodes are copied with the migrated integration server, complete the following steps.
	- a) Create a configurable service.

```
mqsicreateconfigurableservice MigrationNode -c FtpServer -o FtpServer01
-n serverName,scanDelay,transferMode,connectionType,securityIdentity -v
one.hursley.abc.com:123,20,Binary,ACTIVE,secId
```
b) Modify your message flow to use the FTP configurable service.

| No mip                                                |           |                                         |                   |                                                                                   |
|-------------------------------------------------------|-----------|-----------------------------------------|-------------------|-----------------------------------------------------------------------------------|
| 22<br>HTTPInputApplication                            |           | Favorites                               |                   |                                                                                   |
| E<br>JCN<br>P                                         |           | Lag WebSphere MQ                        |                   |                                                                                   |
| Migration<br>1                                        |           | MQTT                                    |                   |                                                                                   |
| (A) Flows<br>4                                        |           | J. Kafka                                |                   |                                                                                   |
| FileNode.msgflow                                      |           |                                         |                   |                                                                                   |
| MQNode.msgflow                                        |           | JMS                                     |                   |                                                                                   |
| MongoDB<br>1                                          |           | CHITTP                                  |                   |                                                                                   |
| Flows<br>10                                           |           | AREST                                   |                   |                                                                                   |
| R<br>MQ<br>D                                          |           | Web Services                            |                   |                                                                                   |
| R<br>ORA<br>-                                         |           | પર SCA                                  |                   |                                                                                   |
| Flows<br>ID-                                          |           |                                         |                   |                                                                                   |
| ed ESOL=<br>ID-                                       |           | WebSphere Adapters                      |                   |                                                                                   |
| Sava<br>D                                             |           | Routing                                 | File Input,       | File Output                                                                       |
| E<br>RestAPI                                          |           | PU NET                                  |                   |                                                                                   |
| Sample_FileInput<br>Transformation Java               |           | Jan Transformation                      |                   |                                                                                   |
| D<br>C<br>BARA<br>D                                   |           | Construction                            |                   |                                                                                   |
| ಿ<br>Independent Resources                            |           |                                         |                   |                                                                                   |
| BASHIES<br>D                                          |           | Graph User Defined Properties           |                   |                                                                                   |
| CDCopy<br>A                                           |           |                                         |                   |                                                                                   |
| CDTetFix<br>4                                         |           |                                         |                   | Properties 8 Problems E Outline 2 Tasks [ Deployment Log Progress                 |
| ConversionP<br>10-                                    |           | File Input Node Properties - File Input |                   |                                                                                   |
| Debug                                                 |           |                                         |                   |                                                                                   |
|                                                       |           | Basic                                   |                   |                                                                                   |
| Integratio  83 Integratio  E. Data Projec  Data Sourc | 0<br>D    | Input Message Parsing                   | Remote Transfer   | V                                                                                 |
|                                                       | હુડે<br>1 | Parser Options                          | Transfer protocol | FTP                                                                               |
| a deg Integration Nodes                               | ﺘﻘ        | Polling                                 | Server and port   | FtpServer01                                                                       |
| EventMonitor                                          |           | Retry                                   |                   |                                                                                   |
| MigrationNode                                         |           | Records and Elements                    |                   | e.g. ftp.server.com:22 (if port not specified 21 is assumed for FTP, 22 for SFTP) |
| 4 CL MigrationServer1                                 |           | Validation                              | Security identity | <Specify the name of an (S)FTP runtime property for usemame and password>         |
| Migration<br>A                                        |           |                                         | Server directory  |                                                                                   |
| MigrationServer2                                      |           | FTP                                     |                   |                                                                                   |

- c) Save the message flow and redeploy the application to the integration server MigrationServer1.
- d) Create a new backup by using the **mqsibackupbroker** command in IBM Integration Bus 10.0.

mqsibackupbroker MigrationNode -d C:\temp\

e) In IBM App Connect Enterprise 12.0, run the **mqsiextractcomponents** command:

```
mqsiextractcomponents --source-integration-node MigrationNode --source-integration-server
 MigrationServer1 --backup-file C:\temp\MigrationNode_181114_125348.zip --target-work-
directory C:\temp\MigrationServer4 --default-application DefApp
BIP8071I: Successful command completion.
```
The folder C:\temp\MigrationServer4\run\DefaultPolicies contains the FTP configurable service policy under the IBM App Connect Enterprise 12.0 independent integration server. The FtpServer01 configurable service is available as a new policy. The FtpServer01.policyxml file contains configurations that match your FTP Server configurations.

f) Start the independent integration server by using the **IntegrationServer** command and verify the flow execution.

# <span id="page-44-0"></span>**Migrating an integration server that contains applications and a shared library**

Migrate an IBM Integration Bus 10.0 integration server that contains applications and a shared library to IBM App Connect Enterprise 12.0.

# **Procedure**

1. In IBM Integration Bus 10.0, create a shared library to contain a simple subflow. Create an application with a simple message flow that uses the subflow from the shared library.

| Application Devel. 18 12 Patterns Explorer<br>- 0                                                                                                                             |                                                                                                                                                  | ·TestFlow.msgflow 10 TestSubflow.subflow.subflo<br>m TestSubflow_Comp_ |  |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|--|
| 4日名                                                                                                                                                                           | -4 Palette                                                                                                                                       | ક્ષ્ લે<br>Flow Exerciser: DI in 14                                    |  |
| Application Development<br>New                                                                                                                                                | 2 12<br>4                                                                                                                                        |                                                                        |  |
| = [A] TestApp<br>* Flows<br>TestFlow.msgflow<br>· Referenced Libraries<br>I TestLib<br>a sk TestLib<br>Subflows<br>· TestLib<br>The TestSubflow subflow<br>· ESQLs<br>Testlib | Favorites<br>WebSphere MQ<br>Dow P<br>4 Katica<br>JMS<br>SHITP<br>0<br>HTTPingut<br>PHTTPReply<br>* HTTPRequest<br>ZHTTPHeader<br>G6 HTTPAsyncRe | 10.0<br>+ci lleg P<br>00<br>TestSubflow<br>HTTP Reply<br>HTTP Input    |  |
| > TestSubflow_Compute.esql                                                                                                                                                    | +0 HTTPAsyncRes_                                                                                                                                 |                                                                        |  |
| Inte  18 be Inte  Data  Data  Data<br>0                                                                                                                                       | 14<br>BREST<br>Graph User Defined Properties                                                                                                     |                                                                        |  |
| 14<br>1<br>· Integration Nodes                                                                                                                                                |                                                                                                                                                  | Properties % 1 Problems & Outline @ Tasks @ Deployment Log             |  |
| & IIBV10                                                                                                                                                                      |                                                                                                                                                  | I HTTP Input Node Properties - HTTP Input                              |  |
|                                                                                                                                                                               | Basic                                                                                                                                            | Settings for working with the HTTPInput node.                          |  |
|                                                                                                                                                                               | Advanced                                                                                                                                         | Path suffix for URL .<br>/hello                                        |  |
|                                                                                                                                                                               | Input Message Parsing                                                                                                                            | e.g: /path/to/service, where the full url is ?.                        |  |
|                                                                                                                                                                               | Parser Options                                                                                                                                   | Use HTTPS                                                              |  |
|                                                                                                                                                                               | D                                                                                                                                                | -<br>(1)                                                               |  |

- 2. Deploy the shared library to the IBM Integration Bus 10.0 integration node IIBV10.
- 3. Back up the IBM Integration Bus 10.0 integration node IIBV10 by using the **mqsibackupbroker** command.

```
mqsibackupbroker IIBV10 -d c:\temp
```
- 4. Create a new IBM App Connect Enterprise 12.0 integration node called ACEV12 by using the command mqsicreatebroker ACEV12.
- 5. Start the IBM App Connect Enterprise 12.0 node ACEV12 to set up the work directory.
- 6. Stop the IBM App Connect Enterprise 12.0 node.
- 7. Create a blank work directory for the integration server IS1 to be migrated to IBM App Connect Enterprise 12.0.

8. Use the **mqsiextractcomponents** command to migrate the IBM Integration Bus 10.0 integration server IS1 to IBM App Connect Enterprise 12.0, then start the integration node ACEV12.

```
mqsiextractcomponents --source-integration-node IIBV10 --source-integration-server IS1 --
backup-file c:\temp\IIBV10_181118_220025.zip 
--target-work-directory c:\ProgramData\IBM\MQSI\components\ACEV12\servers\IS1
```

```
mqsistart ACEV12
```
9. After you start the node, connect to the integration node from the IBM App Connect Enterprise Toolkit.

The application and shared library resources that were migrated from the IBM Integration Bus 10.0 node appear under the integration node ACEV12.

10. Test the migrated flow.

For example:

```
C:\user\curl_7_53_1_openssl_nghttp2_x64>curl -d "<in>Test</in>" http://localhost:7800/hello
<out>Hello Test</out>
```
# <span id="page-45-0"></span>**Migrating an SAP integration flow**

Migrate an SAP integration flow that runs on IBM Integration Bus 10.0 to IBM App Connect Enterprise 12.0.

# **About this task**

The following steps describe how to create an SAP integration flow in IBM Integration Bus 10.0, then how to migrate it to IBM App Connect Enterprise 12.0. The steps describe two different migration options: migrating to an integration node or an independent integration server. This scenario uses an SAP outbound adapter as an example; the same steps apply to an inbound adapter.

- "Creating an SAP integration flow in IBM [Integration](#page-46-0) Bus 10.0" on page 35
- "Migrating an IBM [Integration](#page-50-0) Bus 10.0 integration node to an IBM App Connect Enterprise 12.0 [integration](#page-50-0) node" on page 39
- "Migrating an integration flow from an IBM [Integration](#page-51-0) Bus 10.0 integration node to an IBM App Connect Enterprise 12.0 [independent](#page-51-0) integration server" on page 40

# <span id="page-46-0"></span>*Creating an SAP integration flow in IBM Integration Bus 10.0*

# **Procedure**

- 1. In IBM Integration Bus 10.0, create an SAP outbound adapter to fetch BAPI\_BANK\_GETDETAILS.
	- a) In the IBM Integration Toolkit, click **File** > **New** > **Adapter connection**, then follow the instructions in the wizard.
	- b) For service discovery, select **RFC** and set a filter to find objects for BAPI\_BANK\_\*.

| Find and Discover Services<br>(i) The default number of objects to retrieve is 25. To retrieve more objects, select the filter<br>icon to change the default setting. |                         |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|
| Objects discovered by query:                                                                                                                                          | Objects to be imported: |
| नि<br>A D                                                                                                                                                             | 0                       |
| RFC (filtered)                                                                                                                                                        |                         |
| Adapter Connection                                                                                                                                                    | ಸ                       |
| Set the filter properties, then press OK to apply the filter.                                                                                                         |                         |
| Object attribute to use for discovery: Discover objects by name                                                                                                       |                         |
| Find objects with this pattern:<br>家                                                                                                                                  | BAPI BANK *             |
| Maximum number of objects to retrieve:   25                                                                                                                           |                         |

c) For the the BAPI\_BANK\_GETDETAIL configuration parameters , select the objects to import.

| Adapter Connection             |                                                                                                                                                                                       | 25 |
|--------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----|
|                                | Configuration Parameters for 'BAPI BANK GETDETAIL'                                                                                                                                    |    |
|                                | Set the configuration parameters, then press OK.                                                                                                                                      |    |
| are more understandable.       | Attribute names of discovered objects can either be generated from SAP field names or from SAP field descriptions, which                                                              |    |
|                                | Use SAP field names to generate attribute names of business objects.                                                                                                                  |    |
|                                | Use the original character case of SAP field names to generate business object attribute names                                                                                        |    |
| Process Date fields as String. |                                                                                                                                                                                       |    |
|                                | The selected object has optional RFC import, export, changing or table parameters. If selected, the optional parameters will<br>be generated as child objects of the selected object. |    |
| 10<br>1 V                      | O Optional parameters                                                                                                                                                                 |    |
|                                | Optional export parameters                                                                                                                                                            |    |
| 0                              | Confirmations                                                                                                                                                                         |    |
| 0                              | Bank Address Data                                                                                                                                                                     |    |

| Configure<br>the<br>objects. |  |
|------------------------------|--|
|                              |  |
|                              |  |
|                              |  |
|                              |  |

| Service Generation and Deployment Configuration |                                                                                                                                          |                 |
|-------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|-----------------|
|                                                 | Specify properties for generating the service and running it on Broker                                                                   |                 |
| Service Operations:                             |                                                                                                                                          |                 |
| the interface file, click Edit Operations.      | To modify the names, or add a description to the operations to be generated in                                                           | Edit Operations |
| Deployment properties                           |                                                                                                                                          |                 |
| at runtime:                                     | Specify the connection properties which will be used to connect to the Enterprise Information System                                     |                 |
| Connection Properties                           |                                                                                                                                          |                 |
|                                                 |                                                                                                                                          |                 |
| SAP system connection information               |                                                                                                                                          |                 |
| Use load balancing                              |                                                                                                                                          |                 |
|                                                 | To use load balancing, specify the load balancing properties in the Additional connection<br>configuration panel under the Advanced tab. |                 |
|                                                 | Host name: * * wmbsap.hursley.ibm.com                                                                                                    |                 |
| System number:                                  | 00                                                                                                                                       |                 |
| Client:                                         | 001                                                                                                                                      |                 |
| Language code:                                  | EN (English)                                                                                                                             |                 |
| Code page:                                      | 1100                                                                                                                                     |                 |
| User name:                                      | PREEGHOS                                                                                                                                 | Select          |

- 2. Create a simple SAP application to fetch BAPI BANK GETDETAILS.
- 3. Configure the integration node with SAP JCo libraries by using the **mqsichangeproperties** command.

mqsichangeproperties IIBNODE -c EISProviders -o SAP -n jarsURL -v C:\SAP\_JARS mqsichangeproperties IIBNODE -c EISProviders -o SAP -n nativeLibs -v C:\SAP\_JARS

You can verify that the properties are set up correctly by running the command: mqsireportproperties IIBNODE -c EISProviders -o SAP -r

![](_page_48_Picture_5.jpeg)

4. Deploy the resources to the integration server.

![](_page_49_Figure_1.jpeg)

5. Create a configurable service for the SAP adapters connection.

By using a configurable service, you can change the host name that is set in the adapter file without needing to redeploy the resources.

a) Use the SAPConnection configurable service to change connection details for an SAP adapter.

```
mqsicreateconfigurableservice IIBNODE -c SAPConnection -o
 SAP_BAPI_BANK_GETDETAILS_OUT.outadapter -n applicationServerHost,client -v
 wmbsap.hursley.ibm.com,001
```
b) To display all SAPConnection configurable services, use the **mqsireportproperties** command:

```
mqsireportproperties IIBNODE -c SAPConnection -o AllReportableEntityNames -r
```
![](_page_50_Picture_6.jpeg)

# <span id="page-50-0"></span>*Migrating an IBM Integration Bus 10.0 integration node to an IBM App Connect Enterprise 12.0 integration node*

#### **Procedure**

1. Back up the IBM Integration Bus 10.0 integration node by using the **mqsibackupbroker** command.

mqsibackupbroker IIBNODE -d C:\SAP\_JARS

2. Migrate the IBM Integration Bus 10.0 integration node and resources to IBM App Connect Enterprise 12.0 by using the **mqsiextractcomponents** command.

mqsiextractcomponents --source-integration-node IIBNODE --target-integration-node ACENODE - backup-file "C:\SAP\_JARS\IIBNODE\_190712\_083247"

This **mqsiextractcomponents** command creates a new integration node and integration server. If the integration node already exists, the **mqsiextractcomponents** command fails unless you

specify –delete-existing-node. In this case, the existing integration node is deleted and a new integration node is created with the same name.

All deployed resources are migrated under the /run directory of the created integration server. For example, on Windows: C:\ProgramData\IBM\MQSI\components\IntegrationNode\servers \IntegrationServer.

During migration, the IBM Integration Bus 10.0 configurable services are converted to policies in IBM App Connect Enterprise 12.0. You can find the policy project in the integration node work directory. If you do not specify a policy project name, policies are created in a policy project called DefaultPolicies. The policy file that is created has the same name as the adapter.

3. Start the IBM App Connect Enterprise 12.0 integration node by running the command mqsistart ACENODE.

The application and policy files are listed under the IBM App Connect Enterprise 12.0 node in the Toolkit. You can confirm the location of the migrated JAR files by running the **mqsireportproperties** command on the IBM App Connect Enterprise 12.0 node.

```
mqsireportproperties ACENODE -c EISProviders -o SAP -r
```
4. Test the integration flow by sending a message to fetch the record for BAPI BANK GETDETAILS.

The following example shows the expected output message.

![](_page_51_Figure_8.jpeg)

# <span id="page-51-0"></span>*Migrating an integration flow from an IBM Integration Bus 10.0 integration node to an IBM App Connect Enterprise 12.0 independent integration server*

# **Procedure**

1. Migrate an IBM Integration Bus 10.0 integration server to an IBM App Connect Enterprise 12.0 independent integration server by running the **mqsiextractcomponents** command.

```
mqsiextractcomponents --source-integration-node IIBNODE --source-integration-
server default --target-work-directory "C:\temp\ACESIS" --backup-file "C:\SAP_JARS
\IIBNODE_190712_083247.zip"
```
If the work directory already exists, the **mqsiextractcomponents** command fails unless you specify –clear-work-directory. In this case, the configuration and resources are written to the work directory, and overwrite any data that might be present in the directory.

2. Start the IBM App Connect Enterprise 12.0 integration server by running the **IntegrationServer** command.

IntegrationServer --name default --work-dir C:\temp\ACESIS

All deployed resources are migrated to the /run subfolder in the work directory of the independent integration server.

During migration, the values that are set by using the **mqsichangeproperties** command in IBM Integration Bus 10.0 are added to the server.conf.yaml file in the /overrides subfolder in the work directory of the IBM App Connect Enterprise 12.0 integration server.

Also during migration, the IBM Integration Bus 10.0 configurable services are converted to policies in IBM App Connect Enterprise 12.0. You can find the policy project in the /run subfolder of the work directory for the integration server. If you do not specify the policy project name, policies are created in a policy project called DefaultPolicies. The name of the policy file that is created is the same as the adapter.

The application and policy files are listed under the IBM App Connect Enterprise 12.0 integration server in the Toolkit.

# <span id="page-52-0"></span>**Performing pre-migration tasks**

Perform the prerequisite tasks for migration to IBM App Connect Enterprise 12.0.

# **Procedure**

Complete the following steps before you migrate your integration nodes or integration servers.

- Back up your resources by following the instructions in "Backing up resources before [migration"](#page-52-1) on [page](#page-52-1) 41.
- If your environment includes access to databases, create ODBC definitions for the databases and specify appropriate database drivers; see "Updating ODBC [definitions](#page-53-0) when you migrate to IBM App Connect [Enterprise](#page-53-0) 12.0" on page 42.
- Optional: If you plan to move your architecture to adopt containers, run the Transformation Advisor tool, as described in "Running the [Transformation](#page-55-0) Advisor tool" on page 44.

# **What to do next**

After you complete your pre-migration tasks, complete migration by following the instructions in ["Migrating](#page-68-0) to IBM App Connect Enterprise 12.0" on page 57.

# <span id="page-52-1"></span>**Backing up resources before migration**

Back up your resources before you start to migrate to IBM App Connect Enterprise 12.0.

# **Before you begin**

To plan your migration strategy, read ["Preparing](#page-30-1) for migration" on page 19.

### **Procedure**

Before you complete migration tasks, back up your current resources by completing the following steps.

1. Optional: If your message flows access user databases through an ODBC connection, back up the ODBC files that you use for these connections.

Take a copy of these files and store them safely in a different location.

- 2. Back up your Toolkit workspace and resources, such as message flow files, message set definition files, Java files, ESQL files, mapping files, XML Schema files, and BAR files.
	- Export all the projects from your current Toolkit.
	- Archive your workspace resources.

If you manage your workspace resources in a shared repository (for example, CVS), follow standard backup procedures for safeguarding versions. Create a version for storing Version 12.0 resources.

If you maintain your workspace resources on a local or shared disk, copy your workspace directory to a different location.

# <span id="page-53-0"></span>**Updating ODBC definitions when you migrate to IBM App Connect Enterprise 12.0**

Before you migrate an integration server or integration node, create ODBC definitions for databases and specify appropriate database drivers for IBM App Connect Enterprise 12.0.

# **About this task**

The database drivers that are supported by IBM App Connect Enterprise 12.0 might be at a later version than the drivers that are used by previous versions.

Follow the instructions that are provided for your operating system:

- "Updating ODBC [definitions](#page-53-1) on Windows systems" on page 42
- "Updating ODBC [definitions](#page-54-0) on Linux systems" on page 43

# <span id="page-53-1"></span>**Updating ODBC definitions on Windows systems**

# **Procedure**

- 1. To change the ODBC connection definitions, open the **ODBC Data Source Administrator** window, then open the **System DSN** page.
- 2. For each Oracle and Sybase database that is accessed by the integration node, compare the ODBC driver against the entries that are listed in the following table, where *n* is the level of the installed fix pack (if appropriate).

| DBMS   | IBM<br>App<br>Connect<br>Enterprise 12.0<br>ODBC<br>driver<br>name                                                      |  |
|--------|-------------------------------------------------------------------------------------------------------------------------|--|
| Sybase | IBM<br>App<br>Connect<br>Enterprise 12.0.1.n<br>-<br>DataDirect<br>Technologies<br>64-BIT<br>Sybase<br>Wire<br>Protocol |  |
| Oracle | IBM<br>App<br>Connect<br>Enterprise 12.0.1.n<br>-<br>DataDirect<br>Technologies<br>64-BIT<br>Oracle<br>Wire<br>Protocol |  |

If the ODBC driver does not match, associate the data source name with the new ODBC driver by completing the following steps.

a) Delete the data source by clicking **Remove**.

b) Re-create the data source with the new ODBC driver by clicking **Add**.

- 3. To change the XA resource manager definitions, complete the following steps.
	- a) Open the **Properties** window of the integration node queue manager by using the IBM MQ Services snap-in.
	- b) Open the **Resources** page.
	- c) For each Oracle and Sybase database that participates in a global unit of work that is coordinated by the integration node queue manager, change the contents of the **SwitchFile** field.

The following table specifies the entries that you must change for each database management system (DBMS). *install\_dir* represents the fully qualified path name of the directory in which you installed IBM App Connect Enterprise.

| DBMS   | Original<br>entry                     | New<br>entry          |
|--------|---------------------------------------|-----------------------|
| Oracle | install_dir\server\bin\ukor8dtc22.dll | WBIMB\bin\ukora95.dll |
|        | or                                    |                       |
|        | install_dir\server\bin\ukor8dtc23.dll |                       |
|        | or                                    |                       |
|        | install_dir\server\bin\ukora24.dll    |                       |
|        | or                                    |                       |
|        | install_dir\server\bin\ukora26.dll    |                       |
| Sybase | install_dir\server\bin\ukase22.dll    | WBIMB\bin\ukase95.dll |
|        | or                                    |                       |
|        | install_dir\server\bin\ukase23.dll    |                       |
|        | or                                    |                       |
|        | install_dir\server\bin\ukase24.dll    |                       |
|        | or                                    |                       |
|        | install_dir\server\bin\ukase26.dll    |                       |

d) For changes to the switch file configuration to take effect, restart the integration node queue manager.

# <span id="page-54-0"></span>**Updating ODBC definitions on Linux systems**

# **Procedure**

1. To change the ODBC connection definition, create an ODBC definitions file by following the instructions in ["Connecting](#page-200-0) to a database from Linux and UNIX systems by using the IBM Integration ODBC Database [Extender"](#page-200-0) on page 189.

Before you run the commands at the new service level, check that your ODBCINI environment variable points to the new file and not to the existing file. Check that the ODBCSYSINI environment variable is set to point to the directory that contains your odbcinst.ini file.

2. To change the XA resource manager definitions, edit the queue manager configuration file (qm.ini) of the queue manager that is associated with the integration node.

The qm.ini file is in the directory /var/mqm/qmgrs/*queue\_manager\_name*, where *queue\_manager\_name* is the name of the queue manager that is associated with the integration node.

In the *XAResourceManager* stanza for each Oracle and Sybase database that participates in a global unit of work that is coordinated by the integration node queue manager, change the entry for the switch file.

The following table specifies the entries that you must change for each operating system and database management system (DBMS).

| DBMS                              | Original<br>entry        | New<br>entry             |  |
|-----------------------------------|--------------------------|--------------------------|--|
| Oracle                            | SwitchFile=UKor8dtc22.so | SwitchFile=UKoradtc95.so |  |
|                                   | or                       |                          |  |
|                                   | SwitchFile=UKoradtc22.so |                          |  |
|                                   | or                       |                          |  |
|                                   | SwitchFile=UKor8dtc23.so |                          |  |
|                                   | or                       |                          |  |
|                                   | SwitchFile=UKoradtc23.so |                          |  |
|                                   | or                       |                          |  |
|                                   | SwitchFile=UKoradtc24.so |                          |  |
|                                   | or                       |                          |  |
|                                   | SwitchFile=UKoradtc26.so |                          |  |
| Sybase<br>(not<br>supported<br>on | SwitchFile=UKasedtc22.so | SwitchFile=UKasedtc95.so |  |
| Linux on Z)                       | or                       |                          |  |
|                                   | SwitchFile=UKasedtc23.so |                          |  |
|                                   | or                       |                          |  |
|                                   | SwitchFile=UKasedtc24.so |                          |  |
|                                   | or                       |                          |  |
|                                   | SwitchFile=UKasedtc26.so |                          |  |

3. For changes to the switch file configuration to take effect, restart the integration node queue manager.

# <span id="page-55-0"></span>**Running the Transformation Advisor tool**

If you plan to move your architecture to adopt containers, run the Transformation Advisor tool before you migrate to IBM App Connect Enterprise 12.0. Use the tool to collect data about what is deployed to your IBM Integration Bus 10.0 or IBM App Connect Enterprise 11.0 integration node, then analyze the collected data for potential issues.

# **About this task**

If you are planning to move to a containerized environment, the Transformation Advisor tool helps you to analyze your on-premises workloads for modernization. You can collect and assess data for a specific integration server in an integration node backup in App Connect Enterprise by using the **TADataCollector** command. You can also upload the results that are produced by the Transformation Advisor tool to IBM Cloud® Transformation Advisor. For more information, see IBM Cloud [Transformation](https://www.ibm.com/docs/en/cta) [Advisor.](https://www.ibm.com/docs/en/cta)

To collect and analyze data about your IBM Integration Bus 10.0 or IBM App Connect Enterprise 11.0 integration node, complete the following steps.

1. Back up the resources that you want to migrate by using one of the following methods.

• Create a backup file of your IBM Integration Bus 10.0 or IBM App Connect Enterprise 11.0 integration node by running the **mqsibackupbroker** command:

**mqsibackupbroker** node10 -d C:\temp -a node10.zip

• Add the resources that you want to migrate to a deployable BAR file by running the **mqsipackagebar** command:

```
mqsipackagebar -w C:\Workspace -a myapp.bar -c -i -k Application1 -y Shlib1 -v tracefile
```
- 2. Optional: In IBM App Connect Enterprise 12.0, create an output directory to write the logs from the **TADataCollector** command, and set the value of the environment variable *TADataCollectorDirectory* to the name of the output directory. If you do not create an output directory, the logs are written to a temporary folder in the home directory of the user who runs the command.
	- a) Create an output directory by running the command mkdir C:\TADemo.
	- b) Set the environment variable *TADataCollectorDirectory* to the path of the output directory by running the command set TADataCollectorDirectory=C:\TADemo.
- 3. In IBM App Connect Enterprise 12.0, run the **TADataCollector** command with one of the following options:
	- To collect data, run the command:

**TADataCollector** ace collect C:\temp\node10.zip

• To collect and assess data, run the command:

**TADataCollector** ace assess C:\temp\node10.zip

• To generate reports on data that is collected and assessed by the previous two options, run the command:

**TADataCollector** ace report

• To collect and assess data, and generate reports, run the command:

**TADataCollector** ace run C:\temp\node10.zip

For more information about the **TADataCollector** command, see command.

When you run the **TADataCollector** command, output is written to an output directory. If you created the output directory and set the *TADataCollectorDirectory* environment variable, the output is written to that directory. Otherwise, the output is written to a temporary folder in the home directory of the user who runs the command. For example, C:\Users\*username*\AppData\Local\Temp \TADataCollector.

The following subdirectories are created in the output directory:

- logs: This folder contains the log *ta\_util.log* that you can use to check for errors in the process.
- output: This folder contains a file environment.json, which shows the details of the environment where the integration node was created. The folder also contains a subfolder for each integration server (for example, node10/server10), which contains a .json file. The .json file contains details of what is deployed to the integration server. It also contains configuration details that were generated when you ran the **TADataCollector** command.

4. Review the contents of the output folder in the output directory.

If you ran the **TADataCollector** command with the run parameter, a static HTML report is produced; for example, C:\TADemo\output\node10\recommendations.html. The report lists any issues that are found for each integration server under the integration node.

To view more detailed information about the issues, follow the links in the summary table or scroll down the page. Each issue has an *Overall Complexity Score* that denotes the type of action that is needed:

- Simple: An administrative change is needed.
- Moderate: A development change is needed.
- Complex: A difficult development task is involved or an alternative strategy is needed.

The Transformation Advisor tool also provides a severity classification for each issue it uncovers:

- Green (info): No immediate action is necessary, but you might want to be aware.
- Yellow (warning): Immediate action is probably needed or advised before you proceed.
- Red (error): You must take remedial action before you can proceed.

The following example shows a complex issue with a severity classification of red that was identified when the tool was run against the IBM Integration Bus 10.0 integration node, *node10* with one integration server, *server10*.

| Table<br>1.<br>Recommendation<br>report<br>for<br>assessment:<br>node10 |                                |        |                           |
|-------------------------------------------------------------------------|--------------------------------|--------|---------------------------|
| Assessment<br>unit                                                      | Overall<br>complexity<br>score | Issues | Total<br>effort<br>(days) |
| server10                                                                | COMPLEX                        | 1      | 10                        |

| Table<br>2.<br>Recommendation<br>report<br>for<br>assessment<br>unit:<br>server10 |                    |         |          |          |
|-----------------------------------------------------------------------------------|--------------------|---------|----------|----------|
| Product<br>name                                                                   | Product<br>version | Runtime | Platform | Location |
| ACE                                                                               | 11.0               | ACE     | Docker   | Private  |

*Table 3. Overall complexity score: COMPLEX*

| RED     | Yellow  | Green   |
|---------|---------|---------|
| issues: | issues: | issues: |
| 1       | 0       | 0       |

*Table 4. Issues with a COMPLEX complexity rating can be resolved by making significant development changes or by choosing an alternative technology:*

| ID    | Title                                                                                | Cost | Severity | Solution                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
|-------|--------------------------------------------------------------------------------------|------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| IIB01 | Consider<br>a<br>different<br>transformation<br>mechanism in<br>place<br>of<br>.NET. | 10   | RED      | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>a.NETInput or .NETCompute<br>message<br>flow<br>node.<br>While IBM<br>App<br>Connect<br>Enterprise 12.0<br>software<br>continues<br>to<br>support<br>.NET,<br>it<br>does<br>not<br>support<br>running<br>the<br>.NET<br>CLR<br>during<br>deployment<br>to<br>Linux<br>Docker<br>containers<br>on<br>App<br>Connect<br>Enterprise<br>Certified<br>Containers.<br>Other<br>message<br>flow<br>nodes<br>are<br>available<br>for<br>transformation<br>such<br>as<br>Compute, JavaCompute,<br>and Mapping<br>nodes. |

For more information about the rules that apply to the Transformation Advisor tool, see ["Rules](#page-58-0) for the [Transformation](#page-58-0) Advisor tool" on page 47.

5. Complete any actions that are advised by the report, then run the Transformation Advisor tool again to confirm that all issues are resolved.

# <span id="page-58-0"></span>**Rules for the Transformation Advisor tool**

When you use the Transformation Advisor tool to analyze your deployed resources, different rules apply depending on whether you back up your resources to a backup file or a BAR file.

If you plan to move your architecture to adopt containers, you can run the Transformation Advisor tool to collect data about what is deployed to your IBM Integration Bus 10.0 or IBM App Connect Enterprise 11.0 integration node. You can then analyze the collected data for potential issues before you migrate. For more information, see "Running the [Transformation](#page-55-0) Advisor tool" on page 44.

The following table shows the rules that apply to the Transformation Advisor tool and whether they apply to a backup file, a BAR file, or both.

| Table<br>5.<br>Rules<br>for<br>the<br>Transformation<br>Advisor<br>tool: |                                                                                              |                                              |                                           |                                                                                                                                                                                                                                                                                                                                                                                                                    |  |
|--------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|----------------------------------------------|-------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| ID                                                                       | Title                                                                                        | Can<br>be<br>found<br>in a<br>backup<br>file | Can<br>be<br>found<br>in a<br>BAR<br>file | Solution                                                                                                                                                                                                                                                                                                                                                                                                           |  |
|                                                                          | IIB01Consider<br>a<br>different<br>transformation<br>mechanism<br>in<br>place<br>of<br>.NET. |                                              | True                                      | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>a<br>.NETInput or .NETCompute<br>message<br>flow<br>node.                                                                                                                                                                                                                                                                                            |  |
|                                                                          |                                                                                              |                                              |                                           | While IBM<br>App<br>Connect<br>Enterprise 12.0<br>software<br>continues<br>to<br>support<br>.NET,<br>it<br>does<br>not<br>support<br>running<br>the<br>.NET<br>CLR<br>when<br>it<br>is<br>deployed<br>to<br>Linux<br>Docker<br>containers<br>on<br>App<br>Connect<br>Enterprise<br>Certified<br>Containers.                                                                                                        |  |
|                                                                          |                                                                                              |                                              |                                           | Other<br>message<br>flow<br>nodes<br>are<br>available<br>for<br>transformation<br>such<br>as<br>Compute,<br>JavaCompute, and Mapping<br>nodes.                                                                                                                                                                                                                                                                     |  |
|                                                                          | IIB02Consider<br>a<br>different<br>transformation<br>mechanism<br>in<br>place<br>of<br>PHP.  | True                                         | True                                      | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>a<br>PHPCompute<br>message<br>flow<br>node.<br>The PHPCompute<br>node<br>was<br>deprecated<br>in IBM<br>Integration<br>Bus 10.0 and it<br>was<br>removed<br>from<br>IBM App Connect<br>Enterprise 11.0.<br>Other<br>message<br>flow<br>nodes<br>are<br>available<br>for<br>transformation,<br>such as Compute, JavaCompute, and<br>Mapping<br>nodes. |  |

|    | Table<br>5.<br>Rules<br>for<br>the<br>Transformation<br>Advisor<br>tool:<br>(continued)                                         |                                              |                                           |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |  |  |
|----|---------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------|-------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|--|
| ID | Title                                                                                                                           | Can<br>be<br>found<br>in a<br>backup<br>file | Can<br>be<br>found<br>in a<br>BAR<br>file | Solution                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |  |  |
|    | IIB03Consider<br>an<br>alternative<br>mechanism<br>to<br>SCA<br>to<br>communicate<br>with<br>WebSphere<br>Process<br>Server.    | True                                         | True                                      | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>an<br>SCA<br>message<br>flow<br>node<br>(SCAInput, SCAReply,<br>SCARequest, SCAAsyncRequest,<br>SCAAsyncResponse). IBM App Connect<br>Enterprise 12.0<br>does<br>not<br>support<br>the<br>SCA<br>message<br>flow<br>nodes<br>that<br>were<br>available<br>in<br>IBM<br>Integration<br>Bus<br>10.0.<br>HTTP,<br>IBM MQ,<br>or<br>JMS<br>transport<br>options<br>are<br>available<br>for<br>communication<br>between<br>message<br>flows<br>and<br>SCA<br>components<br>in<br>WebSphere<br>Process<br>Server.                                                                                                             |  |  |
|    | IIB04Consider<br>a<br>different<br>mechanism<br>to<br>run<br>IBM<br>Operational<br>Decision<br>Management<br>Business<br>Rules. | True                                         | True                                      | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>a<br>DecisionService<br>message<br>flow<br>node.<br>App<br>Connect<br>Enterprise v11.0.0.8 and<br>later<br>provides<br>a<br>replacement<br>message<br>flow<br>node,<br>the<br>ODMRules<br>node.<br>The<br>purpose<br>of<br>this<br>node<br>is<br>to<br>run<br>ODM<br>rules<br>in<br>the<br>integration<br>server.<br>Alternatively,<br>you<br>can<br>use<br>the<br>ODM<br>SOAP<br>or<br>REST<br>API<br>to<br>run<br>business<br>rules<br>in<br>the<br>ODM<br>engine.                                                                                                                                                    |  |  |
|    | IIB05Consider<br>a<br>different<br>protocol<br>instead<br>of<br>relying<br>on<br>local<br>file<br>integration.                  | True                                         | True                                      | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>a<br>FileInput<br>message<br>flow<br>node<br>that<br>relies<br>on<br>local<br>file<br>interaction,<br>and<br>is<br>not<br>configured<br>to<br>use<br>FTP.<br>Although<br>IBM<br>App<br>Connect<br>Enterprise 12.0<br>continues<br>to<br>support<br>local<br>files<br>with<br>the<br>FileInput<br>node,<br>if<br>you<br>want<br>to<br>use<br>a<br>container<br>based<br>architecture,<br>this<br>choice<br>has<br>architectural<br>drawbacks.<br>Consider<br>changing<br>your<br>configuration<br>to<br>use<br>FTP<br>or<br>a<br>more<br>suitable<br>messaging-based<br>transport.                                       |  |  |
|    | IIB06Consider<br>your<br>use<br>of<br>WebSphere<br>Service<br>Registry<br>and<br>Repository.                                    | True                                         | True                                      | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>a<br>RegistryLookup or<br>EndpointLookup<br>message<br>flow<br>node,<br>which<br>communicates<br>with<br>WebSphere<br>Service<br>Registry<br>and<br>Repository.<br>Releases<br>before<br>App<br>Connect<br>Enterprise<br>11.0.0.7<br>do<br>not<br>support<br>these<br>message<br>flow<br>nodes.<br>If<br>you<br>have<br>an<br>urgent<br>need,<br>or<br>a<br>simple<br>use<br>case,<br>you<br>can<br>use<br>the<br>SOAP<br>nodes<br>to<br>communicate<br>with WebSphere<br>Service<br>Registry<br>and<br>Repository.<br>Alternatively,<br>contact<br>IBM<br>to<br>learn<br>more<br>about<br>plans<br>in<br>this<br>area. |  |  |

| Table<br>5.<br>Rules<br>for<br>the<br>Transformation<br>Advisor<br>tool:<br>(continued) |                                                                                                                                                                                  |                                              |                                           |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |  |
|-----------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------|-------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| ID                                                                                      | Title                                                                                                                                                                            | Can<br>be<br>found<br>in a<br>backup<br>file | Can<br>be<br>found<br>in a<br>BAR<br>file | Solution                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |  |
|                                                                                         | IIB07A Publication<br>message<br>flow<br>node<br>was<br>found.<br>You<br>might<br>want<br>to<br>consider<br>altering<br>your<br>IBM MQ<br>topology.                              | True                                         | True                                      | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>a<br>Publication<br>message<br>flow<br>node.<br>In IBM<br>Integration<br>Bus 10.0 and in<br>versions<br>of<br>IBM<br>App<br>Connect<br>Enterprise<br>11.0<br>before<br>Fix<br>Pack<br>6,<br>this<br>message<br>flow<br>node<br>requires<br>a<br>local<br>server<br>binding<br>connection<br>to<br>an<br>IBM MQ queue<br>manager.<br>IBM<br>App<br>Connect<br>Enterprise<br>11.0<br>Fix<br>Pack<br>6<br>and<br>later<br>supports<br>the<br>Publication<br>node<br>by<br>using<br>a<br>remote<br>client<br>connection<br>to<br>an<br>IBM MQ queue<br>manager.<br>Consider<br>altering<br>your<br>IBM<br>MQ<br>topology<br>as<br>part<br>of<br>your<br>move<br>to<br>a<br>container-based<br>architecture. |  |
|                                                                                         | IIB08A Sequence or Resequence<br>message<br>flow<br>node<br>was<br>found.<br>Consider<br>altering<br>your<br>IBM MQ<br>topology.                                                 | True                                         | True                                      | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>a<br>Sequence or Resequence<br>message<br>flow<br>node.<br>In<br>versions<br>of<br>IBM App<br>Connect<br>Enterprise 11.0<br>before<br>Fix<br>Pack<br>7,<br>this<br>message<br>flow<br>node<br>requires<br>a<br>local<br>server<br>binding<br>connection<br>to<br>an IBM MQ<br>queue<br>manager.<br>Consider<br>altering<br>your<br>IBM MQ<br>topology<br>as<br>part<br>of<br>your<br>move<br>to<br>a<br>container-based<br>architecture.                                                                                                                                                                                                                                                                |  |
|                                                                                         | IIB09A Collector<br>message<br>flow<br>node<br>was<br>found.<br>Consider<br>altering<br>your<br>IBM MQ<br>topology.                                                              | True                                         | True                                      | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>a<br>Collector<br>message<br>flow<br>node.<br>In<br>versions<br>of<br>IBM<br>App<br>Connect<br>Enterprise<br>11.0<br>before<br>Fix<br>Pack<br>7,<br>this<br>message<br>flow<br>node<br>requires<br>a<br>local<br>server<br>binding<br>connection<br>to<br>an<br>IBM MQ queue<br>manager.<br>Consider<br>altering<br>your<br>IBM<br>MQ<br>topology<br>as<br>part<br>of<br>your<br>move<br>to<br>a<br>container-based<br>architecture.                                                                                                                                                                                                                                                                    |  |
|                                                                                         | IIB10A TimeoutControl or TimeoutNotification<br>message<br>flow<br>node<br>was<br>found.<br>You<br>might<br>want<br>to<br>consider<br>altering<br>your<br>IBM<br>MQ<br>topology. | True                                         | True                                      | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>a<br>TimeoutControl or<br>TimeoutNotification<br>message<br>flow<br>node.<br>In<br>versions<br>of<br>IBM App Connect<br>Enterprise 11.0<br>before<br>Fix<br>Pack<br>7,<br>these<br>message<br>flow<br>nodes<br>require<br>a<br>local<br>server<br>binding<br>connection<br>to<br>an<br>IBM MQ<br>Queue<br>Manager.<br>Consider<br>altering<br>your<br>IBM MQ<br>topology<br>as<br>part<br>of<br>your<br>move<br>to<br>a<br>container-based<br>architecture.                                                                                                                                                                                                                                             |  |

|    | Table<br>5.<br>Rules<br>for<br>the<br>Transformation<br>Advisor<br>tool:<br>(continued)                                                                                                                                                                                                 |                                              |                                           |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |  |  |
|----|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------|-------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|--|
| ID | Title                                                                                                                                                                                                                                                                                   | Can<br>be<br>found<br>in a<br>backup<br>file | Can<br>be<br>found<br>in a<br>BAR<br>file | Solution                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |  |  |
|    | IIB11An AggregateControl,<br>AggregateRequest, or AggregateReply<br>message<br>flow<br>node<br>was<br>found.<br>You<br>might<br>want<br>to<br>consider<br>altering<br>your<br>IBM<br>MQ<br>topology.                                                                                    | True                                         | True                                      | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>an<br>AggregateControl,<br>AggregateRequest, or AggregateReply<br>message<br>flow<br>node.<br>In<br>versions<br>of<br>IBM<br>App<br>Connect<br>Enterprise 11.0<br>before<br>Fix<br>Pack<br>7,<br>these<br>message<br>flow<br>nodes<br>require<br>a<br>local<br>server<br>binding<br>connection<br>to<br>an<br>IBM MQ<br>queue<br>manager.<br>Consider<br>altering<br>your<br>IBM MQ<br>topology<br>as<br>part<br>of<br>your<br>move<br>to<br>a<br>container-based<br>architecture.<br>In<br>IBM App Connect<br>Enterprise 12.0<br>the<br>Group<br>nodes<br>are<br>suitable<br>for<br>similar<br>aggregation<br>use<br>cases<br>but<br>they<br>use<br>in-memory<br>queuing<br>and<br>have<br>no<br>IBM MQ<br>dependency. |  |  |
|    | IIB12A KafkaConsumer or KafkaProducer<br>message<br>flow<br>node<br>was<br>found.<br>You<br>might<br>want<br>to<br>consider<br>changing<br>the<br>version<br>of<br>your<br>Kafka<br>broker.                                                                                             | True                                         | True                                      | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>a<br>KafkaConsumer or KafkaProducer<br>message<br>flow<br>node.<br>In<br>App Connect<br>Enterprise v11.0.0.4 (and earlier fix<br>packs),<br>the<br>product<br>uses<br>a<br>Kafka<br>client<br>at<br>version<br>0.10.0.1.<br>In<br>App Connect<br>Enterprise<br>v11.0.0.5<br>(and<br>later<br>fix<br>packs),<br>the<br>product<br>uses<br>a<br>Kafka<br>client<br>at<br>version<br>2.20.<br>You<br>might<br>want<br>to<br>change<br>to<br>a<br>different<br>client<br>version<br>when<br>you<br>consider<br>the<br>compatibility<br>of<br>your<br>Kafka<br>broker.                                                                                                                                                       |  |  |
|    | IIB13A JDEdwardsInput, JDEdwardsRequest,<br>PeopleSoftInput, PeopleSoftRequest,<br>SiebelInput, or SiebelRequest<br>message<br>flow<br>node<br>was<br>found.<br>You<br>might<br>want<br>to<br>consider<br>the<br>version<br>of<br>your<br>App<br>Connect<br>Enterprise<br>installation. | True                                         | True                                      | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>a<br>JDEdwardsInput,<br>JDEdwardsRequest, PeopleSoftInput,<br>PeopleSoftRequest, SiebelInput,<br>or SiebelRequest<br>message<br>flow<br>node.<br>These<br>message<br>flow<br>nodes<br>are<br>also<br>supported<br>in<br>IBM App<br>Connect<br>Enterprise 12.0.<br>If<br>you<br>used<br>configurable<br>service<br>definitions<br>with<br>these<br>message<br>flow<br>nodes<br>in<br>IBM<br>Integration<br>Bus 10.0,<br>you<br>might<br>want<br>to<br>consider<br>the<br>introduction<br>of<br>JDEdwards,<br>PeopleSoft,<br>and<br>Siebel<br>policy<br>types<br>in<br>IBM<br>App<br>Connect<br>Enterprise 12.0.                                                                                                          |  |  |

|        | Table<br>5.<br>Rules<br>for<br>the<br>Transformation<br>Advisor<br>tool:<br>(continued)                                                                                                                                                      |                                              |                                           |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |  |  |
|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------|-------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|--|
| ID     | Title                                                                                                                                                                                                                                        | Can<br>be<br>found<br>in a<br>backup<br>file | Can<br>be<br>found<br>in a<br>BAR<br>file | Solution                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |  |  |
|        | IIB14An SAPInput or SAPRequest<br>message<br>flow<br>node<br>was<br>found.<br>You<br>might<br>want<br>to<br>consider<br>changing<br>the<br>configuration<br>of<br>your<br>App<br>Connect<br>Enterprise<br>installation.                      | True                                         | True                                      | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>an<br>SAPInput or SAPRequest<br>message<br>flow<br>node.<br>These<br>message<br>flow<br>nodes<br>are<br>also<br>supported<br>in<br>IBM App Connect<br>Enterprise 12.0, but IBM<br>Integration<br>Bus<br>configurable<br>services<br>are<br>replaced<br>with<br>policies.<br>When<br>you<br>move<br>to<br>a<br>container-based<br>architecture,<br>consider<br>how<br>to<br>make<br>the<br>SAP<br>JCo<br>libraries<br>available<br>to<br>your<br>containers<br>and<br>the<br>settings<br>in<br>server.conf.yaml. |  |  |
| IIB15A | deprecated<br>graphical<br>mapping<br>message<br>flow<br>node<br>was<br>found.<br>Convert<br>this<br>node<br>to<br>the<br>newer<br>Mapping<br>node.                                                                                          | True                                         | True                                      | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>the<br>old<br>graphical<br>mapping<br>message<br>flow<br>node.<br>This<br>type<br>of<br>message<br>flow<br>node<br>is<br>no<br>longer<br>supported.<br>You<br>must<br>convert<br>message<br>maps<br>to<br>graphical<br>data<br>maps.<br>The<br>Toolkit<br>provides<br>a<br>conversion<br>tool<br>for<br>this<br>purpose.                                                                                                                                                                                        |  |  |
| IIB16A | TCPIPServer<br>message<br>flow<br>node<br>was<br>found.<br>Consider<br>altering<br>the<br>configuration<br>of<br>your<br>containers<br>to<br>open<br>the<br>TCPIP<br>port.                                                                   | True                                         | True                                      | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>a<br>TCPIPServer<br>message<br>flow<br>node.<br>If<br>you<br>intend<br>to<br>use<br>a<br>non-default<br>TCPIP<br>port<br>in<br>your<br>containers,<br>consider<br>changing<br>your<br>values.yaml<br>file.                                                                                                                                                                                                                                                                                                      |  |  |
|        | IIB17A LoopBackRequest<br>message<br>flow<br>node<br>was<br>found.<br>Consider<br>altering<br>the<br>configuration<br>of<br>your<br>containers<br>to<br>support<br>this<br>node.                                                             | True                                         | True                                      | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>a<br>LoopBackRequest<br>message<br>flow<br>node.<br>Your<br>IBM<br>App<br>Connect<br>Enterprise<br>12.0<br>installation<br>provides<br>Node<br>Package<br>Manager<br>(NPM)<br>to<br>configure<br>the<br>Java™ script<br>Loopback<br>modules<br>to<br>support<br>this<br>node.<br>When<br>you<br>move<br>to<br>a<br>container-based<br>architecture,<br>consider<br>your<br>build<br>pipeline<br>and<br>its<br>abilities<br>to<br>configure<br>these<br>supporting<br>files<br>in<br>your<br>container.          |  |  |
| IIB18A | WebSphere<br>Transformation<br>Extender<br>or<br>IBM<br>Transformation<br>Extender<br>message<br>flow<br>node<br>was<br>found.<br>Consider<br>changing<br>the<br>configuration<br>of<br>your<br>containers<br>to<br>support<br>this<br>node. | True                                         | True                                      | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>a<br>WebSphere<br>Transformation<br>Extender<br>or<br>IBM<br>Transformation<br>Extender<br>message<br>flow<br>node.<br>IBM App<br>Connect<br>Enterprise 11.0<br>Fix<br>Pack<br>4<br>(and<br>later)<br>supports<br>the<br>use<br>of<br>this<br>type<br>of<br>message<br>flow<br>node,<br>which<br>is<br>used<br>with<br>IBM<br>Transformation<br>Extender<br>v10.<br>When<br>you<br>move<br>to<br>a<br>container<br>based<br>architecture,<br>consider<br>this<br>version<br>information.                        |  |  |

|        | Table<br>5.<br>Rules<br>for<br>the<br>Transformation<br>Advisor<br>tool:<br>(continued)                                                                                                                                                                                                                      |                                              |                                           |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |  |
|--------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------|-------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| ID     | Title                                                                                                                                                                                                                                                                                                        | Can<br>be<br>found<br>in a<br>backup<br>file | Can<br>be<br>found<br>in a<br>BAR<br>file | Solution                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |  |
|        | IIB19An MQInput, MQOutput, or MQGet<br>message<br>flow<br>node<br>that<br>uses<br>server<br>bindings<br>to<br>a<br>queue<br>manager<br>was<br>found.<br>You<br>might<br>want<br>to<br>consider<br>changing<br>the<br>node<br>to<br>use<br>IBM MQ Client bindings<br>when<br>you<br>move<br>to<br>containers. | True                                         | True                                      | You<br>might<br>want<br>to<br>consider<br>changing<br>to<br>use<br>IBM MQ client bindings when<br>you<br>move<br>to<br>containers<br>so<br>that<br>you<br>can<br>use<br>smaller<br>containers.<br>Independently<br>scaling<br>the<br>integration<br>servers<br>in<br>your<br>architecture<br>from<br>your<br>queue<br>managers<br>is<br>easier<br>to<br>achieve<br>if<br>you<br>use<br>client<br>bindings<br>rather<br>than<br>server<br>bindings.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |  |
| IIB20A | Healthcare<br>Pack<br>artifact<br>is<br>deployed<br>to<br>this<br>server.                                                                                                                                                                                                                                    | True                                         | True                                      | A<br>Healthcare<br>Pack<br>artifact<br>is<br>deployed<br>to<br>this<br>server.<br>The<br>IBM<br>Integration<br>Bus<br>Healthcare<br>Pack<br>is<br>not<br>supported<br>in IBM<br>App<br>Connect<br>Enterprise 12.0.<br>In App<br>Connect<br>Enterprise v11.0.0.8<br>(and<br>later),<br>support<br>is<br>provided<br>for<br>applications<br>in<br>healthcare<br>environments<br>through<br>IBM<br>App<br>Connect<br>for<br>Healthcare<br>v5.0.0.0.<br>Consider<br>upgrading<br>to<br>App<br>Connect<br>Enterprise<br>v11.0.0.8<br>or<br>later<br>and<br>investigate<br>the<br>features<br>that<br>are<br>provided<br>by<br>App<br>Connect<br>for<br>Healthcare<br>V5.0.0.0.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |  |
| IIB21A | top-level<br>message<br>flow<br>was<br>found<br>that<br>originates<br>in<br>an<br>integration<br>project.<br>These<br>artifacts<br>must<br>be<br>moved<br>to<br>the<br>default<br>application<br>in<br>IBM App Connect<br>Enterprise 12.0.                                                                   | True                                         | True                                      | A<br>top-level<br>message<br>flow<br>was<br>found<br>that<br>originates<br>in<br>an<br>integration<br>project.<br>When<br>top-level<br>resources<br>are<br>migrated<br>by<br>using<br>the<br>mqsiextractcomponents<br>command,<br>they<br>are<br>moved<br>to<br>the<br>default<br>application<br>in<br>IBM App Connect<br>Enterprise 12.0.<br>Ensure<br>that<br>you<br>consider<br>the<br>groupings<br>that<br>you<br>require<br>for<br>all<br>top-level<br>resources.<br>The<br>groupings<br>are<br>likely<br>to<br>involve<br>the<br>adoption<br>of<br>application<br>projects<br>instead<br>of<br>integration<br>projects.<br>Applications<br>and<br>libraries<br>(which<br>were<br>first<br>introduced<br>in<br>WebSphere<br>Message<br>Broker<br>Version<br>8.0)<br>provide<br>a<br>more<br>efficient<br>way<br>to<br>isolate<br>and<br>group<br>message<br>flows<br>and<br>their<br>associated<br>artifacts.<br>While<br>BAR files that<br>contain<br>top-level<br>message<br>flows<br>can<br>still<br>be<br>deployed<br>to<br>IBM App Connect<br>Enterprise 12.0,<br>these<br>artifacts<br>replace<br>previously<br>deployed<br>default<br>application<br>content<br>on<br>each<br>deployment.<br>Consider<br>the<br>groupings<br>of<br>message<br>flows<br>in<br>light<br>of<br>this<br>change<br>in<br>iterative<br>deployment<br>behavior. |  |

|        | Table<br>5.<br>Rules<br>for<br>the<br>Transformation<br>Advisor<br>tool:<br>(continued)                                                                                                                                      |                                              |                                           |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |  |  |
|--------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------|-------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|--|
| ID     | Title                                                                                                                                                                                                                        | Can<br>be<br>found<br>in a<br>backup<br>file | Can<br>be<br>found<br>in a<br>BAR<br>file | Solution                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |  |  |
| IIB22A | top-level<br>resource<br>was<br>found<br>that<br>originates<br>in<br>an<br>integration<br>project.<br>These<br>artifacts<br>are<br>moved<br>to<br>the<br>default<br>application<br>in<br>IBM App Connect<br>Enterprise 12.0. | True                                         | True                                      | A<br>top-level<br>resource<br>was<br>found.<br>Top<br>level<br>resources<br>are<br>moved<br>to<br>the<br>default<br>application<br>when<br>they<br>are<br>migrated<br>to<br>IBM<br>App<br>Connect<br>Enterprise 12.0<br>by<br>using the mqsiextractcomponents<br>command.<br>When<br>you<br>migrate<br>to<br>IBM<br>App<br>Connect<br>Enterprise 12.0,<br>consider<br>your<br>groupings<br>for<br>all<br>top<br>level<br>resources.<br>The<br>top-level<br>resource<br>that<br>this<br>rule<br>detected<br>is<br>likely<br>to<br>be<br>a<br>dependency<br>of<br>a<br>top-level<br>message<br>flow.<br>Consider<br>which<br>message<br>flows<br>depend<br>on<br>this<br>resource.<br>Group<br>the<br>resource<br>so<br>that<br>it<br>continues<br>to<br>be<br>available<br>to<br>the<br>message<br>flow<br>when<br>the<br>flow<br>is<br>moved<br>from<br>its<br>integration<br>project<br>to<br>an<br>application<br>project.<br>You<br>can<br>look<br>for<br>instances<br>of<br>rule<br>IIB21,<br>which<br>detects<br>top-level<br>message<br>flows<br>that<br>might<br>have<br>a<br>dependency<br>on<br>the<br>top-level<br>resource<br>that<br>is<br>highlighted<br>by<br>this<br>rule. |  |  |
|        | IIB23A SOAPInput or HTTPInput<br>message<br>flow<br>node<br>was<br>found<br>that<br>is<br>using<br>the<br>integration<br>node-wide<br>listener.                                                                              | True                                         | False                                     | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>a<br>SOAPInput or HTTPInput<br>message<br>flow<br>node<br>that<br>is<br>using<br>the<br>integration<br>node-wide<br>listener.<br>When<br>you<br>run<br>App<br>Connect<br>Enterprise<br>in<br>a<br>container<br>architecture,<br>you<br>do<br>not<br>use<br>an<br>integration<br>node<br>or<br>the<br>integration<br>node-wide<br>listener.<br>Instead,<br>you<br>use<br>an<br>independent<br>integration<br>server<br>with<br>its<br>own<br>embedded<br>HTTP<br>listener.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |  |  |
|        | IIB24Configuration<br>indicates<br>the<br>use<br>of<br>the<br>Record<br>and<br>Replay<br>feature.                                                                                                                            | True                                         | False                                     | Record<br>and<br>Replay<br>is<br>available<br>in<br>IBM<br>App<br>Connect<br>Enterprise 12.0.<br>While<br>you<br>can<br>run<br>this<br>capability<br>in<br>a<br>container<br>based<br>architecture,<br>it<br>depends<br>on<br>a<br>relational<br>database<br>and<br>IBM MQ<br>publications.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |  |  |
|        | IIB25A SOAPInput or HTTPInput<br>message<br>flow<br>node<br>that<br>uses<br>HTTPS<br>was<br>found.                                                                                                                           | True                                         | True                                      | The<br>message<br>flow<br>contains<br>an<br>instance<br>of<br>a<br>SOAPInput or HTTPInput<br>message<br>flow<br>node<br>that<br>is<br>using<br>HTTPS.<br>IBM App<br>Connect<br>Enterprise 12.0 uses TLSv1.2,<br>and<br>can<br>also<br>use<br>TLSv1.3<br>for<br>inbound<br>HTTPS<br>communications.<br>Ensure<br>that<br>TLSv1.2,<br>or<br>TLSv1.3,<br>are<br>acceptable<br>to<br>your<br>Business<br>Partner<br>applications.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |  |  |

| Table<br>5.<br>Rules<br>for<br>the<br>Transformation<br>Advisor<br>tool:<br>(continued) |                                                                                                                  |                                              |                                           |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|-----------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|----------------------------------------------|-------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ID                                                                                      | Title                                                                                                            | Can<br>be<br>found<br>in a<br>backup<br>file | Can<br>be<br>found<br>in a<br>BAR<br>file | Solution                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| IIB26A                                                                                  | globally<br>coordinated<br>message<br>flow<br>was<br>found.                                                      | True                                         | True                                      | A<br>globally<br>coordinated<br>message<br>flow<br>was<br>detected.<br>When<br>you<br>adopt<br>a<br>container-based<br>architecture,<br>you<br>are<br>unlikely<br>to<br>want<br>to<br>use<br>globally<br>coordinated<br>message<br>flows<br>in<br>your<br>containers.<br>You<br>might<br>want<br>to<br>reconsider<br>your<br>architecture<br>to<br>avoid<br>global<br>coordination,<br>or<br>to<br>enable<br>these<br>flows<br>to<br>keep<br>running<br>outside<br>containers. |
|                                                                                         | IIB27Configuration<br>indicates<br>the<br>use<br>of<br>the<br>embedded<br>global<br>cache<br>feature.            | True                                         | False                                     | The<br>embedded<br>global<br>cache<br>feature<br>is<br>available<br>in<br>IBM<br>App<br>Connect<br>Enterprise<br>12.0.<br>It<br>is<br>not<br>advisable<br>to<br>use<br>this<br>capability<br>to<br>share<br>information<br>between<br>integration<br>servers<br>in<br>a<br>container<br>based<br>architecture.<br>If<br>you<br>do<br>use<br>this<br>capability,<br>consider<br>the<br>placement<br>and<br>persistence<br>of<br>your<br>catalog<br>servers.                     |
|                                                                                         | IIB28Configuration<br>indicates<br>the<br>use<br>of<br>the<br>multi-instance<br>high<br>availability<br>feature. | True                                         | False                                     | The<br>multi-instance<br>high<br>availability<br>feature<br>for<br>integration<br>nodes<br>is<br>available<br>in IBM<br>App<br>Connect<br>Enterprise 12.0.<br>You<br>are<br>unlikely<br>to<br>use<br>this<br>model<br>to<br>achieve<br>high<br>availability<br>if<br>you<br>move<br>to<br>a<br>container-based<br>architecture.<br>If<br>you<br>do<br>use<br>this<br>model,<br>consider<br>the<br>persistence<br>and<br>disk<br>requirements.                                  |
|                                                                                         | IIB29An<br>MRM<br>message<br>set<br>dictionary<br>was<br>detected.                                               | True                                         | True                                      | An<br>MRM<br>message<br>set<br>dictionary<br>was<br>detected.<br>These<br>artifacts<br>are<br>supported<br>for<br>use<br>in<br>IBM<br>App<br>Connect<br>Enterprise<br>12.0,<br>but<br>consider<br>using<br>DFDL<br>message<br>modeling<br>technology<br>instead.                                                                                                                                                                                                               |

|        | Table<br>5.<br>Rules<br>for<br>the<br>Transformation<br>Advisor<br>tool:<br>(continued)                                                                                                                                                |                                              |                                           |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |  |  |
|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------|-------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|--|
| ID     | Title                                                                                                                                                                                                                                  | Can<br>be<br>found<br>in a<br>backup<br>file | Can<br>be<br>found<br>in a<br>BAR<br>file | Solution                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |  |  |
| IIB30A | message<br>flow<br>with<br>user-defined<br>properties<br>was<br>found.                                                                                                                                                                 | True                                         | True                                      | A<br>message<br>flow<br>with<br>user-defined<br>properties<br>was<br>detected.<br>Message<br>flows<br>can<br>continue<br>to<br>use<br>user-defined<br>properties<br>when<br>deployed<br>to<br>IBM App<br>Connect<br>Enterprise 12.0.<br>If<br>you<br>are<br>moving<br>to<br>a<br>container<br>architecture,<br>you<br>will<br>probably<br>not<br>want<br>to<br>dynamically<br>change<br>the<br>value<br>of<br>user-defined<br>properties<br>after<br>deployment.<br>Instead,<br>when<br>you<br>change<br>configuration<br>data,<br>you<br>are<br>likely<br>to<br>stop<br>your<br>container<br>and<br>restart<br>it<br>with<br>the<br>new<br>configuration<br>applied.<br>In<br>the<br>unlikely<br>event<br>that<br>you<br>want<br>to<br>dynamically<br>update<br>message<br>flow<br>user-defined<br>properties<br>after<br>deployment,<br>an<br>administrative<br>API<br>function<br>is<br>available<br>in<br>IBM App Connect<br>Enterprise 12.0.<br>In<br>general,<br>when<br>you<br>use<br>container-based<br>architectures,<br>other<br>methods<br>for<br>providing<br>configuration<br>to<br>an<br>independent<br>integration<br>server<br>might<br>be<br>preferable,<br>such<br>as<br>a<br>user-defined<br>policy. |  |  |
|        | IIB31An IBM<br>Integration<br>Bus<br>Activity<br>Log<br>configurable<br>service<br>was<br>detected,<br>which<br>wrote<br>to<br>local<br>files.                                                                                         | True                                         | False                                     | When<br>you<br>migrate<br>to<br>IBM App Connect<br>Enterprise 12.0, IBM<br>Integration<br>Bus<br>Activity<br>Log<br>configurable<br>services<br>are<br>converted<br>into<br>Activity<br>Log<br>policy<br>documents.<br>When<br>you<br>move<br>to<br>a<br>container-based<br>architecture,<br>you<br>might<br>want<br>to<br>reconsider<br>your<br>chosen<br>output<br>format<br>for<br>Activity<br>Logging.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |  |  |
|        | IIB32An<br>integration<br>server<br>was<br>associated<br>with<br>an<br>integration<br>node<br>that<br>specified<br>a<br>product<br>edition<br>(that<br>uses<br>the<br>command)<br>that<br>is<br>no<br>longer<br>mqsimode<br>available. | True                                         | False                                     | While<br>artifacts<br>can<br>be<br>carried<br>forward,<br>due<br>to<br>changes<br>in<br>licensing,<br>not<br>all<br>IBM<br>Integration<br>Bus<br>software<br>editions<br>have<br>direct<br>IBM<br>App<br>Connect<br>Enterprise<br>12.0<br>equivalents.<br>Check<br>with<br>your<br>IBM<br>representative<br>to<br>ensure<br>that<br>you<br>move<br>to<br>the<br>appropriate<br>App Connect<br>Enterprise<br>edition<br>and<br>remain<br>licensed<br>correctly<br>in<br>future.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |  |  |

|        | Table<br>5.<br>Rules<br>for<br>the<br>Transformation<br>Advisor<br>tool:<br>(continued)                                                                                                                                                 |                                              |                                           |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |  |  |
|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------|-------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|--|
| ID     | Title                                                                                                                                                                                                                                   | Can<br>be<br>found<br>in a<br>backup<br>file | Can<br>be<br>found<br>in a<br>BAR<br>file | Solution                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |  |  |
|        | IIB33An IBM<br>Integration<br>Bus<br>configurable<br>service<br>was<br>detected<br>that<br>cannot<br>be<br>updated<br>dynamically<br>when<br>it<br>is<br>converted<br>to<br>a<br>policy<br>in<br>IBM App<br>Connect<br>Enterprise 12.0. | True                                         | False                                     | When<br>you<br>migrate<br>to<br>IBM App Connect<br>Enterprise 12.0, IBM<br>Integration<br>Bus<br>configurable<br>services<br>are<br>converted<br>into<br>policy<br>documents.<br>Policy<br>documents<br>have<br>several<br>advantages,<br>such<br>as<br>they<br>can<br>be<br>created<br>by<br>using<br>Toolkit<br>templates<br>and<br>deployed<br>in<br>a<br>BAR<br>file.<br>Some<br>policies<br>cannot<br>be<br>updated<br>dynamically<br>without<br>the<br>need<br>to<br>restart<br>an<br>integration<br>server.<br>This<br>requirement<br>does<br>not<br>typically<br>apply<br>in<br>container-based<br>architectures.<br>However,<br>depending<br>on<br>your<br>use<br>cases,<br>you<br>might<br>want<br>to<br>consider<br>this<br>requirement<br>when<br>you<br>migrate<br>to<br>IBM App Connect<br>Enterprise 12.0.                                                                                                                                                                                                                                                                                                                                                                                                                                                  |  |  |
| IIB34A | message<br>flow<br>that<br>uses<br>an<br>MQTT<br>Server<br>was<br>found.                                                                                                                                                                | True                                         | True                                      | A<br>message<br>flow<br>uses<br>an<br>MQTT<br>Server<br>because<br>it<br>contains<br>either<br>an MQTTPublish or MQTTSubscribe<br>message<br>flow<br>node.<br>The<br>built-in<br>MQTT<br>Server<br>that<br>is<br>provided<br>by<br>IBM App<br>Connect<br>Enterprise 12.0 is not turned on<br>by<br>default<br>in<br>a<br>container.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |  |  |
| IIB35A | message<br>flow<br>that<br>uses<br>an<br>MQTTSubscribe<br>node<br>to<br>monitor<br>IBM<br>Integration<br>Bus<br>events<br>was<br>found.                                                                                                 | True                                         | True                                      | A<br>message<br>flow<br>contains<br>an<br>MQTTSubscribe<br>message<br>flow<br>node<br>with<br>a<br>topic<br>root<br>of<br>IBM/IntegrationBus.<br>The<br>presence<br>of<br>this<br>node<br>might<br>mean<br>that<br>you<br>have<br>a<br>message<br>flow<br>that<br>is<br>designed<br>to<br>monitor<br>the<br>product<br>itself,<br>and<br>to<br>take<br>further<br>action<br>when<br>data<br>is<br>received.<br>You<br>might<br>want<br>to<br>review<br>this<br>design<br>pattern<br>when<br>you<br>move<br>to<br>a<br>container-based<br>architecture.<br>IBM<br>Integration<br>Bus 10.0 can be<br>configured<br>to<br>publish<br>the<br>following<br>types<br>of<br>information<br>to<br>MQTT:<br>operational<br>events,<br>admin<br>events,<br>business<br>events,<br>flow<br>statistics,<br>and<br>resource<br>statistics.<br>IBM<br>App<br>Connect<br>Enterprise 12.0<br>can<br>be<br>configured<br>to<br>publish<br>the<br>following<br>types<br>of<br>information<br>to<br>MQTT:<br>business<br>events,<br>flow<br>statistics,<br>and<br>resource<br>statistics.<br>The<br>App Connect<br>Enterprise<br>REST<br>Administration<br>API<br>provides<br>methods<br>that<br>can<br>be<br>called<br>to<br>provide<br>operational<br>and<br>administration<br>information. |  |  |

# <span id="page-68-0"></span>**Migrating to IBM App Connect Enterprise 12.0**

Complete the tasks to migrate to IBM App Connect Enterprise 12.0.

# **Before you begin**

- Plan your migration by reading the topics in ["Preparing](#page-30-1) for migration" on page 19.
- Complete pre-migration tasks by following the instructions in "Performing [pre-migration](#page-52-0) tasks" on page [41.](#page-52-0)

# **About this task**

**Note:** IBM App Connect Enterprise 12.0 does not include IBM Integration Explorer; therefore, you cannot migrate IBM Integration Explorer. In IBM App Connect Enterprise 12.0, all integration node administration is done by using the web user interface, the IBM Integration API, or commands. For more information, see the following topics:

- web user interface
- #unique\_95
- commands

### **Procedure**

To migrate to IBM App Connect Enterprise 12.0, use one of the following methods.

- Use extract migration to migrate your integration servers and integration nodes by completing the steps in ["Performing](#page-68-1) extract migration of an integration node or integration server" on page 57. You can use extract migration to migrate individual integration servers. Extract migration involves the extraction of configuration and resources from your source system to IBM App Connect Enterprise 12.0.
- Alternatively, you can migrate your integration nodes by using parallel migration, as described in ["Performing](#page-72-0) parallel migration for an integration node " on page 61.
- Migrate your development resources to IBM App Connect Enterprise 12.0 by following the instructions in "Migrating [development](#page-73-0) resources to IBM App Connect Enterprise 12.0" on page 62.

# <span id="page-68-1"></span>**Performing extract migration of an integration node or integration server**

You can use the **mqsiextractcomponents** command to migrate from IBM Integration Bus 10.0 or IBM App Connect Enterprise 11.0 to IBM App Connect Enterprise 12.0. Use this command to migrate the configuration and resources of an integration node and of integration servers that are managed by an integration node.

# **Before you begin**

- Plan your migration by reading the topics in ["Preparing](#page-30-1) for migration" on page 19.
- Perform any pre-migration tasks by following the instructions in "Performing [pre-migration](#page-52-0) tasks" on [page](#page-52-0) 41.
- Find out about extract migration and the folder structure that it creates, by reading "Extract [migration](#page-70-0) [overview"](#page-70-0) on page 59.

# **About this task**

Use the **mqsiextractcomponents** command to migrate integration nodes and managed integration servers. Independent integration servers that were created in IBM App Connect Enterprise 11.0 can be started in IBM App Connect Enterprise 12.0 without the need to migrate them or their resources.

However, integration server work directories are typically created as transient rather than long-term artifacts, and many users prefer to rebuild them when moving from one version to another.

# **Procedure**

To complete extract migration for an integration node or a managed integration server, follow the appropriate set of steps:

- ["Performing](#page-69-0) extract migration of an integration node" on page 58
- ["Performing](#page-69-1) extract migration of a managed integration server" on page 58

# <span id="page-69-0"></span>**Performing extract migration of an integration node**

# **Procedure**

1. On your source system, run the **mqsibackupbroker** command, specifying the name of the integration node that you intend to migrate to IBM App Connect Enterprise 12.0.

The following example backs up integration node INODE on Windows, and saves it in the archive file C:\MQSI\BACKUP\INODE.zip:

**mqsibackupbroker** INODE -d C:\MQSI\BACKUP -a C:\MQSI\BACKUP\INODE.zip

For more information, see command.

2. Transfer the backup file that is created by the **mqsibackupbroker** command to an appropriate location.

You can transfer the backup file to a location on the same system as the existing integration node, or to a location on a different system.

- 3. Run the **mqsiextractcomponents** command on the system to which you transferred the backup file. On the **mqsiextractcomponents** command, you must specify the following values:
	- The name of the backup file that is created when you run the **mqsibackupbroker** command on the source system
	- The name in the backup file of the integration node from which you are migrating
	- The name of the integration node to which to write the extracted configuration and resources

You can also specify one or more optional parameters on the **mqsiextractcomponents** command. For more information, see command.

- 4. Optional: If you plan to run the migrated integration node on the same system as the existing integration node, stop the existing integration node by running the **mqsistop** command before you start the migrated integration node. For more information, see command.
- 5. Optional: If you plan to run the migrated integration node on the same system as the existing integration node, and with the same name as the existing integration node, delete the existing integration node by running the **mqsideletebroker** command before you start the migrated integration node. For more information, see command.
- 6. Start the migrated integration node by using the **mqsistart** command. For more information, see command.
- 7. After the **mqsistart** command completes, check the syslog, or the Windows Event log to confirm that the integration node has started successfully with no errors.

# <span id="page-69-1"></span>**Performing extract migration of a managed integration server**

# **Procedure**

1. On your source system, run the **mqsibackupbroker** command, specifying the name of the integration node that is associated with the integration server that you intend to migrate to IBM App Connect Enterprise 12.0.

- 2. Transfer the backup file that is created by the **mqsibackupbroker** command to an appropriate location on your Version 12.0 system.
- 3. Run the **mqsiextractcomponents** command on your Version 12.0 system.
	- On the **mqsiextractcomponents**, you must specify the following values:
	- The name of the backup file that is created when you run the **mqsibackupbroker** command on the source system
	- The name of the integration node with which the integration server that you are migrating is associated
	- The name of the integration server that you are migrating
	- The work directory to which the integration server components are to be extracted

You can also specify one or more optional parameters on the **mqsiextractcomponents** command. For more information, see command.

4. When the **mqsiextractcomponents** command completes successfully, start the integration server on your Version 12.0 system by using the **IntegrationServer** command.

# **What to do next**

When you complete migration, see the tasks in "Performing [post-migration](#page-75-0) tasks" on page 64 for information about tasks that you might want to complete after migration.

# <span id="page-70-0"></span>**Extract migration overview**

You can use the **mqsiextractcomponents** command to migrate the configuration and resources of integration servers and integration nodes from your source system to your IBM App Connect Enterprise 12.0 system. The command extracts the configuration and resources from your source system and re-creates them in a directory structure on your target system. You can extract the configuration and resources from an integration node, including the configuration and resources from all of the integration servers that are associated with the integration node, or from individual integration servers on your source system.

The following information describes the folder structure that is created when you use extract migration on an integration node or an integration server.

# **Extract migration of an integration node**

The extract migration of the configuration of an integration server or integration node from an earlier version results in the re-creation of the integration server or integration node on your IBM App Connect Enterprise 12.0 system. A node folder is created in the installation directory, or in the directory in which you have your registry. The resources that comprise the integration node configuration on your source system are put into the node folder. The configuration of all the integration servers that are associated with the integration node is also extracted, resulting in the re-creation of these integration servers on your Version 12.0 system. A server sub-folder is created in the node folder for each integration server. The resources that comprise each integration server configuration on your source system are put into the corresponding server sub-folder.

The following table summarizes the folder structure that is created when you perform extract migration of an integration node.

| Table<br>6.    |            |            |            |                                                                                                                                                                                                                                                                      |  |
|----------------|------------|------------|------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| Folder         | Sub-folder | Sub-folder | Sub-folder | Contents/description                                                                                                                                                                                                                                                 |  |
| <node<br>name> |            |            |            | node.conf.yaml<br>file.<br>This<br>file<br>contains<br>the<br>settings<br>for<br>your<br>migrated<br>integration<br>node.<br>You<br>can<br>override<br>the<br>settings<br>in<br>the node.conf.yaml<br>file<br>by<br>using<br>the<br>mqsichangeproperties<br>command. |  |

| Table<br>6.<br>(continued) |            |                  |            |                                                                                                                                                                                                                                                                  |
|----------------------------|------------|------------------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Folder                     | Sub-folder | Sub-folder       | Sub-folder | Contents/description                                                                                                                                                                                                                                             |
|                            | servers    |                  |            | Sub-folders<br>for<br>every<br>integration<br>server<br>that<br>is<br>server<br>associated<br>with<br>the<br>integration<br>node.<br>One<br>sub-folder<br>exists<br>for<br>each<br>integration<br>server.                                                        |
|                            |            | <server<br>name> |            | Sub-folders<br>containing<br>the<br>integration<br>server<br>configuration<br>and<br>resources.<br>The<br>name<br>of<br>the<br>sub-folder<br>is<br>the<br>same<br>as<br>the<br>name<br>of<br>the<br>integration<br>server.                                       |
|                            |            |                  | run        | Deployed<br>resources.                                                                                                                                                                                                                                           |
|                            |            |                  | overrides  | server.conf.yaml<br>file.<br>This<br>file<br>contains<br>the<br>settings<br>for<br>the<br>integration<br>server.<br>You<br>can<br>override<br>the<br>settings<br>in<br>the<br>server.conf.yaml<br>file<br>by<br>using<br>the<br>command.<br>mqsichangeproperties |
|                            | policies   |                  |            | Sub-folders<br>for<br>every<br>policy<br>that<br>is<br>created<br>from<br>a<br>configurable<br>service<br>on<br>the<br>integration<br>node<br>on<br>the<br>source<br>system.                                                                                     |
|                            |            | NodePolicies     |            |                                                                                                                                                                                                                                                                  |
|                            |            |                  |            | policy_nameO.policy.xml<br>ne<br>policy<br>file<br>per<br>migrated<br>configurable<br>service.<br>The<br>file<br>contains<br>the<br>policy<br>information.                                                                                                       |

# **Extraction of configuration and resources of an integration server**

The extract migration of the configuration of an integration server from an earlier version results in the re-creation of an independent integration server on your IBM App Connect Enterprise 12.0 system. You might want to migrate an integration server in this way if you are operating in a containerbased environment. The resources that comprise the integration server configuration are put into a work directory on your Version 12.0 system. You specify the work directory when you use the **mqsiextractcomponents** command.

The following table summarizes the directory structure that is created when you perform extract migration of an integration server.

| Table<br>7.           |            |                                                                                                                                                                                                                                                                               |  |
|-----------------------|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| Folder                | Sub-folder | Contents/description                                                                                                                                                                                                                                                          |  |
| <work_directory_name> |            | server.conf.yaml<br>file.<br>This<br>file<br>contains<br>the<br>settings<br>for<br>your<br>migrated<br>integration<br>server.<br>You<br>can<br>override<br>the<br>settings<br>in<br>the<br>server.conf.yaml<br>file<br>by<br>using<br>the<br>command.<br>mqsichangeproperties |  |
|                       | run        | Deployed<br>resources,<br>including<br>policy<br>projects,<br>libraries,<br>and<br>applications.                                                                                                                                                                              |  |
|                       | overrides  | server.conf.yaml<br>file.<br>This<br>file<br>exists<br>if<br>you<br>dynamically<br>override<br>settings<br>in<br>the<br>integration<br>server<br>server.conf.yaml<br>by<br>using<br>the<br>mqsichangeproperties<br>command.                                                   |  |

| Table<br>7. | (continued) |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|-------------|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Folder      | Sub-folder  | Contents/description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|             | log         | Files<br>containing<br>event<br>log<br>and<br>syslog<br>entries.<br>By<br>default,<br>file<br>names<br>are<br>of<br>the<br>format<br>integration_server.integration_server_name.entries.txt.n<br>where<br>n<br>is<br>an<br>integer<br>in<br>the<br>range<br>1<br>through<br>9.<br>When<br>the<br>integration<br>server<br>generates<br>log<br>entries,<br>the<br>most<br>recent<br>log<br>data<br>is<br>held<br>in<br>a<br>file<br>that<br>does<br>not<br>have<br>the<br>n suffix. As the<br>data<br>ages,<br>it<br>is<br>held<br>in<br>files<br>with<br>the<br>n<br>suffix<br>where<br>the<br>value<br>of<br>n<br>increments<br>with<br>the<br>age<br>of<br>the<br>log<br>data:<br>the<br>oldest<br>data<br>is<br>held<br>in<br>the<br>file<br>that<br>is<br>suffixed<br>9.<br>The<br>files<br>fill<br>in<br>an<br>incremental<br>fashion;<br>when<br>one<br>file<br>becomes<br>full,<br>entries<br>are<br>written<br>to<br>the<br>next<br>consecutive<br>file. |
|             | config      | Files<br>containing<br>other<br>configuration<br>information<br>such<br>as<br>security<br>configuration.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

To complete extract migration, follow the instructions in ["Performing](#page-68-1) extract migration of an integration node or [integration](#page-68-1) server" on page 57.

# <span id="page-72-0"></span>**Performing parallel migration for an integration node**

You can use parallel migration to do a staged migration process by creating a new Version 12.0 integration node to run in parallel with your existing integration node. You can then migrate your application logic from your existing integration node to your new integration node.

# **Before you begin**

- Plan your migration by reading the topics in ["Preparing](#page-30-1) for migration" on page 19.
- Complete pre-migration tasks by following the instructions in "Performing [pre-migration](#page-52-0) tasks" on page [41.](#page-52-0)
- If your deployment uses functions that integrate with IBM MQ, or requires that the integration node has a specified queue manager, make sure that you have a supported version of IBM MQ. For more information, see ["Installing](#page-107-1) IBM MQ" on page 96.
	- If you are reusing an existing IBM MQ deployment, migrate your queue managers and other resources to a supported version of IBM MQ by following the instructions in the IBM MQ product documentation.

**Note:** If you are reusing an existing IBM MQ deployment, you can configure the new IBM App Connect Enterprise 12.0 integration nodes to use the same queue managers as the existing integration nodes. You do not have to create new queue managers for the new integration nodes.

- If you are installing a new IBM MQ deployment, create one or more queue managers to support the necessary configuration for your IBM App Connect Enterprise 12.0 integration nodes.
- Check that you have no aggregations in progress on this integration node. When you migrate an integration node to Version 12.0, all live data that is being stored for aggregations in progress is lost.

# **Procedure**

1. Install IBM App Connect Enterprise 12.0 on the same computer as your existing version, or on a different computer.

If you are installing on the same computer, you must specify a different location.

2. Migrate your development resources to the IBM App Connect Enterprise Toolkit Version 12.0 (see "Migrating [development](#page-73-0) resources to IBM App Connect Enterprise 12.0" on page 62).

- 3. Set up the correct Version 12.0 command environment for your operating system.
	- On Linux systems, open <sup>a</sup> new shell and run the environment profile **mqsiprofile** for this Version 12.0 installation.
	- On Windows, click **Start**, and open the Command Console that is associated with this Version 12.0 installation.
- 4. Create a Version 12.0 integration node by using the **mqsicreatebroker** command or the IBM App Connect Enterprise Toolkit. Give the integration node a name that is different from the name of the existing integration node.

If any of the resources on the existing integration node require IBM MQ, specify a suitable queue manager for the new integration node (see ["Installing](#page-107-1) IBM MQ" on page 96).

5. Start the Version 12.0 integration node by using the **mqsistart** command.

You can also start a local integration node by using the IBM App Connect Enterprise Toolkit.

6. Make a list of the integration servers that you have on the existing integration node, and create these same integration servers on the Version 12.0 integration node.

Use the web user interface, the IBM App Connect Enterprise Toolkit Version 12.0, or the **mqsicreateexecutiongroup** command to complete this step.

- 7. Deploy the message flows, applications, and libraries that are in use by the existing integration node to the Version 12.0 integration node from the Version 12.0 IBM App Connect Enterprise Toolkit.
- 8. Configure all other relevant properties of the existing integration node on the Version 12.0 integration node.
- 9. To delete your existing integration node, complete the following steps:
	- a) In a command environment for your previous version, stop the original integration node by using the **mqsistop** command.
	- b) Remove the original integration node from the IBM App Connect Enterprise Toolkit.
	- c) In a command environment for your previous version, delete the original integration node by using the **mqsideletebroker** command.

# **What to do next**

When you complete migration, check whether you need to complete any post-migration tasks in "Performing [post-migration](#page-75-0) tasks" on page 64.

# <span id="page-73-0"></span>**Migrating development resources to IBM App Connect Enterprise 12.0**

You cannot migrate the IBM Integration Toolkit from previous versions, but you can install IBM App Connect Enterprise 12.0 to coexist with a previous version. You can then migrate the development resources to the IBM Integration Toolkit Version 12.0 by using a project interchange file.

# **Before you begin**

Be aware of the following restrictions that apply after you migrate resources to IBM App Connect Enterprise Toolkit Version 12.0.

• You cannot share the development resources with previous versions of the IBM Integration Toolkit. When you create a new project in IBM App Connect Enterprise Toolkit Version 12.0, it is created in

a format that cannot be used in previous versions of the IBM Integration Toolkit. You can take the following steps to manage development with different versions of the IBM Integration Toolkit.

- If you are using a version control system, create a new stream for use with the new version of your project.
- If you expect to continue development of a project for an integration node at a version before Version 12.0, you must retain an IBM Integration Toolkit at the previous version.
- If you need to continue development of the same project for integration nodes on both Version 12.0 and a previous version, ensure that you use the IBM Integration Toolkit from the previous version for development.
- You cannot deploy resources from IBM App Connect Enterprise Toolkit Version 12.0 to integration nodes at a previous version to Version 12.0.
- You can use the IBM Integration Explorer view of the IBM App Connect Enterprise Toolkit to add connections for integration servers and integration nodes. IBM App Connect Enterprise Toolkit Version 12.0 supports Version 12.0 integration servers and integration nodes only. Connections to integration servers and integration nodes that are running on previous releases are not supported.
- If any of the following actions cause an error in the project, the IBM App Connect Enterprise Toolkit marks the error, and you can use a Quick Fix to rectify the error.
	- Creating the metadata information for the user-defined node project
	- Correcting the plug-in identifier if it does not match the project name
	- Ensuring all the user-defined nodes are in the same category

For more information, see ["Applying](#page-2329-0) a Quick Fix to a task list error" on page 2318. However, if you have different user-defined nodes that depend on different resources that have identical names, the BAR file compiler produces an error that indicates a naming conflict in the dependent resources.

# **About this task**

You can continue to use resources from a previous version of IBM Integration Bus by importing them into an IBM App Connect Enterprise Toolkit Version 12.0 workspace. After you import resources, you can no longer use them in a previous version of the IBM Integration Toolkit.

#### **Procedure**

- 1. In the previous version of the Toolkit, export the resources that you want to use in IBM App Connect Enterprise Toolkit Version 12.0.
	- a) Click **File** > **Export**.

The **Export** wizard opens.

- b) Expand **Other**, click **Project Interchange**, then click **Next**.
- c) Select the projects that you want to export, and specify the location for the compressed file that is created. You can save the file to a folder on your file system, or to a disk drive.
- d) Click **Finish**.

The project interchange file is created in the specified location.

- 2. Create an IBM App Connect Enterprise Toolkit Version 12.0 workspace, or open an existing one.
- 3. Import the project interchange file into the Version 12.0 workspace.
	- a) Click **File** > **Import**.

The **Import** wizard opens.

- b) Expand **IBM Integration**, click **Project Interchange**, then click **Next**.
- c) Specify the location of the project interchange file that you created in step 1.
- d) Specify the location of the open Version 12.0 workspace.
- e) Select the projects that you want to import into your Version 12.0 workspace, then click **Finish**.

# <span id="page-75-0"></span>**Performing post-migration tasks**

After you migrate to IBM App Connect Enterprise 12.0, finish setting up your environment.

# **About this task**

Test the IBM App Connect Enterprise 12.0 integration node and integration server resources and components to verify that they are all present and working correctly. Some changes in behavior might be caused by defects that were fixed between versions.

The following topics describe tasks that you can complete after migration.

# **Procedure**

- "Setting up a command [environment"](#page-75-1) on page 64
- ["Reconfiguring](#page-76-0) administration security after migration" on page 65
- ["Setting](#page-76-1) up a global cache" on page 65
- "Migrating [deployable](#page-77-0) resources" on page 66

# **What to do next**

After you complete migration, use the product documentation for the previous version to complete the following tasks.

- Delete the components from the previous version.
- Remove the installed code for the previous version.

# <span id="page-75-1"></span>**Setting up a command environment**

Runtime components and commands that administer runtime components must be run from a command environment. You must initialize this environment by running the **mqsiprofile** command.

# **About this task**

The **mqsiprofile** command places the Version 12.0 commands and libraries at the front of your search path, and can override any combination of PATH, CLASSPATH, or library PATH.

ODBC settings on Linux systems are found in a text file that is defined by the ODBCINI environment variable. If you are using Linux, set ODBCINI to point to a copy of the sample file *install\_dir*/ server/ODBC/unixodbc/odbc.ini, where *install\_dir* is the IBM App Connect Enterprise installation directory.

On Linux, if you want to use IBM MQ features, you must set the IBM MQ environment where you want the integration server to run; for more information, see "Setting the IBM MQ [environment](#page-95-0) on Linux and AIX" on [page](#page-95-0) 84.

Ensure that you use this environment each time you run an administrative command, or start an integration server.

The **mqsiprofile** command also runs extra scripts that are copied to the common\profiles directory (on Windows) or the common/profiles directory (on Linux systems). These scripts can be used to initialize the environment for runtime components and other resources, such as databases.

The following steps explain how to initialize your command environment, either by explicitly running the **mqsiprofile** command (on Linux) or by starting the command console (on Windows).

# **Procedure**

• On Windows, open a command console by searching for **IBM App Connect Enterprise Console**. If you have multiple installations of IBM App Connect Enterprise, make sure that you are running the IBM

App Connect Enterprise Console from the build of the IBM App Connect Enterprise installation that you want to administer.

• On Linux systems, locate and run the mqsiprofile.sh script in the directory in which you installed the appropriate product.

. *install\_dir*/server/bin/mqsiprofile

You must include the period and space for this command to work correctly. If you want to run this command at the start of every session, add it to your login profile.

If you use the zsh shell, running the **mqsiprofile** might cause the terminal session to exit. To resolve this issue, run the **unsetopt function\_argzero** command before you run the **mqsiprofile** command.

#### **What to do next**

From the command line in the initialized environment, you can run commands to administer IBM App Connect Enterprise. For example, you can configure and start an integration server, as described in "Configuring an integration server by modifying the [server.conf.yaml](#page-183-0) file" on page 172 and ["Starting](#page-261-0) an [integration](#page-261-0) server" on page 250.

# <span id="page-76-0"></span>**Reconfiguring administration security after migration**

After migration, you can reconfigure your administration security to use file-based permissions that are set on your integration nodes.

#### **About this task**

In IBM Integration Bus 10.0, you can configure administration security by using queue-based permissions or file-based permissions on your integration nodes. In IBM App Connect Enterprise 12.0, you must use file-based permissions. For more information, see "Configuring [administration](#page-2534-0) security to use file-based, queue-based, or LDAP [authorization"](#page-2534-0) on page 2523.

# <span id="page-76-1"></span>**Setting up a global cache**

After migration of an integration node that is configured with a global cache, extra steps might be needed to complete the global cache configuration.

#### **About this task**

In IBM App Connect Enterprise 12.0, the global cache configuration involves setting the **cacheServerName** parameter, which must be unique in your global cache system.

If the name of the target integration node is the same as the name of the source integration node, no further configuration is needed. However, if the name of the target integration node is different from the name of the source integration node, make the following changes to complete the configuration of the global cache.

### **Procedure**

• Define a unique **cacheServerName** in the server.conf.yaml files for the integration servers, and update the *cacheServerName* value in the **catalogClusterEndPoints** property.

Consider this example: if the node IB10NODE is migrated from IBM Integration Bus 10.0 to IBM App Connect Enterprise 12.0 with the name ACE12NODE, the value of **catalogClusterEndPoints** is IB10NODE\_localhost\_2800:localhost:2803:2801. After migration, specify a value of, for example, ACE12CatalogServer in **cacheServerName** and update the value in

**catalogClusterEndPoints** to be ACE12CatalogServer:localhost:2803:2801, as shown in the following sample global cache stanza for a catalog server.

```
GlobalCache:
 cacheOn: true
 cacheServerName: 'ACE12CatalogServer'
 catalogClusterEndPoints: 'ACE12CatalogServer:localhost:2803:2801'
 catalogDomainName: 'WMB_IB10NODE_localhost_2800'
 catalogServiceEndPoints: 'localhost:2800'
 enableCatalogService: true
 enableContainerService: true
 enableJMX: true
 haManagerPort: 2801
 jmxServicePort: 2802
 listenerHost: 'localhost'
 listenerPort: 2800
```
Similarly, define a unique **cacheServerName** for the container server too. The value of **catalogClusterEndPoints** is the same for all the integration servers that participate in the global cache configuration. The global stanza for a container server, with a **cacheServerName** of ACE12ContainerServer2 looks like the following example:

```
GlobalCache:
 cacheOn: true
 cacheServerName: 'ACE12ContainerServer2'
 catalogClusterEndPoints: 'ACE12CatalogServer:localhost:2803:2801'
 catalogDomainName: 'WMB_IB10NODE_localhost_2800'
 catalogServiceEndPoints: 'localhost:2800'
 enableCatalogService: false
 enableContainerService: true
 enableJMX: true
 haManagerPort: 2805
 jmxServicePort: 2806
 listenerHost: 'localhost'
 listenerPort: 2804
```
# <span id="page-77-0"></span>**Migrating deployable resources**

You can continue to use existing resources in IBM App Connect Enterprise. However, if you want to continue developing resources created in previous versions, you must migrate them.

# **About this task**

The following table summarizes the type of resource that you must migrate into IBM App Connect Enterprise 12.0 if you want to continue developing them.

| Table<br>8.<br>Existing<br>resources<br>that<br>require<br>extra<br>migration<br>tasks |                                                                                                                                                                                                                                                                                                                                                                                                                          |  |  |
|----------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|--|
| Resource<br>to<br>continue<br>developing<br>in<br>Version<br>12.0                      | Resource<br>that<br>is<br>created<br>in<br>Version<br>10.0                                                                                                                                                                                                                                                                                                                                                               |  |  |
| Message<br>sets                                                                        | You<br>must<br>enable<br>the<br>menus<br>for<br>message<br>set<br>development<br>(see<br>"Migrating<br>message<br>sets"<br>on<br>page<br>67).                                                                                                                                                                                                                                                                            |  |  |
| Message<br>maps                                                                        | You<br>must<br>complete<br>the<br>migration<br>of<br>message<br>maps<br>to<br>graphical<br>data<br>maps<br>for<br>those<br>existing<br>message<br>maps<br>that<br>you<br>did<br>not<br>convert<br>when<br>you<br>migrated<br>to<br>Version<br>10.0.<br>New<br>maps<br>that<br>are<br>created<br>in<br>Version<br>10.0<br>are<br>graphical<br>data<br>maps.<br>See<br>"Migrating<br>message<br>maps"<br>on<br>page<br>67. |  |  |
| Message<br>flows                                                                       | If<br>your<br>message<br>flows<br>include<br>message<br>flow<br>nodes<br>that<br>are<br>no<br>longer<br>available,<br>rework<br>your<br>message<br>flows<br>to<br>use<br>available<br>message<br>flow<br>nodes.<br>See "Migrating<br>message<br>flows"<br>on<br>page<br>68.                                                                                                                                              |  |  |

| Table<br>8.<br>Existing<br>resources<br>that<br>require<br>extra<br>migration<br>tasks<br>(continued) |                                                                                                                                                                                                                                                                                                                                                       |  |  |  |
|-------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|--|--|
| Resource<br>to<br>continue<br>developing<br>in<br>Version<br>12.0                                     | Resource<br>that<br>is<br>created<br>in<br>Version<br>10.0                                                                                                                                                                                                                                                                                            |  |  |  |
| Subflows                                                                                              | You<br>must<br>complete<br>the<br>migration<br>of<br>the<br>existing<br>subflows<br>that<br>you<br>did<br>not<br>convert<br>when<br>you<br>migrated<br>to<br>Version<br>10.0.<br>New<br>subflows<br>that<br>are<br>created<br>in Version<br>10.0<br>are<br>created<br>as<br>.subflow<br>files.<br>See<br>"Migrating<br>subflows"<br>on<br>page<br>68. |  |  |  |
| Custom<br>integration<br>applications                                                                 | If<br>you<br>have<br>applications<br>that<br>use<br>the<br>IBM<br>Integration<br>API,<br>check<br>that<br>they<br>access<br>the<br>correct<br>resources.<br>See<br>"Migrating<br>custom<br>integration<br>applications"<br>on<br>page<br>68.                                                                                                          |  |  |  |

# <span id="page-78-0"></span>**Migrating message sets**

# **About this task**

In IBM App Connect Enterprise, *message model schema* files contained in applications, integration services, and libraries are the preferred way to model messages for most data formats. Message sets are required if you use the MRM or IDOC domains. For more information about message modeling, see "Message modeling [concepts"](#page-2145-1) on page 2134.

You can import message flows that contain message sets from previous versions into IBM App Connect Enterprise 12.0. Your existing message sets can be viewed, modified, and deployed in the usual way. However, by default, the menu options for creating new message sets or message definition files are hidden. To complete these tasks, you must first enable message set development in the IBM App Connect Enterprise Toolkit Preferences. For more information, see "Enabling message set [development"](#page-2259-0) on page [2248](#page-2259-0).

# <span id="page-78-1"></span>**Migrating message maps**

# **About this task**

IBM App Connect Enterprise 12.0 includes a graphical data mapping capability, which is used when you add a Mapping node to a message flow.

You can import message flows containing the following nodes, which use message mapping into IBM App Connect Enterprise 12.0:

- DataDelete
- DataInsert
- DataUpdate
- Extract
- Mapping
- Warehouse

The message map (.msgmap) on these nodes can be viewed but they cannot be deployed to the runtime environment because they are not available in IBM App Connect Enterprise 12.0. The message-mapping operations from previous versions are accessible only in read-only mode and cannot be modified or deployed.

To deploy a message flow that uses an existing message map (.msgmap file), you must first replace the existing node with a new Mapping node. You must also convert the existing message map to a graphical data map that can be used by the new Mapping node (.map file). For more information, see Converting a message map from a .msgmap file a .map file.

# <span id="page-79-0"></span>**Migrating message flows**

# **About this task**

The message flow nodes that are available in IBM App Connect Enterprise 12.0 might be different from the nodes that are available in the version from which you are migrating. If your message flows contain message flow nodes that are no longer available, you must rework them to use only those message flow nodes that are available at IBM App Connect Enterprise 12.0.

# <span id="page-79-1"></span>**Migrating subflows**

# **About this task**

Since WebSphere Message Broker Version 8, you create subflows as .subflow files.

Subflows from earlier versions of the product were created as .msgflow files. You must convert them into .subflow files if you want to continue developing them in IBM App Connect Enterprise 12.0. You convert these subflows by using the function **Convert to subflow**. For more information, see ["Converting](#page-587-0) between message flows and [subflows"](#page-587-0) on page 576.

# <span id="page-79-2"></span>**Migrating custom integration applications**

# **About this task**

Your existing Version 10.0 custom integration applications can be migrated to work with Version 12.0 integration nodes. However, if you are writing new applications, ensure that you use the com.ibm.integration.admin.proxy.\* classes rather than the deprecated com.ibm.broker.proxy.\*.

The IBM Integration API is no longer asynchronous because it is backed by synchronous REST calls. As a result, the AdministeredObjectListener framework is no longer available, and no processModify(), processDelete() callbacks exist. You must call refresh on the proxy objects to get the latest property values, such as for the deprecated Execution Group Proxy myExecutionGroupProxy.refresh().

# **Procedure**

1. For custom integration applications that connect to an integration node, update the connection details that are used by your custom integration applications to connect to the appropriate integration node.

In IBM App Connect Enterprise 12.0, the IBM Integration API connections are no longer dependent on IBM MQ, and so connections are no longer made by using IBM MQ queues.

2. If you are connecting to a remote integration node, update your connection details to use the web administration port. For more information, see ["Configuring](#page-98-0) the IBM App Connect Enterprise web user [interface"](#page-98-0) on page 87.

For information about using SSL on these connections, see ["Connecting](#page-256-0) to an integration node by using the [Toolkit"](#page-256-0) on page 245. If you are connecting to a local integration node, you can use a direct local connection.

3. If administration security is enabled, in IBM App Connect Enterprise 12.0, user credentials are needed by integration applications that use a remote connection. If the connection is local, you must run the application under a user ID that is part of the mqbkrs group. For new integration applications, you can provide user details during application development. For existing compiled applications, you must supply the security credentials by using one of the methods that is described in ["Connecting](#page-458-0) to an integration node from a custom integration [application"](#page-458-0) on page 447.

