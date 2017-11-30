	public static void SaveDataToFile(string path, string[] data)
		-Saves string array to a specified path. (Path must include file name and extension.)
		-Alternatively, 'Sys.SaveFile(string path, string[] data)' will perfrom the same operation.
		PARAMETERS:
			path - desired path to save the text file.
			data - the string array to be saved to text file.
		USEAGE:
			public string[] data = new string[]{"a","b","c"};
				Sys.SaveDataToFile("Path_To_Text_File/SomeFile.txt", data);
	__________________________________________________________________________________________	
	public static void SaveDataToFile(string path, string[] data, bool openDirectory)
		-Saves string array to a specified path then opens file directory upon save. (Path must include file name and extension.)
		-Alternatively, 'Sys.SaveFile(string path, string[] data, bool openDirectory)' will perfrom the same operation.
		PARAMETERS:
			path - desired path to save the text file.
			data - the string array to be saved to text file.
			openDirectory - if true, File Explorer will open the containing folder of your saved file (Desktop Only).
		USEAGE:
			public string[] data = new string[]{"a","b","c"};
				Sys.SaveDataToFile("Path_To_Text_File/SomeFile.txt", data, true);	
	__________________________________________________________________________________________
	public static string[] LoadDataFromFile (string path)
		-Loads data from a specified path and returns it as a string array. (Path must include file name and extension.)
		-Alternatively, 'Sys.ReadFile(string path)' will perfrom the same operation.
		PARAMETERS:
			path - path containing text file to be read and cast to an array of strings.
		USEAGE:
			public string[] data;
				data = Sys.LoadDataFromFile("Path_To_Text_File/SomeFile.txt");
	__________________________________________________________________________________________	
	public static List<string> LoadDataFromFile (string path)
		-Loads data from a specified path and returns it as a list of strings. (Path must include file name and extension.)
		-Alternatively, 'Sys.ReadFile(string path)' will perfrom the same operation.
		PARAMETERS:
			path - path containing text file to be read and cast to list of strings.
		USEAGE:
			public List<string> data;
				data = Sys.LoadDataFromFile("Path_To_Text_File/SomeFile.txt");
	__________________________________________________________________________________________
