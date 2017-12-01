### Sys.CaptureScreenshot
> Method within UnityEngine.Sys class

	public static void CaptureScreenshot (MonoBehaviour instance)
	public static void CaptureScreenshot (MonoBehaviour instance, string path)
	public static void CaptureScreenshot (MonoBehaviour instance, string path, bool openDirectory)
#### Description
The 'Sys.CaptureScreenshot' method is used to save a screenshot to a specified path. (Path must include file name and '.png' extension.)
If the path argument is empty, screenshots will be saved to the default path of: `Application.persistentDataPath + "/" + Application.productName+ "/Screenshots/" + System.DateTime.Now.ToString("MMddyyyy - hhmmss") + ".png"`
A notable benefit of using `Sys.CaptureScreenshot` as opposed to `Application.CaptureScreenshot` is the ability to specify the path the image will be saved and file name of the image.
##### PARAMETERS:
###### _instance_ - the instance calling the CaptureScreenshot method. (Use 'this' by default)
###### _path_ - the path to save screenshot as png file.
###### _openDirectory_ - if true, the saved png's containing directory will be opened in File Explorer(Desktop Only).

##### USEAGE:
	using System.Collections;
	using UnityEngine;
	public class Example : MonoBehaviour {
	    void Start () {
			//This will save a screenshot to the Sys default path
			Sys.CaptureScreenshot(this);
			//This saves a screenshot to any given path (must end with .png file extension)
			Sys.CaptureScreenshot(this, "Path/To/Screenshots/SomeScreenshot.png");
			//This does the same as the above method, but will open containing directory in File Explorer
			Sys.CaptureScreenshot(this, "Path_To_Screenshots/SomeScreenshot.png", true);
	    }

	}
__________________________________________________________________________________________

### Sys.LoadImageAtPath
> Method within UnityEngine.Sys class

	public static Texture2D LoadImageAtPath(string path) 
#### Description
'Sys.LoadImageAtPath' loads an image from a specified path and returns it as Texture2D.
##### PARAMETERS:
###### path - the path (with file name and extension) containing the desired png image.

##### USEAGE:
	using System.Collections;
	using UnityEngine;
	public class Example : MonoBehaviour {
		public Texture2D tex;
	    void Start () {
			//Casts 'SomeImage.png' image into 'tex' (Texture2D) variable.
			tex = Sys.LoadImageAtPath("Path_To_Image/SomeImage.png");
	    }

	}
__________________________________________________________________________________________
