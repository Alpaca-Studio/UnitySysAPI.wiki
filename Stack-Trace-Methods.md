### Sys.GetLine
> Method within UnityEngine.Sys class

	public static int GetLine() 
#### Description
The 'GetLine' method is used to enhance debugging alongside the 'Log' methods. When called 'GetLine' returns the current line number (as int) it is called from.

##### USEAGE:
	using System.Collections;
	using UnityEngine;
	public class Example : MonoBehaviour {
	    void Start () {
	        Sys.Log("This is a test. Here is the line number: " + Sys.GetLine());
	    }

	}
__________________________________________________________________________________________
### Sys.GetErrorStackTrace
> Method within UnityEngine.Sys class

	public static string GetErrorStackTrace() 
#### Description
This method is used for Sys debugging. 'GetErrorStackTrace' returns a basic Error trace in the Sys Error Message format. See [_Error Coding and Formatting_](https://github.com/Alpaca-Studio/UnitySysAPI/wiki/Contributing-to-the-Sys-API#error-coding-and-formatting).

##### USEAGE:
	using System.Collections;
	using UnityEngine;
	public class Example : MonoBehaviour {
	    void Start () {
		Sys.LogError("[Sys API] ERROR002: Path or File not specified. " + Sys.GetErrorStackTrace());
	    }

	}
__________________________________________________________________________________________
### Sys.GetStackTrace
> Method within UnityEngine.Sys class

	public static string GetStackTrace() 
#### Description
This method returns a stack trace similar to unity's debug stack trace. This trace format that it returns is `Method(FileName:LineNumber)`. This gives devs the ability to add stack tracing to exported Sys logs.

##### USEAGE:
	using System.Collections;
	using UnityEngine;
	public class Example : MonoBehaviour {
	    void Start () {
	        Sys.Log("This is an example stack trace! " + Sys.GetStackTrace());
	    }

	}
__________________________________________________________________________________________
### Sys.FormatStackTrace (Experimental)
> Method within UnityEngine.Sys class

	public static string FormatStackTrace(string format) 
#### Description
This allows programmers to format their stack trace output. 
The format must include `{0}`, the identifier for the containing **Method**. 
Then `{1}`, which is the identifier for **File Name**. 
And `{2}`, which is the identifier for the **Line Number**.

The Example method below would display `This is a custom stack trace: In file Example.cs; within method Void Start at 5.`

##### PARAMETERS:
###### _format_ - the format of the returned stack trace.

##### USEAGE:
	using System.Collections;
	using UnityEngine;
	public class Example : MonoBehaviour {
	    void Start () {
	    	Sys.Log("This is a custom stack trace: " + Sys.FormatStackTrace("In file {1}; within method {0} at {2}.");
	    }

	}
__________________________________________________________________________________________
### Sys.FormatStackTrace-Advanced (Experimental)
> Method within UnityEngine.Sys class

	public static string FormatStackTrace(string format, bool getFileName, bool getMethodName, bool getLineNumber) 
#### Description
This variation of 'FormatStackTrace' allows for specific stack tracing. With the option to include/exclude any of the following: _File Name_, _Method Name_, and _Line Number_. You would need to use the formatting (`{0}{1}{2}') like above. However if you choose to exclude a stack trace attribute then the order would change by _-1_. For example, if the default order is:
	0 - Method Name
	1 - File Name
	2 - Line Number
And we wish to exclude The _Method Name_, the File Name would become `{0}` and the Line Number would become `{1}`.
Keeping that in mine the Example method below would display `This is a custom stack trace: In file Example.cs at line 5.`

##### PARAMETERS:
###### _format_ - the format of the returned stack trace.
###### _getFileName_ - when true the file name is appended to the returned format.
###### _getMethodName_ - when true the method name is appended to the returned format.
###### _getLineNumber_ - when true line number is appended to the returned format.

##### USEAGE:
	using System.Collections;
	using UnityEngine;
	public class Example : MonoBehaviour {
	    void Start () {
	    	Sys.Log("This is a custom stack trace: " + Sys.FormatStackTrace("In file {0} at line {1}.", false, true, true);
	    }

	}
__________________________________________________________________________________________