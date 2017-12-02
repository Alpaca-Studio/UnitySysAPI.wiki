## Unique Identifier Generation Methods
_NOTE: Methods listed here are expieremental and may or may not be fully functional._
### Sys.GenerateUniqueID (Functional)
> Method within UnityEngine.Sys class

	public static string GenerateUniqueID(int length) 
#### Description
Returns a randomly-generated identification code of any given length. The unique id will only contain lowercase letters and numbers at this time.
##### PARAMETERS:
###### _length_ - the length of the unique id code to be randomly generated.

##### USEAGE:
	using System.Collections;
	using UnityEngine;
	public class Example : MonoBehaviour {
	    string sessionID;
		void Start () {
			//This generates a unique id with a length of 27 characters and returns it to the sessionID variable.
			sessionID = Sys.GenerateUniqueID(27);
	    }

	}
__________________________________________________________________________________________
### Sys.URLAntiCache
> Method within UnityEngine.Sys class

	public static string URLAntiCache()
#### Description
The _URLAntiCache_ method is used to append a time stamp to the end of URLs in order to prevent cache downloads. When called the method returns an argument as a string. The method is a short hand version of this: `"?t="+System.DateTime.Now.ToString("MMddyyyyhhmmss")`

##### USEAGE:
	using System.Collections;
	using UnityEngine;
	public class Example : MonoBehaviour {
	    void Start () {
		Application.OpenURL("http://alpaca.studio"+Sys.URLAntiCache());
	    }

	}
__________________________________________________________________________________________