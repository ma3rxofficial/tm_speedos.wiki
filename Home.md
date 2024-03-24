## Overview

SpeedOS has an API that is automatically loaded in to every program when being run as a SpeedOS program. It allows you to do things such as change the title bar colours, access the global file system, close the program and shutdown the computer (which is sandboxed by default).

To use **SpeedOS API** just put *loader*(from `SpeedAPI/loader`) to your application path. Then, put this in *first lines* of your code:
```
os.loadAPI("loader")
SpeedOS = loader.OS()
```
Now, you can use **SpeedOS API**!

## How SpeedOS Programs Run

*While not essential, it's probably best to understand how programs are run in SpeedOS and the sandboxed environment they run in. If you don't need to know or already know, skip to the next section.*

Every program is run in it's own environment, you can't access other programs, the global file system or control the computer by default. When you call a function such as os.shutdown the program is terminated, but the computer does not shutdown. In the case of the file system, to prevent programs breaking using ```fs.open('/important_file', 'r')``` will open a file within the program's bundle. The program's bundle is the folder in which the icon, startup and other files live. Any temporary, settings or simliar files should go within this folder, so use fs.open. However, if you want to access, for example, the Documents folder you need to use the SpeedOS.FS API (described below).

**When using any of the SpeedOS APIs always wrap an if statement, such as the one below, around the call to prevent crashes on non-SpeedOS systems**
```
if SpeedOS then
    fs = SpeedOS.FS
end
```
## API Functions/Variables

**Note: In SpeedOS the British version of colour is always used (not color)!**

- ToolBarColour
- ToolBarTextColour
- OpenFile
- Helpers
- Settings
- Version
- Reboot (alias: Restart)
- Shutdown
- Clipboard
- FS
- OSRun
- Shell
- ProgramLocation
- CanClose
- Close
- Run
- LoadAPI
- LoadFile
- IO

Each function/variable has it's own section below.

**All paths in the SpeedOS API (unless noted) are global paths, not program relative paths!**

### ToolBarColour

Changes the background colour of the tool (menu/active programs) bar. Place this at the very top of your program.

Usage:

	if SpeedOS then
		SpeedOS.ToolBarColour = colours.grey
	end
		
*Programs that use this: Files, Sketch, LuaIDE, Shell & more.*

### ToolBarTextColour

Changes the text colour of the tool (menu/active programs) bar. Place this at the very top of your program.

Usage:

	if SpeedOS then
		SpeedOS.ToolBarTextColour = colours.white
	end
		
*Programs that use this: Files, Sketch, LuaIDE, Shell & more.*

### OpenFile

Opens the file or shortcut at a given path in the default editor/viewer. If the path is a program the program will be launched. There is an optional second parameter which allows you to pass arguments (as a table) if the file is a program.

Usage:

	if SpeedOS then
		SpeedOS.OpenFile('/License')
	end
		
*Programs that use this: Files & About SpeedOS.*

### Helpers

A general library of helper functions, these are heavily used by SpeedOS. A few of the functions are implimented natively in the SpeedOS API.

Usage:

Open */System/API/Helpers* to view the available functions.
		
*Programs that use this: SpeedOS Core.*

### Settings

Allows you to read and write system settings such as the desktop colour.

Current settings:
- ComputerName (string)
- DesktopColour (colour)
- UseAnimations (boolean)

Usage:

	if SpeedOS then
		SpeedOS.Settings.SetValue('DesktopColour', colours.red)
		SpeedOS.Settings.GetValues('UseAnimations')
	end

Open */System/API/Settings* for more information.
		
*Programs that use this: Settings.*

### Version

Returns the version of SpeedOS (e.g. v1.0.0).

Usage:

	if SpeedOS then
		print(SpeedOS.Version)
	end
		
*Programs that use this: About SpeedOS.*

### Reboot (or Restart)

Reboots the computer. If there are programs open the are refusing to close a window will ask the user if they want to continue.

Usage:

	if SpeedOS then
		SpeedOS.Reboot()
	end
		
*Programs that use this: Update SpeedOS.*

### Shutdown

Shuts the computer down. If there are programs open the are refusing to close a window will ask the user if they want to continue.

Usage:

	if SpeedOS then
		SpeedOS.Shutdown()
	end

### Clipboard

A global clipboard API. The clipboard data IS shared amongst other programs allowing the user to copy data between programs.

Usage:

	if SpeedOS then
		SpeedOS.Clipboard.Empty()
		SpeedOS.Clipboard.isEmpty()
		SpeedOS.Clipboard.Copy(clipboardData, 'datatype') //leaving data type blank will set it to 'generic'
		SpeedOS.Clipboard.Type //(string) use this to check the data type before pasting
		SpeedOS.Clipboard.Paste()
	end


Open */System/API/Clipboard* for more information.
		
*Programs that use this: Files, Sketch.*

### FS

Allows you to access the global file system. Acts identically to normal fs API.

Usage:

	if SpeedOS then
		_fs = SpeedOS.FS
		_fs.open('.version', 'r')
		_fs.read()
		_fs.close()
	end
	
If all your files are in the global file system then place this at the top of your code:

	if SpeedOS then
		fs = SpeedOS.FS
	end
		
*Programs that use this: App Store, LuaIDE, Shell, Sketch, Transmit, Files & more.*

### OSRun

A global version of os.run. If you need to use os.run on a global file, this is for you. Otherwise just use os.run.

Usage:

	if SpeedOS then
		SpeedOS.OSRun(getfenv(), '/System/main.lua')
	end
	


### Shell


A global version of the shell API. If you need to use shell on a global file, this is for you. Otherwise just use shell.

Usage:

	if SpeedOS then
		shell.run('clear')
	end
	

### ProgramLocation

Returns the global path of your program.

Usage:

	if SpeedOS then
		SpeedOS.ProgramLocation
	end
	

### CanClose

Allows you to block your program from being closed (for unedited work, etc). This is called everytime the user tries to close the program.

To prevent closing:


	--put this at the top of your code (before your main function)
	if SpeedOS then
		SpeedOS.CanClose = function()
			if modified then
				return false
			else
				return true
			end
		end
	end
	
If all your files are in the global file system then place this at the top of your code:

	if SpeedOS then
		fs = SpeedOS.FS
	end
		
*Programs that use this: Sketch*

### Close

Closes your program, will not call CanClose.

Usage:

	if SpeedOS then
		SpeedOS.Close()
	end
	
*Programs that use this: Sketch, Unpackager*

### Run

Runs a program at the given path. Allows you to pass arguments as extra parameters

Usage:

	if SpeedOS then
		SpeedOS.Run('/exampleprogram', 'arg1', 'arg2')
	end
	
*Programs that use this: Files*


### LoadAPI


A global version of os.loadAPI. If you need to use os.loadAPI on a global file, this is for you. Otherwise just use os.loadAPI.

Usage:

	if SpeedOS then
		SpeedOS.LoadAPI('/System/API/Drawing.lua')
	end
	
*Programs that use this: Files, About SpeedOS, Settings & more*
	

### LoadFile


A global version of loadfile. If you need to use loadfile on a global file, this is for you. Otherwise just use loadfile.

Usage:

	if SpeedOS then
		SpeedOS.LoadFile('/System/API/Drawing.lua')
	end
	
*Programs that use this: LuaIDE, Shell, Unpackager & more*

### IO


A global version of the io API. If you need to use io on a global file, this is for you. Otherwise just use io.

Usage:

	if SpeedOS then
		local f = SpeedOS.IO.open('/myfile', "r")
	end
	
If all your files are global use this:

	if SpeedOS then
		io = SpeedOS.IO
	end
	
*Programs that use this: LuaIDE, Sketch, Shell*
	

### RequestRunAtStartup

Asks the user if they'd like to run your program at startup. This is run asynchronously, you will not know when what the click. They can select 'Never Ask', so they will not always see the window.

Usage:

	if SpeedOS then
		SpeedOS.RequestRunAtStartup()
	end
	
*Programs that use this: Ultimate Door Lock


### DoesRunAtStartup

Returns true if your program will run at startup.

Usage:

	if SpeedOS and SpeedOS.DoesRunAtStartup() then
	        --Runs at startup
	end
	
*Programs that use this: Ultimate Door Lock
