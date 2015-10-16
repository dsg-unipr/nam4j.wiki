**NAM4J** middleware is a Java implementation of **Networked Autonomic Machine (NAM)** framework. Such a system aims at the convergence between Mobile Cloud Computing and Autonomic Computing.
The project is carried on as a collaboration between the Distributed Systems Group of the University of Parma and the IMT Institute for Advanced Studies of Lucca.

Before starting using NAM4J, you should read about NAM framework to fully understand what it can do. Please refer to one of our research papers, such as [this](http://www.sciencedirect.com/science/article/pii/S1569190X15000799) or [this](http://dsg.ce.unipr.it/userfiles/file/publications/2014/paper4PAD2014.pdf). Consider that the middleware is consistently improved, so information related to it provided by papers are outdated. Therefore, refer to the papers for NAM, and to the Git wiki for NAM4J.

## NAM Overview

In a NAM network, each device can host one or more NAMs. Roughly, a NAM is a container of data and computational entities. More specifically, a NAM includes Functional Modules (FMs) each including Services. A Service is the actual computation performer and a FM is a mere Service aggregator. For example, you can think of a face detection FM whose Services implement different techniques. The NAM can access Services through the FM to which they are bound.
FMs and Services can be offloaded through NAM peers in a network for several reasons, being performance improvement and battery preservation the main ones.

Before starting coding hints, a few features of NAM4J are reported. For a comprehensive description please check our most recent [paper](http://www.sciencedirect.com/science/article/pii/S1569190X15000799). In the following, only the main aspects related to Mobile Cloud Computing (MCC) are described.

## NAM4J migration for MCC applications

In a NAM network peers have a list of **it.unipr.ce.dsg.nam4j.impl.mobility.utils.ConversationItem** objects, each representing a mobility action occurring between peers. Such an object includes a unique random key and is used to store data regarding the action, such as its type (COPY, MIGRATION, OFFLOAD, GO or BACK), the id of the item to be transferred, the contact address of the partner peer and its platform, and more. Such an object is necessary in that each action is composed of asynchronous messages exchanged based on a protocol that allows nodes to request all missing dependencies for the item that has to be migrated, the item itself and possibly its state. Thus, each peer can hold multiple conversations with different peers at the same time.

Currently supported mobility actions are COPY and MIGRATE (described in the following).

In order for migration to work properly, each FM and Service has to be described by a XML file whose name is the identifier of the item itself. Such a file has the structure presented in listing 3 for an item whose id is TextParserService. The latter is a simple Service available in it.unipr.ce.dsg.examples.migration package whose purpose is to parse a text file and display the 5 most used words.

The XML file root element is lib and includes the following children.

1. info contains general information regarding the item
   * **id** represents the unique identifier of the item and it must be equal to the item file name and XML file with no extension (i.e., an item having id TextParserService is a file called TextParserService.jar and the XML file is TextParserService.xml); 
   * **version** is the version of the item (peers can request specific versions of item); 
   * **type** is either FM or SERVICE and is used by the library to manage it upon receiving (e.g., Services are bound to a Functional Module, so the system will try to perform such a binding before starting a Service execution); 
   * **main** is the main class of the item and the client will call its constructor when receiving the item

2. **functional_module** is an element that must be added only to XML files describing Services. Such an element describes the version and the identifier of the Functional Module to which the Service is bound. 

3. **dependency** is a descriptor for items necessary to the execution of the item to be migrated. In the example, the item requires version 1.7.1 or newer. If the client does not have it, the file will be sent before the item itself. Upon receiving, the client will add it to class path if the item is a FM or a library. The item type is specified by the dependency_type element which takes one of the following values: INFO, RESOURCE, LIB, FM. NAM Services do not depend on other Services, therefore the associated type is not defined. If a dependency is a Functional Module, do not specify its associated info file as another dependence, in that the system does it for you when you specify its type as FM. Add a dependency element to the XML file for each dependency. 

4. **file** is the name of a file required for the execution. In the example is the text file that will be parsed by the Service. Add a file element to the XML file for each required file.

5. **requirements** is the list of minimum system specifications necessary for the execution. 
   * **cores** is the number of processing units 
   * **clock** is the minimum processor clock 
   * **ram** is the minimum required memory 
   * **storage** is the minimum required storage space 
   * **network** is set to true if the item requires network access, false otherwise 
   * **location** is set to true if the item requires location info (i.e., it requires the availability of a location sensor), false otherwise 
   * **camera** is set to true if the item requires the availability of a camera, false otherwise

You can add your own requirements and edit i**t.unipr.ce.dsg.nam4j.impl.mobility.xmlparser.SAXHandler** class, which parses the XML file, and **it.unipr.ce.dsg.nam4j.impl.mobility.utils.MobilityUtils.decideWhetherToAcceptMobilityRequest()** method which checks for minimum requirements availability.

NAM4J supports state migration through serialization. Both **FunctionalModule** and **Service** abstract classes include an abstract **Runnable** class - namely **FunctionalModuleRunnable** and **ServiceRunnable** - whose code is executed by the item and whose state can be migrated. Java threads cannot be serialized, thus state migration requires serializing such a Runnable, migrating it, deserializing it, creating a new thread and passing it the deserialized object. The provided Runnable includes 4 methods which manage such a life cycle (start, stop, suspend, resume) and 2 methods the programmer is required to override - if necessary - to save and retrieve non-serializable Java objects (saveState and restoreState).

For example, when a peer wants to start the execution of a Service, ServiceRunnable’s start method is called. If after some time the peer wants to migrate the execution to another peer, it calls ServiceRunnable’s saveState and suspend methods. Then all necessary items are migrated with the state.

    Service s = new MyService();
    MyFunctionalModule fm = new MyFunctionalModule(myNam); // FM to which the Service has to be bound
    s.setFunctionalModule(fm);
    s.getServiceRunnable().start();
    // . . .
    s.getServiceRunnable().saveState();
    s.getServiceRunnable().suspend();

_Listing 1: Service execution starting and suspension_

The receiving peer adds all items to the class path, binds the Service to the proper FM and calls **ServiceRunnable**'s **restoreState** and **resume** methods. Such methods do all the work related to the state deserialization, creation of the new thread and execution recovering. Note that when the execution restarts, the run method starts from the beginning, so state recovery only works if the programmer keeps the definitions of all variables whose state has to be saved outside of such a method or properly overrides the Runnable’s restoreState method.

Continue the tutorial for a detailed explanation on how to develop FMs, Services and leverage NAM4J's MCC support through code and state offloading.

    Service s = (Service) deserializedState;
    SAXHandler infoFmHandler = MobilityUtils.parseXMLFile(functionalModuleId, this.nam);
    String fmCompleteMainClassName = infoFmHandler.getLibraryInformation().getMainClass();
    							
    FunctionalModule fm = MobilityUtils.addServiceToFm(s, functionalModuleId, this.nam, fmCompleteMainClassName);
    s.setFunctionalModule(fm);
    
    // Resuming the service execution
    s.getServiceRunnable().restoreState();
    s.getServiceRunnable().resume();

_Listing 2: Resuming a Service execution_

    <?xml version="1.0" encoding="UTF-8"?>
    <lib>
    	<info>
    		<!-- Library id -->
    		<id>TextParserService</id>
    		
    		<!-- Library version -->
    		<version>1.0</version>
    		
    		<!-- Library type -->
    		<type>SERVICE</type>
    		
    		<!-- Complete name of the library's main class -->
    		<main>it.unipr.ce.dsg.examples.migration.TextParserService</main>
    	</info>
    	
    	<!-- Functional Module to which the service has to be added -->
    	<functional_module>
    		<functional_module_version>1.0</functional_module_version>
    		<functional_module_id>TestFunctionalModule</functional_module_id>
    	</functional_module>
    	
    	<!-- List of dependencies - add a <dependency> element for each one -->
    	<dependency>
    		<dependency_type>LIB</dependency_type>
    		<dependency_version>1.7.1</dependency_version>
    		<dependency_id>gson</dependency_id>
    	</dependency>
    	<dependency>
    		<dependency_type>FM</dependency_type>
    		<dependency_version>1.0</dependency_version>
    		<dependency_id>MyFunctionalModule</dependency_id>
    	</dependency>
    	
    	<!-- List of files representing resources that have to be migrated - add a <file> element for each one -->
    	<file>
    	    <file_id>romeo_and_juliet.txt</file_id>
    	</file>
    	
    	<!-- Minimum requirements -->
    	<requirements>
    		<cores>1</cores>
    		<clock>300</clock>
    		<ram>50</ram>
    		<storage>1</storage>
    		<network>false</network>
    		<location>false</location>
    		<camera>false</camera>
    	</requirements>
    </lib>

_Listing 3: example of a XML info file_

## Mobility actions

The COPY action happens when a peer (client) asks for an item (a Functional Module or a Service) to another peer in the network (server). No state is transferred and the server keeps the migrated items and continues to use them. The client generates a random key, creates a new **ConversationItem** object and stores it in its conversations list. Then, it sends a **RequestCopyMessage** to the server, specifying the key. Messages are exchanged using **[Sip2Peer](http://dsg.ce.unipr.it/?q=node/41)**. The server generates a related **ConversationItem**, sets the received key as the conversation identifier and stores the object in its conversations list. Thus, both peers use the same key to identify the conversation they are having. The server checks for the availability of the requested item and, if it is not available, it answers with an **ItemNotAvailableMessage** message, otherwise with a **RequestItemAnswerMessage** message which includes the list of dependencies for the item. Dependencies are libraries, files and minimum system specification required for the execution.

The server sets the **RequestItemAnswerMessage** message content by parsing the info file associated to the requested item. If the item is a Service and the bound Functional Module is set in the XML file, there is no need to add the XML file describing such a Functional Module to the item’s XML file in the the middleware does that for you. For the COPY mobility action, minimum system requirements are not checked in that we suppose that nodes asking for items know they can execute them. When the client receives an answer message, it checks for missing dependencies and, if any is missing, it sends a **RequestDependenciesMessage** message with such a list to the server. Otherwise, it checks for the info file describing the item availability. If it is not available, the client sends a **AllDependenciesAreAvailableMessage** message, otherwise it sends an **InfoFileIsAvailableMessage** message to the server.

When the server receives a **RequestDependenciesMessage** message, it sends all requested items to the client. Each file is divided in _chunks_, each sent as a **DependencyChunk** message. When the client has received all chunks for a certain file such chunks are re-ordered, the file is rebuilt from them and is added to the class path at runtime. When the client has received all dependencies it checks for the info file describing the item availability. If it is not available, the client sends a **AllDependenciesAreAvailableMessage** message, otherwise it sends an **InfoFileIsAvailableMessage** message to the server.

When the server receives an **AllDependenciesAreAvailableMessage** message it sends the info file describing the item as a set of **InfoFileChunk** messages.

When the client has received the info file, it sends an **InfoFileIsAvailableMessage** message to the server. Finally, when the latter receives such a message, it sends the requested item as a set of **ItemChunk** messages. When the client has received all chunks, the file is rebuilt, added to the class path and its type is retrieved from the info file. The client sends an **ItemIsAvailableMessage** message to the server to notify the end of the conversation. Both peers remove the associated **ConversationItem** from the list of conversations and store the ids of the item and the partner in a proper list which as attribute of **NetworkedAutonomicMachine** class. Such a list allows keeping track of all received/sent items and the associated partners. If the item is a Service, the Functional Module’s name to which it has to be bound is retrieved from the info file and such a module’s execution starts. Then the Service is added to the class path, bound to the Functional Module and started as well. If instead the item is a Functional Module, its execution starts after it has been added to the class path.

The MIGRATE mobility action happens when a peer (server) is executing an item (a Functional Module or a Service), and after some time tries to send it to another peer in the network (client) together with the execution state. The message exchange described  for the COPY action is the same, but when the client has received the item, it waits for the execution state. The server sends it when the **ItemIsAvailableMessage** message has been received. The state is divided in chunks which are sent as a set of **StateChunk** messages.