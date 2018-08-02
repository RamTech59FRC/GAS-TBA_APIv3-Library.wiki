# Google Apps Script - The Blue Alliance APIv3 Library Wiki
##### Table of Contents
* [Installation](#installation)
  * [Library Installation](#1-library-installation)
  * [Copying to Script](#2-copying-to-script)
* [Functions](#functions)
  * [TBA API Functions](#tba-api-functions)
  * [Readable Functions](#readable-functions)
* [Credits](#credits)

## Installation
There are two methods to install The Blue Alliance APIv3 Library (TBAv3 Lib) for Google Apps Script (GAS):
 
	1. Creating a standalone script in GAS and using it as a library. 
	2. Copying the TBAv3 Lib into the script that you are using

To make these installs simple, we will be using [Google Apps Script GitHub Assistant](https://chrome.google.com/webstore/detail/google-apps-script-github/lfjcgcmkmjjlieihflfhjopckgpelofo) to copy your personal fork into your project. This will also ensure that you can keep an up to date copy pending any changes to the script library.

<p align="center">[[/Images/Install_1/1.PNG]]</p>
	
#### 1. Library Installation
This installation will allow you to install the code in one place and use it in numerous amount of scripts with little to no effort. It will also allow you to update the script in one place instead of tracking down the multiple installs.

First fork this repo to your personal account. Then install the Chrome Github Extension (mentioned above) and sign in with your credentials. This will allow you to copy any repo to your google script and similarly push any changes you make.

<p align="center">[[/Images/Install_1/2.PNG]]</p>

Next, navigate to [Google Apps Script](https://www.google.com/script/start/) and create a script. This will create a standalone script, meaning the script that is not tied to a document. 

<p align="center">[[/Images/Install_1/3.PNG]]</p>

On the navigation bar, you will see the option to select a repo, push, pull, and select which branch to manipulate. Here you will select the TBAv3 Lib and pull it to your script. 

<p align="center">[[/Images/Install_1/4.PNG]]</p>

Once you have done that, you will need to navigate to the Other Functions file and input your TBA API Auth Key where it says YOUR-KEY in the getKey\_() function. 

<p align="center">[[/Images/Install_1/5.PNG]]</p>

Now you will be able to use this library on any project that you create that needs to use information from The Blue Alliance. You must save a version of your script in order to use it as a library.

To use your new script, navigate to the Project Properties tab on your script and copy the Project Key. 

<p align="center">[[/Images/Install_1/6.PNG]]</p>

Then navigate to your script that you want to use the TBAv3 Lib in, and click on the Libraries tab under Resources. It will ask you for a Library key and you will paste the Project Key there. 

<p align="center">[[/Images/Install_1/7.PNG]]</p>

Now you will be able to call any function in the TBAv3 Lib within the script itself. This is done by calling the Library Name followed by the Function Name. You can see an example below.

` TBA_api.status(); `

To call TBAv3 Lib functions from inside a Spreadsheet you need to use the Lib_Func function. You must provide the Library Name, the Function Name, and any extra arguments that the function will take.*

\* Doing it this way will not show you the documentation for each function.

Copy the Lib_Func function from below and post it into your script bound to your sheet. This will allow you to call the TBAv3 Lib from the spreadsheet that you want to use. 

<details>
 <summary>LIB_FUNC</summary>

```js
function LIB_FUNC(libraryName, functionName) {
  var result;
  var lib = this[libraryName];
  var extraArgs = [];

  if (lib) {
    var func = lib[functionName];

    if (func) {
      if (arguments.length > 2) {
        extraArgs = Array.apply(null, arguments).slice(2);
      }

      result = func.apply(this, extraArgs);
    } else {
      throw "No such function: " + functionName;
    }
  } else {
    throw "No such library: " + libraryName;
  }

  return result;
}
```

Credit: [Joe Lynch's Answer - Stack Overflow](https://stackoverflow.com/questions/10759296/calling-a-google-app-script-library-from-a-google-spreadsheet-cell)</details><br>

You can see an example below.

` LIB_FUNC("TBA_api", "status") ` 


#### 2. Copying to Script
This installation, unlike the first one, is only useful for purposes where the script is being used for a single project. 

To install this Library, navigate to the spreadsheet you want to use for your project. Then follow the same steps as the Library Install to copy the code to your new script. From there you can use the code by calling the functions like any other custom function. 


***
## Functions
Below is a list of all the functions that are a part of the TBAv3 Lib. This library included the functions to get raw data straight from The Blue Alliance along with some useful views of certain data. If you feel like something should be added or improved please submit an issue detailing what you would like to see.

***
### TBA API Functions
Below are links to each of The Blue Alliance Function Headers that link to JSDoc detailing what each function does.

[**District Functions**](https://github.com/RamTech59FRC/GAS-TBA_APIv3-Library/wiki/District-Functions)

[**Event Functions**](https://github.com/RamTech59FRC/GAS-TBA_APIv3-Library/wiki/Event-Functions)

[**Match Functions**](https://github.com/RamTech59FRC/GAS-TBA_APIv3-Library/wiki/Match-Functions)

[**Other Functions**](https://github.com/RamTech59FRC/GAS-TBA_APIv3-Library/wiki/Other-Functions)

[**Team Functions**](https://github.com/RamTech59FRC/GAS-TBA_APIv3-Library/wiki/Team-Functions)

***
### Readable Functions
Below are links to the different readable functions that are available in the library.

[**Match Breakdown**](https://github.com/RamTech59FRC/GAS-TBA_APIv3-Library/wiki/Match-Breakdown)

[**Event Rankings**](https://github.com/RamTech59FRC/GAS-TBA_APIv3-Library/wiki/Event-Rankings)

[**Event Schedule**](https://github.com/RamTech59FRC/GAS-TBA_APIv3-Library/wiki/Event-Schedule)

***
## Credits
Import JSON into Google Sheets, this library adds various ImportJSON functions to your spreadsheet<br> 

[**ImportJSON by Brad Jasper and Trevor Lohrbeer**](https://github.com/bradjasper/ImportJSON)