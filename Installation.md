Want to run the bot on your own system? This page will tell you most of what you need to know.

##What you need##

* .net 4.5 framework installed
* Visual Studio 2012 or higher (optional but encouraged)
* Microsoft Sql Server 2008 or higher. This can be on a separate computer but needs to be accessible through the network.

##Config files##
Before you can run or compile the software you need to ensure you create 2 files: `settings.txt` and `connection-strings.config`. There are examples of these files in the `CVChatbot.UI` folder.

If you are running the project in Visual Studio then create these files in the `CVChatbot.UI` folder. VS will automatically include them in the project (though it will be ignored in git) and copied to the bin directory when you compile.

If you are not running VS and have pre-compiled binaries then create the files in the same folder as the exe.

Both files have a `-sample` file to get you started. Copy the sample file, rename, and modify the values as needed.