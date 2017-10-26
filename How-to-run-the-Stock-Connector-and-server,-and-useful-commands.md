# Compiling the files

* Retrieve the files from git
* Load cmd and change the working directory to the location of the files
* Check java is installed (enter "java -version" in your cmd), if not install java
* Enter "set path=%path%;C:\Program Files\Java\jdk1.5.0_09\bin" 
<br /> See [here](https://stackoverflow.com/questions/16137713/how-do-i-run-a-java-program-from-the-command-line-on-windows) for a further example on how to do this
<br /> **IMPORTANT**! "**jdk1.5.0_09**" must be your version of java. 
<br />To check this enter "java -version" in your cmd and look for "_java version "1.8.0_144"_"
<br />^this allows the java compiler to function
* To compile a program enter "javac [program name].java", do this every time the file is modified

# Running the programs
* To run a program AFTER compiling enter "java [program name]"

# Connecting to the server
## Running it locally
* Compile "_STSServer.java_" (javac STSServer.java)
* Run it using "java STSServer"
* **YOU MAY BE PROMPTED TO GRANT ACCESS THROUGH YOUR FIREWALL, THIS IS REQUIRED**
## Finding the IP of the server
* in the cmd enter "ipconfig"
* look for "_ IPv4 Address_"
* Copy this into the stockConnector.java file 
### Examples
          System.out.println("Connecting to " + "**10.5.34.166**" + " on port " + port)
          Socket clientSocket = new Socket("**10.5.34.166**", port)
* In its current state, any instance of the ip must be you local address

# Useful commands
* HELO - a handshake, doesn't do much but it gets a message from the server

# Useful Links
* [Padlet](https://padlet.com/keukpa/SE2)

# Author and suggestions
* Written by Ben
* Feel free to suggest changes/improvements to the wiki