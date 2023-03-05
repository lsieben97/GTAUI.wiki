> *Note:* this guide assumes you already have a modding environment set up for GTA V.

## Installation

> *Important:* This framework only works with [ScripthookVdotnet](https://github.com/crosire/scripthookvdotnet)

1. Download the latest release of GTAUI from the releases page.
2. Copy the `GTAUI.dll` file to the `scripts` folder located inside the GTA V installation folder.
3. if you want detailed stack traces from the GTAUI source code you can also copy `GTAUI.pdb` to the `scripts` folder as well.
4. In your GTA V mod project add a reference to the `GTAUI.dll` file you copied in step 2.

## Basic setup
The main component of GTAUI is the `UIController` class. It is responsible for controlling all UI displayed by GTAUI.  
The easiest way to setup GTAUI is to call the `UIController.Connect()` method in the constructor of your class inheriting from `GTA.Script`:
```c#
public UITestScript()
{
  UIController.Connect(this);
}
```
You can either store the `UIController` instance returned by the `Connect()` method or call `UIController.GetInstance()` whenever you need it.


## A HelloWorld Example
This is a quick example of a script that shows a fullscreen alert dialog.

```c#
public class HelloWorldScript : Script
{
  public HelloWorldScript()
  {
    UIController.Connect(this);
    
    AlertScreen alertScreen = new AlertScreen("Alert!", "Hello World!", () => { GTA.UI.Notification.Show("Alert acceppted!"); });
    UIController.Register(alertScreen);
    alertScreen.Show();
  }
}
```