Welcome to the BasicScriptingLanguage wiki!

#Purpose
The *BasicScriptingLanguage* was created to provide a quick, dirty, yet simple way to extend your C# applications without having to add code on, recompile, release, update, etc. The language's main intention being using these scripts to help root and install roms onto Android phones (each Android phone will have a script that pertains to it). Thus, the BasicScriptingLanguage was born.

#Creating
*BasicScriptFiles* have a header ( `#BasicScriptFile` ) at the beginning that distinguishes them from normal text files. So in theory, you could create your scripts in Notepad, save them as .txt's, and run them as follows. But I recommend using the format, .bsl, to provide support for the editor's functionality.

##Hello World Script
    #BasicScriptFile

    echo|"Hello world!"

    wait

That's it! This writes "Hello world!" to the standard output. For more information, see the Script Examples page and the Command Reference page.

#Implementing
So you've created your first script and you're ready to implement it into your program! It's as easy as (optional, compiling the dll from source) adding a reference to the DLL, adding some using statements, and then calling just one line of code

`BasicScriptingLanguage.BasicScriptFile.ExecuteScript("HelloWorld.bsl");`

That's it! The interpreter takes care of the rest. For more information and an in-depth implementation guide, see the Implementing BasicScriptingLanguage page