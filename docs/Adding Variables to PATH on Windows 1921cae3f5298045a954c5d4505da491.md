# Adding Variables to PATH on Windows

Created by: Zara Ahmad-Post
Created time: February 5, 2025 6:18 PM
Tags: How To, Windows

Often, when installing developer software or tools in our environment, we need to make sure that our operating system knows where the binaries live in our file system so that we can use the commands associated with those tools. 

For example, when we install Docker on our machines, we need to ensure that PowerShell or the command prompt are able to locate the binary that runs the “docker” commands. 

To do this, we need to add Docker to our PATH. PATH is a variable that is known by our system that helps our OS locate specific binaries. We can append any value we want to or need to to our PATH. 

🚨Caution: we only want to append to our existing PATH. Overwriting the PATH entirely will mean that our OS doesn’t know where critical operating system binaries live! 

To update your PATH on Windows, follow these instructions: 

1. Open Start Search and search for Control Panel
2. Click on Advanced System Settings
3. Click on “Environment Variables”
    
    ![System Settings.png](https://github.com/MIS547-Fall-2025/Assignment-1/blob/main/img/System%20Settings.png)
    
4. In the “System Variables” section, locate “Path” and click edit. 
    
    ![Finding the Path Variable.png](https://github.com/MIS547-Fall-2025/Assignment-1/blob/main/img/Finding%20the%20Path%20Variable.png)
    
5. In the “Edit environment variable” UI, click “New” to add the new path. Enter the path to your Docker binary. It should be: `C:\Program Files\Docker` but it may be different depending on your installation.

 

![Adding variables to path.png](https://github.com/MIS547-Fall-2025/Assignment-1/blob/main/img/Adding%20variables%20to%20path.png)

6. Click OK to exit the dialog box. Click OK on all remaining dialog boxes.
7. Once the Control Panel dialog is saved, restart PowerShell or the Command Prompt. You may need to restart your machine to ensure changes take effect.
