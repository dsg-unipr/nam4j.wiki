For examples on how to code using NAM4J you can refer to **it.unipr.ce.dsg.examples.migration** package. This tutorial describes how to create a NAM and add a very simple FM and Service whose code is included in such a package.

Start by creating a new Java project, copy nam4j jar to the lib directory and add it to the class path.

Create a new class which extends **NetworkedAutonomicMachine**. **NAM** nodes use **[Sip2Peer](http://dsg.ce.unipr.it/?q=node/41)** library to manage communication. To this purpose, the constructor of the class defines an object of a Sip2Peer peer provided by nam4j through **MccNamPeer** class which extends the abstract **NamPeer** class which extends the abstract Sip2Peer Peer class. While **NamPeer** class provides general-purpose methods and attributes to manage the presence of the peer in a network, **MccNamPeer** extends it by adding features necessary to MCC applications, so you must extend the latter. **Sip2Peer** **Peer** class requires a unique key to identify the node in a network and a port to listen for incoming messages. Add code in your class' constructor to randomly generate such variables.

    public class MyNam extends NetworkedAutonomicMachine {
        private MccNamPeer peer;
        public MyNam(String migrationStorePath, String pathConfig) {
            super(migrationStorePath, Platform.DESKTOP);
            
            // Random key
            Key key = new Key((new Random().nextInt()) + “");
            
            Random ran = new Random();
            
            // Random port
            int port = 1024 + ran.nextInt(9999 - 1024);
        
            // Setting the id of the nam for logging purposes
            this.setId("MyNam");
            
            setPeer(new MccNamPeer(pathConfig, key.toString(), key.toString(), port, this));
            
            init();
        }
        
        private void init() {}
        
        public MccNamPeer getPeer() {
            return peer;
        }
        
        public void setPeer(MccNamPeer peer) {
            this.peer = peer;
        }
        
        public static void main(String[] args) {
            if (args.length != 2) {
                System.out.println("Provide 2 params, the config file path and where to store received items");
            } else {
                S2PMigrationTestNam s2PMigrationTestNam = new S2PMigrationTestNam(args[1], args[0]);
            }
        }
    }

_Listing 1: a basic yet fully-functional NAM peer_

Add a main method that allows the user to insert 2 parameters:

1. the path to the **Sip2Peer** node config file - such a file includes default configuration info, such as the bootstrap address in a P2P network (you can use _peer.cfg_ provided in config directory) ;

2. the path where to store received files .

Also notice that the **NetworkedAutonomicMachine** constructor (executed through _super_ calling) requires the path where to store received files and a **Platform** object describing the NAM's type as parameters. Use **Platform.DESKTOP** for desktop nodes and **Platform.ANDROID** for mobile nodes. **Platform** is an _enum_ defined in the **NetworkedAutonomicMachine** class.

    public class MyFunctionalModule extends FunctionalModule implements Serializable {
        
        private static final long serialVersionUID = -5131949252622985694L;
        private FunctionalModuleRunnable functionalModuleRunnable = null;
        
        public MyFunctionalModule(NetworkedAutonomicMachine nam) {
            super(nam);
            this.setId("myfm");
            this.setName("MyFunctionalModule");
            
            System.out.println("\nI am " + this.getId() + " and I own to " + nam.getId());
            
            // Creating the thread executing the FM code
            functionalModuleRunnable = new FunctionalModuleRunnableImplementation();
        }
        
        @Override
        public FunctionalModuleRunnable getFunctionalModuleRunnable() {
            return this.functionalModuleRunnable;
        }
        
        @Override
        public void addConsumableService(String id, IService service) {}
        
        @Override
        public void addProvidedService(String id, IService service) {}
        
        public class FunctionalModuleRunnableImplementation extends FunctionalModuleRunnable {
            
            public FunctionalModuleRunnableImplementation() {}

            @Override
            public void run() {}
        }
    }

_Listing 2: a basic FM_

To simplify the tutorial description, the code used to test mobility is placed in a method called _init_. Up to this point you have a fully-functional **NAM** node - see listing 1. When importing, **Key** is **it.unipr.ce.dsg.nam4j.impl.mobility.utils.Key** class.
To describe the NAM approach in the simplest way, we can say that a NAM usually includes several FMs each providing a certain functionality. Furthermore, each FM hosts several Services, each implementing such a functionality in a specific way or for a specific purpose. We will now code a very simple FM which hosts a Service.

Create a new class extending **FunctionalModule** and implementing Serializable. The new class inherits a few methods. Notice that **FunctionalModule**'s constructor - called as _super_ - takes a reference to the NAM owning it. However, **FunctionalModule** also provides a no-argument default constructor requiring to later specify the owning NAM. Add an inner class extending **FunctionalModuleRunnable** - see listing 2. As previously described, **FunctionalModuleRunnable** is an object provided by **FunctionalModule** class to support state migration. To keep it simple, we will not add any functionality to the FM and delegate further explanations to the next step: the definition of a Service.

Now we need to define the FM info file which will be used by the NAM node to retrieve all information about it. Create a XML file whose name is the name of the class: _MyFunctionalModule.xml_, and place it in the repository folder. Set the complete main class name to match the package name you specified when creating the class - see listing 3.

    <?xml version="1.0" encoding="UTF-8"?>
    <lib>
        <info>
            <!-- Library id -->
            <id>MyFunctionalModule</id>
            
            <!-- Library version -->
            <version>1.0</version>
            
            <!-- Library type -->
            <type>FM</type>
            
            <!-- Complete name of the library's main class -->
            <main>com.example.MyFunctionalModule</main>
        </info>
    </lib>

_Listing 3: the FM info file_

Now export the **FM** as a jar, name it _MyFunctionalModule.jar_ and place it in the repository folder.

To develop a simple yet interesting example of a **Service** whose state can be migrated, we will implement an _eight-queens-puzzle_ solver. Such is the problem of placing eight chess queens on an 8×8 chessboard so that no two queens threaten each other. Thus, a solution requires that no two queens share the same row, column, or diagonal.

Start by creating a new class extending **Service** and implementing **Serializable** - see listing 4. The result is very similar to listing 3. Notice that Service’s constructor - executed through _super_ - does not take any parameter and thus requires a later specification of the **FunctionalModule** to which the **Service** is bound. As for the **FunctionalModule** class, a constructor taking a FM reference is also provided.

    public class EightQueensProblemService extends Service implements Serializable {
        
        private static final long serialVersionUID = -5870168538989313837L;
        private ServiceRunnableImplementation serviceRunnableImplementation = null;
        
        public EightQueensProblemService() {
            super();
            this.setId("8QueensProblemService");
            this.setName("8QueensProblemService");
            
            // Creating the thread executing the Service code
            serviceRunnableImplementation = new ServiceRunnableImplementation();
        }
        
        @Override
        public ServiceRunnableImplementation getServiceRunnable() {
            return this.serviceRunnableImplementation;
        }
        
        public class ServiceRunnableImplementation extends ServiceRunnable {
        
            public ServiceRunnableImplementation() {}
            
            @Override
            public void run() {}
        }
    }

_Listing 4: a basic Service_

We will now now add some methods to **ServiceRunnableImplementation** used to solve the 8-queens-puzzle - see listing 5. No explanation will be provided on the solving code as it is out of the tutorial's scope. However, the code is easy to understand. The reference code is class **it.unipr.ce.dsg.examples.migration.EightQueensProblemService**.

    public class ServiceRunnableImplementation extends ServiceRunnable {
        
        public ServiceRunnableImplementation() {}
        
        private void clearBoard(byte[][] board) {
            for (int i = 0; i < 8; i ++) {
                for (int j = 0; j < 8; j++)
                    board[i][j] = 0;
                }
            }
            
        private boolean isSolution(byte[][] board) {
            int rowSum = 0, colSum = 0;
            for (int i = 0; i < 8; i++) {
                for (int j = 0;  j < 8; j++) {
                    rowSum += board[i][j];
                    colSum += board[j][i];
                    if (i == 0 || j == 0)
                        if ( !checkDiagonal1(board, i, j) )
                            return false;
                    if (i == 0 || j == 8-1)
                        if ( !checkDiagonal2(board, i, j) )
                            return false;
                }
                if (rowSum > 1 || colSum > 1)
                    return false;
                rowSum = 0;
                colSum = 0;
            }
            return true;
        }
        
        private boolean checkDiagonal1(byte[][] board, int row, int col) {
            int sum = 0, i = row, j = col;
            while (i < 8 && j < 8)
                sum += board[i++][j++];
            return sum <= 1;
        }
        
        private boolean checkDiagonal2(byte[][] board, int row, int col) {
            int sum = 0, i = row, j = col;
            while (i < 8 && j >=0)
                sum += board[i++][j--];
            return sum <= 1;
        }
        
        private void printBoard(byte[][] board) {
            for (int i = 0; i < 8; i++) {
                StringBuilder row = new StringBuilder();
                for (int j = 0;  j < 8; j++) {
                    row.append(board[i][j]);
                    if (j < 7) row.append(" ");
                }
                System.out.println(row.toString());
            }
            System.out.println("\n");
        }
        
        private void setAndCheckBoard(byte[][] board, int... cols) {
            clearBoard(board);
            for (int i = 0; i < 8; i++)
            board[i][cols[i]] = 1;
            if (isSolution(board)) {
                byte[][] solution = new byte[8][8];
                for (int i = 0; i < solution.length; i++)
                    for (int j = 0; j < solution[i].length; j++)
                        solution[i][j] = board[i][j];
                    solutions.add(solution);
                    System.out.println("Found " + solutions.size() + " solutions");
            }
        }
        
        @Override
        public void run() {}
    }

_Listing 5: adding 8-queens-puzzle solving methods to the Service_

Now we will discuss the most important part: the _run_ method implementation - see listing 6. For the state migration to work properly, serialization is used. Thus, you must write your code so that all variables whose values have to be stored are defined outside of the run method. The reason is now detailed. Java threads cannot get serialized, while **Runnable** can. A NAM node which suspends the execution, serializes the **Runnable** object and sends it to another node in the network. Such a node deserializes it, creates a new thread by passing the deserialized object as its parameter and starts such a thread. The latter starts the execution of its run method and therefore, if you defined all variables in the run method, they would get re-initialized to their default values. For the same reason you should avoid using _for_ loops, in that the counter would get re-initialized as well. Even if you stored its current value in a variable defined out of the _run_ method, when the new thread's _for_ loop initialization occurs, its value would get overwritten. Listing 6 uses _while_ loops whose counters are defined out of the _run_ method. Notice that since we are not using _for_ loops, we have to increment counters after each iteration, and re-initialize them when all iterations of the loop end, so that when the containing loop performs the next iteration, the counter starts from 0. _E.g._, consider the innermost loop - L1 - whose counter is _p1_. When the thread starts, its container loop - L2 - is iterating over _o1_ whose value is 0. L1 iterates 8 times and ends. Now L2 increments its counter _o1 = 1_, which is less than 8, so L1 must iterate 8 more times. Thus, _p1_ must be set back to 0. The same occurs for all other loops. All counters are defined out of the _run_ method, so when the object is deserialized they keep their values and all while loops resume executing from the same point they were suspended.

Also, notice the _synchronized_ block. You must include such a block to allow execution suspension. Its condition is managed by suspend and resume methods provided by **Service** class. You just need to add such a block where the execution can be suspended without editing it. The _isSuspended_ method returns the value of a boolean **Service** attribute. The _suspend_ method sets such a value to _true_, causing the execution of the _wait_ method. The _resume_ method sets the value to _false_ and checks if migration occurred. If not, it just calls _notify_ method to wake up the sleeping thread, otherwise it creates a new thread and passes the deserialized object as a parameter as previously described. Such details are completely transparent to the programmer, who just has to add the _synchronized_ method and call _suspend_ and _resume_ when needed.

    public class ServiceRunnableImplementation extends ServiceRunnable {
        private static final long serialVersionUID = -5783852062897237050L;
        byte[][] board = new byte[8][8];		
        private ArrayList<byte[][]> solutions = new ArrayList<>();
        
        // Iteration indexes are defined out of the blocks so they can be serialized and restored
        int i1 = 0, j1 = 0, k1 = 0, l1 = 0, m1 = 0, n1 = 0, o1 = 0, p1 = 0;
        
        @Override
        public void run() {
        
            while(i1 < 7) {
                while(j1 < 8) {
                    while(k1 < 8) {
                        while(l1 < 8) {
                            while(m1 < 8) {
                                while(n1 < 8) {
                                    while(o1 < 8) {
                                        while(p1 < 8) {
                                            setAndCheckBoard(board, new int[]{i1, j1, k1, l1, m1, n1, o1, p1});
                                            p1++;
                                            				
                                            synchronized (this) {
                                                while (isSuspended()) {
                                                    try {
                                                        wait();
                                                    } catch (InterruptedException e) { e.printStackTrace(); }
                                                }
                                            }
                                            					
                                        }
                                        o1++; p1 = 0;
                                    }
                                    n1++; o1 = 0; p1 = 0;
                                }
                                m1++; n1 = 0; o1 = 0; p1 = 0;
                            }
                            l1++; m1 = 0; n1 = 0; o1 = 0; p1 = 0;
                        }
                        k1++; l1 = 0; m1 = 0; n1 = 0; o1 = 0; p1 = 0;
                    }
                    j1++; k1 = 0; l1 = 0; m1 = 0; n1 = 0; o1 = 0; p1 = 0;
                }
                i1++; j1 = 0; k1 = 0; l1 = 0; m1 = 0; n1 = 0; o1 = 0; p1 = 0;
            }
            
            System.out.println("Found " + solutions.size() + " solutions");
            for(int solutionIndex = 0; solutionIndex < solutions.size(); solutionIndex++) {
                System.out.println("Solution " + (solutionIndex + 1));
                printBoard(solutions.get(solutionIndex));
            }
        }
    }

_Listing 6: the Service's run method_

As we did for the **FM**, we need to define the **Service** info file which will be used by the **NAM** node to retrieve all information about it. Create a XML file whose name is the name of the class: **EightQueensProblemService.xml**, and place it in the repository folder. Set the complete main class name to match the package name you specified when creating the class - see listing 7.

    <?xml version="1.0" encoding="UTF-8"?>
    <lib>
        <info>
            <!-- Library id -->
            <id>EightQueensProblemService</id>
            
            <!-- Library version -->
            <version>1.0</version>
            
            <!-- Library type -->
            <type>SERVICE</type>
            
            <!-- Complete name of the library's main class -->
            <main>it.unipr.ce.dsg.examples.migration.EightQueensProblemService</main>
        </info>
        
        <!-- Functional Module to which the service has to be added -->
        <functional_module>
            <functional_module_version>1.0</functional_module_version>
            <functional_module_id>TestFunctionalModule</functional_module_id>
        </functional_module>
    </lib>

_Listing 7: the Service info file_

Now export the **Service** as a jar, name it **EightQueensProblemService.jar** and place it in the repository folder.

Let's go back to **MyNam** class. Such a class will act as a server node. We have to implement the _init_ method to test migration. Before doing it, we will create the client. Create a new class as a copy of **MyNam** - see listing 8. Do not add the _init_ method, instead display its contact information by printing the **MccNamPeer**'s descriptor.

    public class MyNamClient extends NetworkedAutonomicMachine {
        private MccNamPeer peer;
        public MyNamClient(String migrationStorePath, String pathConfig) {
            super(migrationStorePath, Platform.DESKTOP);
            
            // Random key
            Key key = new Key((new Random().nextInt()) + “");
            
            Random ran = new Random();
            
            // Random port
            int port = 1024 + ran.nextInt(9999 - 1024);
            
            // Setting the id of the nam for logging purposes
            this.setId("MyNamClient");
            
            setPeer(new MccNamPeer(pathConfig, key.toString(), key.toString(), port, this));
            
            // Printing the peer’s descriptor
            System.out.println(getPeer().getPeerDescriptor());
        }
        
        public MccNamPeer getPeer() {
            return peer;
        }
        
        public void setPeer(MccNamPeer peer) {
            this.peer = peer;
        }
        
        public static void main(String[] args) {
            if (args.length != 2) {
                System.out.println("Provide 2 params, the config file path and where to store received items");
            } else {
                S2PMigrationTestNam s2PMigrationTestNam = new S2PMigrationTestNam(args[1], args[0]);
            }
        }
    }

_Listing 8: the client NAM peer_

Now edit **MyNam**'s _init_ method so that it asks for the contact address of a client peer. Then it starts executing our **Service** and, after some time, it suspends it and calls _migrateService_ method to send dependencies, code and execution state to the client - see listing 9.

    private void init() {
        System.out.print("Enter contact address: ");
        Scanner scanner = new Scanner(new InputStreamReader(System.in));
        String ca = scanner.nextLine().trim();
        String sId = "EightQueensProblemService";
        
        // Creating the bound FM object
        MyFunctionalModule mfm = new MyFunctionalModule(this);
        
        // Creating the Service
        Service s = new EightQueensProblemService();
        
        // Binding the Service to the FM
        s.setFunctionalModule(mfm);
        
        // Starting the Service execution
        s.getServiceRunnable().start();
        
        // Letting the Service execute for some time
        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) { e.printStackTrace(); }
        
        // Saving the Service execution state
        s.getServiceRunnable().saveState();
        
        // Suspending execution
        s.getServiceRunnable().suspend();
        
        // Starting MIGRATION mobility action
        peer.migrateService(ca, sId, Platform.DESKTOP, Action.MIGRATE, s, MigrationSubject.SERVICE, "1.0", EncryptionAlgorithm.AES_CBC);
    }

_Listing 9: the init method_

The **FM**  and **Service** info files we wrote do not specify any dependency. However, when migrating a Service, nam4j automatically sets the bound **FM** as a dependency. Notice the correct calling sequence: _start_, _saveState_, _suspend_. The service id must be the one specified in the info file which is equal to the jar file name without extension. Before creating the **Service** object, create its bound **FM** object and bind it by calling **Service**'s class _setFunctionalModule_ method.

The last parameter of _migrateService_ method is used to specify whether encryption should be used. NAM4J provides an _enum_ whose values represent the supported symmetric-key ciphers and operation modes. Specifically, DES and AES algorithms are supported, and both can be set to use ECB, CBC, OFB, CFB or CTR operation modes. If you do not want to encrypt transmitted data, use **EncryptionAlgorithm.CLEAR** value. The implementation of security aspects, including Diffie-Hellman key-exchange, can be found in **it.unipr.ce.dsg.nam4j.security** package. Note that the Java Cipher class will generally not allow AES encryption with a key size of more than 128 bits. The apparent reason behind this is that some countries (although increasingly fewer) impose restrictions on the permitted key strength for imported software, thus NAM4J uses 128-bit keys.

If you want to add logging to your application, you can use **it.unipr.ce.dsg.nam4j.impl.logger.NamLogger** class, based on **Log4j2** (http://logging.apache.org/log4j/2.x/), which includes a constant, namely **ENABLED**, to activate/deactivate all log messages at once.

## Running the tutorial code

To run the demonstration you can use ant: 

* export the **NAM**s as 2 separate jar files ;

* create _server_ and _client_ folders ;

* in each folder create _config_, _lib_ and _repository_ subfolders;

* add peer.cfg to config subfolder ;

* add the _nam4j_ jar, the 3 _Sip2Peer_ jars, the _gson_ jar to lib subfolder (you can find Sip2Peer and gson in nam4j lib folder) ;

* add the client and server jars to their respective _lib_ subfolders ;

* add to server's repository subfolder the **FM** and **Service** jars and info files ;

* write the ant _build.xml_ files for the 2 folders remembering to add the **FM** and **Service** jars to the classpath only for the server - see listings 10 and 11;

* run the client with _ant run_ command and copy its contact address when printed ;

* run the server with _ant run_ command and paste the client's contact address.

In the following are 2 examples of ant files for the server and client respectively.

    <?xml version="1.0" encoding="UTF-8" standalone="no"?>
    <project basedir="." default="build" name="nam4j">
        <property environment="env"/>
        <property name="debuglevel" value="source,lines,vars"/>
        <property name="target" value="1.7"/>
        <property name="source" value="1.7"/>
        <path id="classpath">
            <pathelement location="lib/sip2peer/sip.jar"/>
            <pathelement location="lib/sip2peer/server.jar"/>
            <pathelement location="lib/sip2peer/sip2peer-1.1.jar"/>
            <pathelement location="lib/gson.jar"/>
            <pathelement location="lib/nam4j.jar"/>
            <pathelement location="lib/server.jar"/>
            <pathelement location="repository/MyFunctionalModule.jar"/>
            <pathelement location="repository/EightQueensProblemService.jar"/>
        </path>
        <target name="run">
            <java classname="it.unipr.ce.dsg.examples.mobility.MyNam" failonerror="true" fork="yes">
                <arg line="config/peer.cfg repository/"/>
                <classpath refid="classpath"/>
            </java>
        </target>
    </project>

_Listing 10: a sample ant build.xml file for the server NAM_

    <?xml version="1.0" encoding="UTF-8" standalone="no"?>
    <project basedir="." default="build" name="nam4j">
        <property environment="env"/>
        <property name="debuglevel" value="source,lines,vars"/>
        <property name="target" value="1.7"/>
        <property name="source" value="1.7"/>
        <path id="classpath">
            <pathelement location="lib/sip2peer/sip.jar"/>
            <pathelement location="lib/sip2peer/server.jar"/>
            <pathelement location="lib/sip2peer/sip2peer-1.1.jar"/>
            <pathelement location="lib/gson.jar"/>
            <pathelement location="lib/nam4j.jar"/>
            <pathelement location="lib/client.jar"/>
        </path>
        <target name="run">
            <java classname="it.unipr.ce.dsg.examples.mobility.MyNamClient" failonerror="true" fork="yes">
                <arg line="config/peer.cfg repository/"/>
                <classpath refid="classpath"/>
            </java>
        </target>
    </project>

_Listing 11: a sample ant build.xml file for the client NAM_