# Install Java using Brew
<img width="855" alt="Screenshot 2024-08-10 at 2 15 11 PM" src="https://github.com/user-attachments/assets/f7ae6f82-3c26-4820-8141-1665432fe4fa">

# Setup JAVA_HOME
1. Open the Terminal application
2. Enter the command:

`` /usr/libexec/java_home -V 
``

  to list the current options for java_home
2a. take note of the version of the virtual machine ("VM") you'll like to set as the default VM
3. Open the file ~/.zshrc in a text editor
4. Add the line:

`` export JAVA_HOME=$(/usr/libexec/java_home -v <version>)
`` 

4a. replace <version> with the version of the VM you'll like to make as the default VM
4b. Add the line:

`` export PATH=$JAVA_HOME/bin:$PATH
``

5. Save and close the file
6. Open the Terminal and run the command 

`` source ~/.zshrc 
``

to apply the changes

7. Check the value of the JAVA_HOME variable with the command:

`` echo $JAVA_HOME 
`` 

# Install Java IDE
Any Java IDE, like [IntelliJ IDEA](https://www.jetbrains.com/idea/)