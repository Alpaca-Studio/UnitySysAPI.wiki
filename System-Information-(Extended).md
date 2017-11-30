	public static void SaveSystemInfo (string path)
		-Saves UnityEngine.SystemInfo data to a neatly formated text file at a specified path. (Path must include file name and extension.)
		PARAMETERS:
			path - the path to save UnityEngine.SystemInfo as a formatted text file.
		USEAGE:
			Sys.SaveSystemInfo("Path_To_Save/SystemInfo.txt");
	__________________________________________________________________________________________
	public static void SaveSystemInfo (string path, bool openDirectory)
		-Saves UnityEngine.SystemInfo data to a neatly formated text file at a specified path then opens file directory upon save. (Path must include file name and extension.)
		PARAMETERS:
			path - the path to save UnityEngine.SystemInfo as a formatted text file.
			openDirectory - if true, File Explorer will open the containing folder of your saved file (Desktop Only).
		USEAGE:
			Sys.SaveSystemInfo("Path_To_Save/SystemInfo.txt", true);
	__________________________________________________________________________________________	
	public static List<string> GetSystemInfo ()
		-Returns formatted UnityEngine.SystemInfo to a list of strings.
		USEAGE:
			public List<string> systemInfo;
				systemInfo = Sys.GetSystemInfo();
	__________________________________________________________________________________________
