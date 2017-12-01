### Installing the Sys API
The easiest and by far the fastest method would be to head over to [**Downloads**]() and download the latest _.unitypackage_ file. Alternatively you could unzip the source into your unity project's directory. In this guide we're going to cover installing via _.unitypackage_ file.

First you will need to open a project in Unity. In this example we created a new project named _Sys API Test_

![](https://github.com/Alpaca-Studio/UnitySysAPI/blob/master/Documentation/Images/UnityNewProject.png)

After you have your Unity project loaded, download and open the latest [Sys API Unity Package](https://github.com/Alpaca-Studio/UnitySysAPI/tree/master/Downloads) in File Explorer.

![](https://github.com/Alpaca-Studio/UnitySysAPI/blob/master/Documentation/Images/DLandOpen.png)

Next just drag and drop the unity package file into your project. Once it decompresses click 'Import' and your done!

![](https://github.com/Alpaca-Studio/UnitySysAPI/blob/master/Documentation/Images/InstallPackage.gif)

Now would be an ideal time to check out the [_Scripting Library_](https://github.com/Alpaca-Studio/UnitySysAPI/wiki/Scripting-API) to see all the methods available in the Sys class.
__________

### Updating the Sys API
Updating the API is relatively simple. You could keep downloading the latest unity package and syncing the files, but we created an editor script to make updating even easier. Here's a good step by step guide taken from the Read Me:

> In the _Sys API_ source package is two c# scripts that handle updating the API via the unity editor.
> To update the Sys API navigate to _‘Tools/SysAPI/Options’_ or alternatively press __Control+W__ to open the Sys Options editor window.
> ![1.gif](https://github.com/Alpaca-Studio/UnitySysAPI/blob/master/Documentation/Images/1.gif)

> You will see a new window appear that looks something like this:
> ![2.png](https://github.com/Alpaca-Studio/UnitySysAPI/blob/master/Documentation/Images/2.png)

> The options window contains three buttons: __Check For Updates; Force Update;__ and __Example__. Pressing _‘Check for Updates’_ will check your version versus the latest version of the Sys API. If you have the latest version you will receive this message:
> ![3.png](https://github.com/Alpaca-Studio/UnitySysAPI/blob/master/Documentation/Images/3.png)

> If there is an update available the newest _SYS_MASTER.cs_ will be downloaded and saved to _‘/Assets/Plugins/SysAPI/SYS_MASTER.cs’_. After updating this message will display in the console:
> ![4.png](https://github.com/Alpaca-Studio/UnitySysAPI/blob/master/DocumentationImages/4.png)  
> If somehow _SYS_MASTER.cs_ becomes corrupted you can press the _‘Force Update’_ button to grab the latest update from the server.

> Lastly, pressing _‘Example’_ will generate a new game object named **_SYS_** and attach _Sys_API_CSharp_Example.cs_ and _Sys_API_JS_Example.js_ scripts (same as the _'SYS'_ object in the _Example.unity_ scene).
