There are two ways 1) Pre-compiled binary , 2) Compiling source code

## Pre-compiled binary
Prerequisites: JDK1.8+, bash

Steps:

1. Download the pre-compiled msocket jar from [Link](https://github.com/ayadavumass/Downloads/raw/master/msocket.jar)


2. A brief description of the  sample server and client example is as follows. In the example a server, using MSocket, starts behind NAT and waits for clients to connect to it. The client in the example connects to the server, which is behind NAT, and both the server and the client exchange hello world messages 10 times and then close their respective sockets.

3. To run the sample server and client example, open two terminal tabs and go inside the directory that contains the downloaded `msocket.jar`.

4. In the first tab, start the server following these steps.

    `mkdir server`

    `cd server`

    Download the sample test server from [Server](https://github.com/ayadavumass/Downloads/blob/master/SampleTestCode/TestMSocketServer.java) in the `server` directory.

     Compile `TestMSocketServer.java`
     
     `javac -cp ../msocket.jar TestMSocketServer.java`
     
     Run `TestMSocketServer`
      
    `java -cp ../msocket.jar:. TestMSocketServer myTestServer`

    `myTestServer` argument is the name of the server. This can be any name and it should be unique. On starting the server the following lines should be printed.

    `Starting a server with name myTestServer`

    `Listening for incoming connections`

5. In the second tab, start the client following these steps.
    
    `mkdir client`
    
    `cd client`

    Download the sample test client from [Client] (https://github.com/ayadavumass/Downloads/blob/master/SampleTestCode/TestMSocketClient.java) in the `client` directory.

    Compile `TestMSocketClient.java`
    
    `javac -cp ../msocket.jar TestMSocketClient.java`

    Run `TestMSocketClient`
    
    `java -cp ../msocket.jar:. TestMSocketClient myTestServer`

    `myTestServer` argument is the name of the server to connect to.

6. Both the server and the client applications exchange hello word messages 10 times and then close their respective sockets. On completion, the `TestMSocketServer` prints `Server application complete` and `TestMSocketClient` prints `Client application complete`.

7. The above steps run both the server and the client on the same machine, but the server and the client applications can be run on different machines using the same steps.

## Compiling source code
Prerequisites: JDK1.8+, bash, git, ant

Steps:

1. Clone the GNS repository that contains msocket code.

    `git clone https://github.com/MobilityFirst/GNS`

2. Go to the GNS top level directory that contains `build.xml` file and compile the source using the following commands sequentially.

    `ant clean`

    `ant jar`

3. Further instructions are similar to the **Pre-compiled binary** case.