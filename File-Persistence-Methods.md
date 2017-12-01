### Sys.DirectoryCheck
> Method within UnityEngine.Sys class

	public static bool DirectoryCheck (string path)
	public static bool DirectoryCheck (string path, bool createDirectory)
#### Description
The _path_ argument defines the directory to be checked. If the directory exists _DirectoryCheck()_ will return true, else it will return false.
If the _createDirectory_ argument is true, the given directory will be created if the directory has yet to exist.
##### PARAMETERS:
###### _path_ - the directory to be checked.
###### _createDirectory_ - if true, the directory will be created if it doesn't yet exist.

##### USEAGE:
	using System.Collections;
	using UnityEngine;
	public class Example : MonoBehaviour {
		void Start () {
			//This checks the given directory and returns true/false.
			if(Sys.DirectoryCheck("Path/To/SomeFile")){
				//Do something
			} else {
				//Do something else if directory doesn't exist.
			}
			
			//This checks the given directory and creates the directory if it has yet to exist.
			//This will always return true unless there was an error creating directory.
			if(Sys.DirectoryCheck("Path/To/SomeFile",true)){
				//Do something
			}
	    }

	}
__________________________________________________________________________________________

### Sys.FileCheck
> Method within UnityEngine.Sys class

	public static bool FileCheck (string path)
	public static bool FileCheck (string path, bool createDispose)
	
#### Description
Similar to _DirectoryCheck()_, the _path_ argument defines the file to be checked. If the file exists _FileCheck()_ will return true, else it will return false.
If the _createDispose_ argument is true and the file doesn't yet exist, an empty will be created at the defined location.
##### PARAMETERS:
###### _path_ - the path and file name to be checked.
###### _createDispose_ - if true, an empty file will be created if the file defined by _path_ doesn't yet exist.

##### USEAGE:
	using System.Collections;
	using UnityEngine;
	public class Example : MonoBehaviour {
		void Start () {
			//This checks the given path for the files existence and returns true/false.
			if(Sys.FileCheck("Path/To/SomeFile.txt")){
				//Do something
			} else {
				//Do something else if file doesn't exist.
				//For Example:
					Sys.CreateEmptyFile("Path/To/SomeFile.txt");
			}
			
			//This checks the given directory and creates the directory if it has yet to exist.
			//This will always return true unless there was an error creating directory.
			Sys.FileCheck("Path/To/SomeFile.txt",true);
	    }

	}
__________________________________________________________________________________________

### Sys.CreateEmptyFile
> Method within UnityEngine.Sys class

	public static void CreateEmptyFile(string path)
#### Description
Creates an empty file at a given path. This is the equivalent of using `System.IO.File.Create("Path/To/SomeFile.txt").Dispose();`
##### PARAMETERS:
###### _path_ - path and file name for empty file to be saved.

##### USEAGE:
	using System.Collections;
	using UnityEngine;
	public class Example : MonoBehaviour {
	    void Start () {
			//Creates an empty txt file at Path/To/SomeFile.txt
			Sys.CreateEmptyFile("Path/To/SomeFile.txt");
	    }

	}
__________________________________________________________________________________________

### Sys.SaveDataToFile
> Method within UnityEngine.Sys class

	public static void SaveDataToFile(string path, string[] data)
	public static void SaveDataToFile(string path, string[] data, bool clearOldFiles)
#### Description
Saves string array data to a specified path and deletes existing file data if _clearOldFiles__ is true. (Path must include file name and extension.)
The _clearOldFiles_ argument is a good choice for single session logging.
Alternatively, `Sys.SaveFile` will perform the same operations.
##### PARAMETERS:
###### _path_ - desired path to save the text file
###### _data_ - the string array to be saved to text file.
###### _clearOldFiles_ - if true, the existing file data will be deleted before new data is written.

##### USEAGE:
	using System.Collections;
	using UnityEngine;
	public class Example : MonoBehaviour {
		public string[] data = new string[]{"a","b","c"};
	    void Start () {
			//This method saves your string data to a file
			Sys.SaveDataToFile("Path/To/SomeFile.txt", data);
			//This method also saves your string data to a file, and clears the old file data.
			Sys.SaveDataToFile("Path/To/SomeFile.txt", data, true);
	    }

	}
__________________________________________________________________________________________

### Sys.LoadDataFromFile (string)
> Method within UnityEngine.Sys class

	public static string[] LoadDataFromFile (string path)

#### Description
Loads data from a specified path and returns it as a string array. (Path must include file name and extension.)
Alternatively, `Sys.ReadFile` will perform the same operation.
##### PARAMETERS:
###### _path_ - directory containing file to be read and cast to an array of strings.

##### USEAGE:
	using System.Collections;
	using UnityEngine;
	public class Example : MonoBehaviour {
		public string[] data;
	    void Start () {
			//This casts text from a file into an array of strings.
			data = Sys.LoadDataFromFile("Path/To/SomeFile.txt");
	    }

	}
__________________________________________________________________________________________
### Sys.LoadDataFromFile (List)
> Method within UnityEngine.Sys class

	public static List<string> LoadDataFromFile (string path)
#### Description
Loads data from a specified path and returns it as a list of strings. (Path must include file name and extension.)
Alternatively, `Sys.ReadFile` will perform the same operation.
##### PARAMETERS:
###### _path_ - directory containing text file to be read and cast to list of strings

##### USEAGE:
	using System.Collections;
	using UnityEngine;
	public class Example : MonoBehaviour {
	    public List<string> data;
		void Start () {
			//This casts text from a file into a list of strings.
			data = Sys.LoadDataFromFile("Path/To/SomeFile.txt");
	    }

	}
__________________________________________________________________________________________
