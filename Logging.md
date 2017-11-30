	public static void Log(string message)
		-Sends a debug message to the Sys.Log that can be exported to a text file when 'SaveLog()' is called.
		PARAMETERS:
			message - the debug message to be displayed in the exported Sys.Log file.
		USEAGE:
			Sys.Log("This is a test!");
	_________________________________________________________________________________________	
	public static void Log(string message, bool showInConsole)
		-Sends a debug message to the Sys.Log that can be exported to a text file when 'SaveLog()' is called.
		-When showInConsole is true the debug message will be appear debug to console (via 'Debug.Log' method).
		PARAMETERS:
			message - the debug message to be displayed in the exported Sys.Log file.
			showInConsole - if true, the Sys.Log message will also be send to the console via Debug.Log method.
		USEAGE:
			Sys.Log("This is a test!" , true);
	__________________________________________________________________________________________
	public static void ClearLog()
		-Clears the Sys.Log cache.
		USEAGE:
			Sys.ClearLog();
	__________________________________________________________________________________________
	public static void SaveLog()
		-Saves Sys.Log data to default location: ' Application.persistentDataPath + "/" + Application.productName + "/Logs/SysLog.txt" '.
		USEAGE:
			Sys.SaveLog();
	__________________________________________________________________________________________
	public static void SaveLog(string path)
		-Saves Sys.Log data to a specified path.
		PARAMETERS:
			path - desired path to save the Sys.Log as a text file.
		USEAGE:
			Sys.SaveLog("Path_To_Log_File/SysLog.txt");
	__________________________________________________________________________________________	
	public static void SaveLog(string path, bool openDirectory)
		-Saves Sys.Log data to a specified path then opens file directory upon save.
		PARAMETERS:
			path - desired path to save the Sys.Log as a text file.
			openDirectory - if true, File Explorer will open the containing folder of your saved file (Desktop Only).
		USEAGE:
			Sys.SaveLog("Path_To_Log_File/SysLog.txt", true);
	__________________________________________________________________________________________