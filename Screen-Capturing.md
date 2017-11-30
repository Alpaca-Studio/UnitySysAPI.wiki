	public static void CaptureScreenshot (MonoBehaviour instance)
		-Saves a screenshot to default location: Application.persistentDataPath + "/" + Application.productName+ "/Screenshots/" + System.DateTime.Now.ToString("MMddyyyy - hhmmss") + ".png"
		PARAMETERS:
			instance - the instance calling the CaptureScreenshot method. Use 'this' by default.
		USEAGE:
			Sys.CaptureScreenshot(this);
	__________________________________________________________________________________________	
	public static void CaptureScreenshot (MonoBehaviour instance, string path,)
		-Saves a screenshot to a specified path. (Path must include file name and '.png' extension.)
		PARAMETERS:
			instance - the instance calling the CaptureScreenshot method. Use 'this' by default.
			path - the path to save screenshot as png file.
		USEAGE:
			Sys.CaptureScreenshot(this, "Path_To_Screenshots/SomeScreenshot.png");
	__________________________________________________________________________________________	
	public static void CaptureScreenshot (MonoBehaviour instance, string path, bool openDirectory)
		-Saves a screenshot to a specified path then opens the png image upon save. (Path must include file name and '.png' extension.)
		PARAMETERS:
			instance - the instance calling the CaptureScreenshot method. Use 'this' by default.
			path - the path to save screenshot as png file.
			openDirectory - if true, the saved png will open with the systems default image viewer (Desktop Only).
		USEAGE:
			Sys.CaptureScreenshot(this, "Path_To_Screenshots/SomeScreenshot.png", true);
	__________________________________________________________________________________________
	public static Texture2D ScreenToTexture2D ()
		-Captures and returns screenshot as Texture2D. (Not Recommended - Bugged)
		USEAGE:
			public Texture2D tex;
				tex = Sys.ScreenToTexture2D();
	__________________________________________________________________________________________	
	public static Texture2D LoadImageAtPath(string path)
		-Loads an image from a specified path and returns it as Texture2D.
		PARAMETERS:
			path - the path containing the desired png image.
		USEAGE:
			public Texture2D tex;
				tex = Sys.LoadImageAtPath("Path_To_Image/SomeImage.png");
	__________________________________________________________________________________________