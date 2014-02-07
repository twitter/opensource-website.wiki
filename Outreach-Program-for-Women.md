http://gnome.org/opw/

## Information for Applicants
These ideas were contributed by our developers and our community, they are only meant to be a starting point. If you wish to submit a proposal based on these ideas, you may wish to contact the developers and find out more about the particular suggestion you're looking at.

## Accepted Projects

TODO

## Adding a Proposal
Please follow this template:

* Brief explanation:
* Expected results:
* Knowledge Prerequisite:
* Mentor:

When adding an idea to this section, please try to include the following data.

If you are not a developer but have a good idea for a proposal, get in contact with relevant developers first or @TwitterOSS.

# Project Ideas

## [Mesos](http://mesos.apache.org)

### Port Framework to Mesos
* Brief explanation: Includes porting a framework to Mesos, and improving relevant documentation with the assistance of a mentor and by understanding existing frameworks. Icecream (https://github.com/icecc/icecream) is a candidate framework, but others will be considered.
* Knowledge Prerequisite: C++
* Mentor: Ben Mahler ([@bmahler](https://twitter.com/bmahler)) 

### Slave Unregistration
* Brief explanation: Add the ability to kill a slave and have it drain all tasks rather than leave things running underneath it: https://issues.apache.org/jira/browse/MESOS-544
* Knowledge Prerequisite: C++
* Mentor: Ben Mahler ([@bmahler](https://twitter.com/bmahler)) 

### Executor Health Checking
* Brief explanation: Add a mechanism for health checking executors, there were some design questions here into how add generic health checking mechanism for frameworks / executors / tasks, so this may not be the best project: https://issues.apache.org/jira/browse/MESOS-540
* Knowledge Prerequisite: C++
* Mentor: Ben Mahler ([@bmahler](https://twitter.com/bmahler)) 

### Implement io::write (asynchronous write)
* Brief explanation: We have primitives to perform asynchronous reads, io::read, but no primitive for performing asynchronous writes. This can also be implemented on top of libev and would be an interesting little project for a student to expose them to asynchronous programming.
* Knowledge Prerequisite: C++
* Mentor: Jie Yu ([@jie_yu](https://twitter.com/jie_yu))

### Mesos CLI improvements
* Brief explanation: Add new functionality to the Mesos CLI to make developers lives easier.
* Knowledge Prerequisite: C++
* Mentor: Benjamin Hindman ([@benh](https://twitter.com/benh)) 

### Mesos Website and Getting Started Experience
 * Clean up and help improve the 'Getting Started' page, running in different environments
 * Automate the building of the website/documentation with each release
 * Possibly adding a Vagrantfile to the repo to help improve experience
 * Knowledge Prerequisite: Some Ruby (for website), and ability to pick up Mesos
 * Mentor: Vinod Kone (@vinodkone)

### Mesos Documentation, Tutorials, and Support
 * Create one or two tutorials that walk users through end-to-end running frameworks on Mesos
 * May be in the form of screencasts (video), or in written form
 * Participate in Mesos community mailing lists to help field community questions
 * Knowledge prereq: An interest and ability to pick up Mesos
 * Mentor: Dave Lester (@davelester)

## [Aurora](http://aurora.incubator.apache.org)

### Aurora CLI Improvements
* Add new functionality to the Aurora client CLI to make programmers lives
  easier.
* Knowledge prereq: Python
* Mentor: Mark Chu-Carroll (@MarkCC)

### Aurora Configuration Documentation
* Add documentation for the Pystachio framework used for managing
 configurations in Aurora.
* Knowledge prereq: Python (weak)
* Mentor: Mark Chu-Carroll (@MarkCC)

### Aurora Analytics
* Add code to gather centralized statistics about how people use Aurora/Mesos,
 and build tools to analyze it.
* Knowledge prereq: Java/Python.
* Mentor: Mark Chu-Carroll (@MarkCC)

### Aurora/Mesos Client Generalization
* Aurora provides an interface to scheduling, running, and monitoring
  commands on a Mesos cluster. Other frameworks besides Aurora provide
  similar capabilities for some key functions. A general command client 
  could abstract details of specific frameworks, and provide these functions
  for all frameworks.
* Knowledge prereq: Java/C++
* Mentor: Mark Chu-Carroll (@MarkCC)