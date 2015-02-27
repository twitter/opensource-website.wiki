@TwitterOSS is a proud participant of [Outreachy](https://wiki.gnome.org/Outreachy), which runs two editions every year. In this program we connect women with open source projects and mentors in a three-month, full-time internship.

## Information for Applicants
These ideas were contributed by our developers and our community, they are only meant to be a starting point. If you wish to submit a proposal based on these ideas, you may wish to contact the developers and find out more about the particular suggestion you're looking at.

### Timeline

Check all the details about this round at the program page.

* February 17: participating organizations are announced
* February 17 - March 24: applicants need to get in touch with at least one project and make a contribution to it
* March 3: application system opens
* March 24: application deadline at 7pm UTC
* April 27: accepted participants announced on this page at 7pm UTC
* May 25 - August 25 internship period

## Accepted Projects

TODO

## Adding a Proposal

Please follow this template:

* Brief explanation:
* Expected results:
* Knowledge Prerequisite:
* Mentor:

See here for more information: https://wiki.gnome.org/OutreachProgramForWomen#Send_in_an_Application

If you are not a developer but have a good idea for a proposal, get in contact with relevant developers first or @TwitterOSS.

# Project Ideas

## [Aurora](http://aurora.incubator.apache.org)

* Description: Apache Aurora is a service scheduler that runs on top of Mesos, enabling you to run long-running services that take advantage of Mesos' scalability, fault-tolerance, and resource isolation.
* Aurora Mailing List: http://aurora.apache.org/community/
* Aurora IRC: [#aurora](http://webchat.freenode.net/?channels=#aurora)
* Aurora on Twitter: [@ApacheAurora](https://twitter.com/ApacheAurora)
* Where to start: The project also has several [tickets labeled `newbie`](https://issues.apache.org/jira/issues/?jql=project%20%3D%20AURORA%20AND%20labels%20%3D%20newbie) if you'd like to introduce yourself by submitting a patch.

### Out-of-the-box Aurora Service Discovery
 * Brief explanation: Aurora provides out-of-the box service registration, but no answer for discovery.  Implement a ServerSet-compatible haproxy updater to provide service discovery in Aurora.
 * Mentor: Bill Farner (wfarner@twitter.com)

### Improved Aurora Tutorials, Website, and Support
 * Brief explanation: Provide documentation, sample scripts, and training video for setting up a mesos/aurora cluster on a cloud service such as Amazon EC2 or Google Cloud Platform.
 * Knowledge Prerequisite: An interest and ability to pick up Aurora, HTML/CSS and Ruby are nice to have
 * Mentor: Bill Farner (wfarner@twitter.com)

### Improvements to Pesos
* Brief explanation: [Pesos](https://github.com/wickman/pesos) is a pure python implementation of the Mesos API, and in order to productionize Pesos and make it the default Mesos library binding for the Aurora/Thermos executor there are a few tasks. These include things like making installation, and overall simpler to get up and running building new Mesos frameworks in Python.
* Knowledge Prerequisite: Python
* Co-Mentors: Brian Wickman (wickman@twitter.com) and Kacie Houser (kacie.houser@rackspace.com)

### Improvements to Pystachio
* Brief explanation: [Pystachio](https://github.com/wickman/pystachio) is the DSL we use to write .aurora files, and there are opportunities to make Pystachio schemas pluggable and simplified. This work is also a requirement for Aurora to cleanly integrate with upcoming features like Docker support in Aurora.
* Knowledge Prerequisite: Python
* Co-Mentors: Brian Wickman (wickman@twitter.com) and Kacie Houser (kacie.houser@rackspace.com)

## [Finagle](https://github.com/twitter/finagle)

* Finagle Mailing List: https://groups.google.com/forum/#!forum/finaglers
* Finagle IRC: [#finagle](http://webchat.freenode.net/?channels=#finagle)
* Finagle on Twitter: [@finagle](https://twitter.com/finagle)

(Mentors for Finagle projects still subject to change.)

### finagle-http2
* Brief explanation: [HTTP/2](https://http2.github.io/) has been finalized and offers advantages over HTTP 1 (such as multiplexing) that would be useful for Finagle HTTP clients and servers.
* Expected results: An experimental finagle-http2 implementation
* Knowledge prerequisites: Scala, HTTP/2, and an interest in learning about Finagle
* Mentors: Travis Brown ([@travisbrown](https://twitter.com/travisbrown))

### Alternative Service Representations for Scrooge
* Brief explanation: [Scrooge](https://github.com/twitter/scrooge) is a [Thrift](https://thrift.apache.org/) code generator that can create client and server adaptors for Finagle, but the current representation of service interfaces makes it difficult to wrap endpoints in Finagle filters, for example. We are interested in exploring other approaches that would allow Scrooge-generated clients and servers to fit more cleanly into the abstractions provided by Finagle.
* Expected results: Easier integration of Thrift services and core Finagle abstractions
* Knowledge prerequisites: Scala and an interest in learning about Thrift and Finagle
* Mentors: Nik Shkrob ([@nshkrob](https://twitter.com/nshkrob))

### Examples and Service Adaptors for Stitch
* Brief explanation: [Stitch](https://www.youtube.com/watch?v=VVpmMfT8aYw) is a library for RPC service composition that makes it easy to take advantage of batch APIs without muddling up your code with explicit batching logic.
* Expected results: Better examples and tools for developers who want to use Stitch in the context of Finagle
* Knowledge prerequisites: Scala and an interest in learning about Finagle
* Mentors: Travis Brown ([@travisbrown](https://twitter.com/travisbrown))

### Netty Migration
* Brief explanation: Assist in the process of migrating Finagle from Netty 3 to [Netty 4](https://blog.twitter.com/2013/netty-4-at-twitter-reduced-gc-overhead)
* Expected results: Improved Finagle APIs that do not expose Netty types
* Knowledge prerequisites: Scala, Java, an interest in learning about Netty and Finagle
* Mentors: Travis Brown ([@travisbrown](https://twitter.com/travisbrown))

### New Endpoints for [TwitterServer](http://twitter.github.io/twitter-server/)
* Brief explanation: TwitterServer currently exposes a lot of information that can be difficult to digest
* Expected results: New TwitterServer endpoints for examining histograms and other stats
* Knowledge prerequisites: Scala, Jackson (or other JSON libraries), an interest in learning about Finagle
* Mentors: Travis Brown ([@travisbrown](https://twitter.com/travisbrown))

### Better Testing Tools and Documentation
* Brief explanation: Finagle's tests are in the process of being migrated from specs to ScalaTest, and there’s room for improving our use of ScalaTest
* Expected results: Better tools and guidelines for testing both Finagle itself and Finagle applications
* Knowledge prerequisites: Scala, ScalaTest, an interest in learning about Finagle
* Mentors: Travis Brown ([@travisbrown](https://twitter.com/travisbrown))

## [Mesos](http://mesos.apache.org)

* Description: Apache Mesos is a cluster manager that abstracts CPU, memory, storage, and other compute resources away from machines (physical or virtual), enabling fault-tolerant and elastic distributed systems to easily be built and run effectively.
* Mesos Mailing List: http://mesos.apache.org/community/
* Mesos IRC: [#mesos](http://webchat.freenode.net/?channels=#mesos)
* Mesos on Twitter: [@ApacheMesos](https://twitter.com/ApacheMesos)
* Where to start: The project also has several [tickets labeled `newbie`](https://issues.apache.org/jira/issues/?jql=project%20%3D%20MESOS%20AND%20labels%20%3D%20newbie) if you'd like to introduce yourself by submitting a patch.

### IPv6 support
 * Brief explanation: From the Mesos CLI down through the various layers of tech we should support IPv6.
 * Expected results: Ability to run mesos masters and slaves in an IPv6 only environment.
 * JIRA ticket: https://issues.apache.org/jira/browse/MESOS-1027
 * Knowledge Prerequisite: Networking, IPv6, C++
 * Mentor: Dominic Hamon (dhamon@twitter.com)

### Updating FrameworkInfo
 * Brief explanation: Allow frameworks to update their FrameworkInfo without having to restart masters or slaves or tasks/executors. In other words, the updated FrameworkInfo should be properly reconciled across the cluster in a seamless fashion.
 * Expected results: A working implementation that allows all fields of FrameworkInfo to be updated.
 * JIRA ticket: https://issues.apache.org/jira/browse/MESOS-1784
 * Knowledge Prerequisite: C++, Ability to understand Mesos architecture/codebase
 * Mentor: Vinod Kone (vinod@twitter.com)

### Mesos Getting Started Page and Documentation
 * Focused on improving the 'Getting Started' page and overall project documentation
 * Will fill in gaps of project documentation, including stout/libprocess/mesos
 * Knowledge Prerequisite: C++ and interest in documentation
 * Mentors: Dave Lester (@davelester) and Vinod Kone (@vinodkone)

### Mesos Tutorials, Website, and Support
 * Focused on an end-to-end tutorials (creating one or two) that walk user through running Mesos frameworks.  * May be in the form of screencasts (video) or written form
 * Participates in Mesos community mailing lists to help field community questions
 * Additional focus on improving the Mesos website and what new users see
 * Knowledge prereq: An interest and ability to pick up Mesos, HTML/CSS and Ruby are nice to have
 * Mentors: Dave Lester (@davelester) and Vinod Kone (@vinodkone)

## [Pants Build](https://github.com/pantsbuild/pants)

* Pants Mailing List: https://groups.google.com/forum/#!forum/pants-devel
* Pants on Twitter: [@pantsbuild](https://twitter.com/pantsbuild)

### [Pants IntelliJ Plugin] (https://github.com/pantsbuild/pants/intellij-pants-plugin)
You can read more about the project here https://github.com/pantsbuild/intellij-pants-plugin#intellij-pants-plugin 
#### Running tests using Pants.
Pants Plugin can compile using Menu “Build” or “Rebuild” using Pants.
However we still rely on IntelliJ  built in JUnit Test Runner to run tests. 
Users can [manually create](https://github.com/pantsbuild/intellij-pants-plugin/blob/master/images/intern_projects/run_config.png) Pants Run Configuration to run tests.

We want to swap the Intellij in Built in Junit Test Runner and create Pants Run configuration whenever users run tests using the Menu option or Right Click Action.
The next step will be to add functionality to pants to construct intellij test output. This will generate pretty
[Test Tree](https://github.com/pantsbuild/intellij-pants-plugin/blob/master/images/intern_projects/test_tree.png) View.

This project will give you opportunity to work on intellij-pants-plugin and pants.

* Knowledge Prerequisite: Python, Java, IntelliJ
* Mentor: Fedor Korotkov fkorotkov@twitter.com and Tejal Desai tdesai@twitter.com

#### Import Pants Python projects
Pants Plugin cannot import java scala projects. We want to add the functionality to import python projects. This will require you to add necessary apis to pants to get dependencies for the project. This project will require understanding on how python requirements are specified and resolved in pants.
The minimum expectations for the imported project are:
User should be able to navigate through source code.
Clicking on 3rdparty dependency imports should take you the source code of the python library.

* Knowledge Prerequisite: Python, Java, IntelliJ
* Mentor: Fedor Korotkov fkorotkov@twitter.com and Tejal Desai tdesai@twitter.com

#### Pants Plugin Wizard.
IntelliJ provides a wizard to create a new project, easily configure basic dependencies and start working with it right away. Currently we don’t have such integration for the Pants plugin.

[Sample Import Wizard Screen](https://github.com/pantsbuild/intellij-pants-plugin/blob/master/images/intern_projects/import_project_wizard.png)

We want to start with creating a simple wizard for Pants project with just a few basic templates for Java and Scala project. In the wizard a user will be able to choose between types of the project he want to create, configure main class if needed, add some additional dependencies. After everything is configured a project will be created with Build files and targets.
The next step will be to add an ability to create custom templates in your repo. For example here at Twitter we usually create some Thrift services with a common structure and initial configuration. It will be great to be able to create Pants projects for such services just in a few clicks.

* Knowledge Prerequisite: Python, Java, IntelliJ
* Mentor: Fedor Korotkov fkorotkov@twitter.com and Tejal Desai tdesai@twitter.com


### Android Integration Polish
* Brief explanation: Improve Android support
* Expected results: A working app-store app built and deployed by Pants
* Knowledge Prerequisite: Python, Java, Android
* Mentor: Ity Kaul <ity@twitter.com>

### Update the Report Server
* Brief explanation: The Report Server needs improvements and polish
* Expected results: ix the render for payloads; there are broken header/footer windows; make UI match docsite; easily host the docsite locally
* Knowledge Prerequisite: Python, Java, Android
* Mentor: Ity Kaul <ity@twitter.com>

### Ivy Improvements
* Brief explanation: Improve Ivy support and dependency resolution support
* Expected results: add parallel fetch support to ivy and get this posted upstream; replace ivy with ether or some other dep resolver backend
* Knowledge Prerequisite: Python, Java, Android
* Mentor: Ity Kaul <ity@twitter.com>

### Eclipse Integration
* Brief explanation: Add Eclipse integration to Pants
* Expected results: Create a classpath container based on integrating with Pants and a launcher.
* Knowledge Prerequisite: Python, Java, Eclipse
* Mentor: Chris Aniszczyk ([@cra](https://twitter.com/cra))

## [Summingbird](http://github.com/twitter/summingbird)
Summingbird is a library that lets you write MapReduce programs that look like native Scala or Java collection transformations and execute them on a number of well-known distributed MapReduce platforms, including Storm and Scalding.

### Addition of Akka backend for streaming compute
* Brief explanation: Akka(http://akka.io) is a popular open source distributed actor system. Integrating this into Summingbird would increase the range of potential compute platform for users. Making the system more accessible and suitable for more varied tasks.
* Knowledge Prerequisite: Need to know scala (or strong knowledge of Java with some functional programming background). Need to be somewhat familiar with Hadoop.
* Mentor: Oscar Boykin ([@posco](https://github.com/johnynek)) 

### Addition of Samza backend for streaming compute
* Brief explanation: Samza(http://samza.incubator.apache.org/) is a new Apache incubator project allowing compute to be placed between two Kafka streams. Integrating this into Summingbird would increase the range of potential compute platform for users. Making the system more accessible and suitable for more varied tasks.
* Knowledge Prerequisite: Need to know scala (or strong knowledge of Java with some functional programming background). Need to be somewhat familiar with Hadoop, Yarn.
* Mentor: Oscar Boykin ([@posco](https://github.com/johnynek)) or Ian O'Connell ([@0x138](https://github.com/ianoc)) 

### Better Spark Support in Summingbird
* Brief explanation: We currently have an alpha version of Spark support for batch computation. This should be completed along with creating a demo application. After that, we should add a realtime layer using spark-streaming.
* Knowledge Prerequisite: Need to know scala (or strong knowledge of Java with some functional programming background). Need to be somewhat familiar with Spark.
* Mentor: Oscar Boykin ([@posco](https://github.com/johnynek)) or Ian O'Connell ([@0x138](https://github.com/ianoc)) 

### Addition of Tez backend for offline batch compute
* Brief explanation: Tez(http://tez.incubator.apache.org) is a new Apache incubator to generalize and expand the map/reduce model of computation. Summingbird should be able to automatically take advantage of map-reduce-reduce plans, and other optimizations that Tez enables. This should perform better than the existing Hadoop-via-cascading-via-scalding backend that is currently available.
* Knowledge Prerequisite: Need to know scala (or strong knowledge of Java with some functional programming background). Need to be somewhat familiar with Hadoop, Yarn.
* Mentor: Ian O'Connell ([@0x138](https://github.com/ianoc))

### Addition of batch key/value store on Mesos or Yarn
* Brief explanation: Something that is sorely missing from the open source release of scalding is a good batch-writable read-only key-value store to use for batch jobs. This could be something like ElephantDB (https://github.com/nathanmarz/elephantdb) or HBase. Having such a project set up with Summingbird would be a huge coup for the open-source community.
* Knowledge Prerequisite: Need to know scala (or strong knowledge of Java with some functional programming background). Ideally familiar with mesos or yarn, and low latency key-value stores likes HBase or ElephantDB.
* Mentor: Oscar Boykin ([@posco](https://github.com/johnynek)) or Ian O'Connell ([@0x138](https://github.com/ianoc))

## [Scalding](http://github.com/twitter/scalding)

Scalding Twitter's library for programming in scala on Hadoop. It is approachable by new-comers with a fields/Data-frame-like API as well as a type-safe API. There is also a linear algebra API to support working with giant matrices and vectors on Hadoop.

### Apace Tez support for Scalding
* Brief explanation: Cascading 3 supports Apache Tez, which may compete in some workloads with spark. If we update Scalding to use Cascading 3, we should be able to run Scalding on Tez. There are lots of little issues here and a few big ones as some concepts from Hadoop are not present in Tez (the distributed cache changes) and some cascading features are not yet supported.
* Knowledge Prerequisite: Need to know scala (or strong knowledge of Java with some functional programming background). Need to be somewhat familiar with Hadoop. Must be familiar with graphs for modeling flows of computation.
* Mentor: Oscar Boykin [@posco](http://twitter.com/posco)

### Query Optimization in Scalding
* Right now, Scalding has some optimizations that it can do because it can see the types of the data and functions. Those optimizations are baked into how the graph is produced. This project would instead create an AST in the Typed-API of scalding, and only just before running would we do a global optimization to produce the most optimal cascading plan. This work can leverage existing code created for summingbird to optimize this graphs.
* Knowledge Prerequisite: Need to know scala (or strong knowledge of Java with some functional programming background). Need to be somewhat familiar with Hadoop. Must be familiar with graphs for modeling flows of computation.
* Mentor: Oscar Boykin [@posco](http://twitter.com/posco)