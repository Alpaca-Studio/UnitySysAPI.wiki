## Unique Identifier Generation Methods
> NOTE: Methods listed here are expieremental and may or may not be fully functional.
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

### 
> Method within UnityEngine.Sys class

	public static void 
#### Description

##### PARAMETERS:
###### __ -
###### __ -

##### USEAGE:
	using System.Collections;
	using UnityEngine;
	public class Example : MonoBehaviour {
	    void Start () {

	    }

	}
__________________________________________________________________________________________