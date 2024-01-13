This guide will walk you through the process of getting Gum up and running and adding a new screen to an existing `MeadowGum` application. We will add a screen that creates a NES style name entry window, in the same style of: 

![Ultima_Quest_of_the_Avatar_-_NES_-_Name_Entry](https://github.com/KallDrexx/MeadowGum/assets/139393/520d45aa-01b1-45c3-aec2-b57e7cff5025)


At the end of this series you should have an understanding of
* Installing and running the Gum tool
* The basic concepts of Gum and how to use them in the Meadow context
* How to create a functional screen that can be used on a Project Lab v3.

This tutorial is meant to give a quick understanding of the gum tool, and more complete information is available in [the official Gum docs](https://docs.flatredball.com/gum/).

**Note:** The gum tool only supports windows at this time.

# Initial Setup

## Code

In this tutorial we will modify the demo project that's included in this project's repository.  So the first thing we need to do is clone the code from this repository.

**Note:** it is important to check out the repository with submodules.  Likewise, any time the repository is pulled it is important that submodules are updated as part of the pull. This is because we reference Gum via git submodules at the current time.

The MeadowGum solution has the following notable projects:
* `MeadowGum.Core` - Main library that all MeadowGum projects reference
* `MeadowGum.ScratchPad.Common` - Shared library for the demo logic. Most UI elements and logic are defined in here
* `MeadowGum.ScratchPad.Monogame` - Monogame based executable project to run the demo project on a PC. Used for quick testing and iteration.
* `MeadowGum.ScratchPad.ProjectLab3` - Project which deploys and executes the demo project onto a Meadow ProjectLab v3.

You can verify everything works by running the `MeadowGum.ScratchPad.Monogame` project on your PC. This application uses the arrow keys for navigation and interactivity.

## Gum Tool

To run the gum tool, XNA 4.0 needs to be installed. It can be downloaded [directly from Microsoft's download page](https://www.microsoft.com/en-us/download/details.aspx?id=20914).

Once installed the Gum tool can either be run from source, or have prebuilt binaries downloaded. If running from source it can be loaded in visual studio via the f `MeadowGum/Gum/Gum.sln` file. Prebuilt binaries [can be downloaded from the Gum docs site](https://files.flatredball.com/content/Tools/Gum/Gum.zip).  

# Exploring the Gum Project

Open the Gum tool and go to `File -> Load Project`.  Select the `MeadowGum/MeadowGum.ScratchPad.Common/Gumlayouts/layouts.gumx`. This file contains all the defined resources and setting for our demo project.  In the tree view you will see all elements of the current project.

![image](https://github.com/KallDrexx/MeadowGum/assets/139393/e3d5ae4f-4569-4909-a37f-fa87c0d67579)

These element categories are:
* Standard - A set of standard UI elements that are the basic building blocks of user interfaces.
 * **Only** `Text`, `Sprite`, `Container`, and `ColoredRectangle` standard elements are supported in a meadow context
* Components - A predefined configuration of one or more standard elements. This provides a re-usable set of elements that can be replicated in one or more screens.
* Screens - A screen is a holistic (and usually independent) user interface.

Clicking on any screen, component, or standard element will select that item. Upon selection, the UI will update to show a preview of that element, any defined states, and that element's properties.  For example: 

![image](https://github.com/KallDrexx/MeadowGum/assets/139393/62cfd69a-b814-4107-8412-d91b0e262a63)

**Note:** Text sizing is not accurate in the preview pane from a Meadow perspective. This is because Gum relies on normal computer fonts for text and the Meadow uses custom-defined monospace fonts that are non-resizable. So while the Gum tool shows a mostly accurate representation of how the screen will look, it will not be exact when text elements are included.

# Adding the keyboard screen

We can add our new screen by right clicking `Screen` in the tree view and selecting `Add Screen`. In the popup give it the name `NameEntry` and click `Ok`. This automatically adds an empty screen and selects it

![image](https://github.com/KallDrexx/MeadowGum/assets/139393/1022f1d8-e0e4-4db3-9f48-2105bbbff4a9)

Next we can add the demo's standard background to the screen by dragging the background component from the tree view into the new screen.

![tutorial-01](https://github.com/KallDrexx/MeadowGum/assets/139393/61b62f79-9e7b-4f63-ba68-da2c726b1f9e)

Lets provide some text into our screen so users know which screen they are on, so do the same with the `ScreenLabel` component. This component is a text label that's automatically set up to be positioned in the top right corner, in the same way other screen labels appear.  We can then change the `Text` property of the `ScreenLabelInstance` that was created to be the text we want to display.

![tutorial-02](https://github.com/KallDrexx/MeadowGum/assets/139393/05919cf3-36bb-406c-8cfa-2ec903b78c77)

# Code Generation

Underneath the preview section is a set of tabs, one of which is labelled `Code`. 

![image](https://github.com/KallDrexx/MeadowGum/assets/139393/e8d67e45-ed0a-43cd-b1b2-79e0dd1c2637)

This tab has two purposes:
1. It allows previewing the code that was generated by the automatic code generation for the selected item. 
2. Setting the project wide code generation settings, including when to perform code generation (manual vs automatically).

Since this project is set to generate code automatically on property change, this means it should have automatically generated the code for our screen. If you switch back to your IDE and look at the `MeadowGum.ScratchPad.Common/Screens` folder you should now see two new files, `NameEntryRuntime.cs` and `NameEntryRuntime.Generated.cs`. These files contain the code that will contain UI elements and custom logic for them.

![image](https://github.com/KallDrexx/MeadowGum/assets/139393/02dbb728-e960-424d-a8c3-5e3a52abef2a)

Opening `NameEntryRuntime.Generated.cs` file will show the exact same code the Gum tool showed in the preview.  Specifically, it instantiates the background and screen label components, applies their default values (including the name we gave the screen label), and a declaration we can use to add custom initialization logic after all UI elements have been set up. This file should not be manually edited, as the Gum tool will replace its contents when any property of any UI element in the screen is changed.

Likewise the `NameEntryRuntime.cs` was created but will never be touched again by the Gum tool. This file is where we will write all custom logic for our interface.  

You can see that the `NameEntryRuntime` class inherits from `MeadowGumScreen`. This is a base class for the `MeadowGum` framework which handles rendering. To fix the compile errors and make our screen usable, we need to implement the `public override Task<MeadowGumScreen?> RunAsync(CancellationToken cancellationToken)` abstract method.

This function will be executed by the `MeadowGumScreenManager`. When this method returns, the return value is either the next `MeadowGumScreen` implementation the framework should display, or `null` to say that the `MeadowGumScreenManager` should exit (normally meaning the application is done).  

For now, we don't want any functionality except to display the screen and sit there. So we can implement this method with the following code:

```csharp
    public override async Task<MeadowGumScreen?> RunAsync(CancellationToken cancellationToken)
    {
        Render();

        while (true)
        {
            await Task.Delay(1000, cancellationToken);
        }
    }
```

# Adding to the main menu

While we've added logic to render the screen, we haven't given the application any way to actually activate our screen. 

To do that we need to add a new button to the main menu. In the gum tool, expand the `Screens -> MainMenu` tree view item, then drag the `Components -> SpriteButton` component into the `ButtonContainer`.

![tutorial-03](https://github.com/KallDrexx/MeadowGum/assets/139393/dfdcab09-7565-4456-8af5-2a86256c1790)

The `ButtonContainer` is just a standard container element that allows vertically stacking UI elements with spacing in between. You may notice that the button is left aligned. We need to fix that by changing two properties:
* `X Units` should be set to `Pixels from Right`
  * This tell Gum we want the origin of this button to be `X` units from the right of the container
* `X Origin` should be set to `Right`
  * This tells Gum we want the origin of the button to be the right most part of the component.

![tutorial-04](https://github.com/KallDrexx/MeadowGum/assets/139393/0e65e872-eac3-47dd-863b-feb897c20fb9)

Now that we have a button, we need to update the label of the button and give the button's instance a suitable name. The `Name` property is important, as the element will contain that same name in the generated C# code.

![tutorial-05](https://github.com/KallDrexx/MeadowGum/assets/139393/b7bfbb8e-7c5a-435f-8251-7c70b004b5b7)

Finally, we need to update the main menu screen's UI logic to transition to this screen. In the `MeadowGum.ScratchPad.Common/Screens/MainMenuRuntime.cs` file we can add the following code inside `RunAsync()`:

```csharp
if (_buttons[_selectedIndex] == NameEntryButton)
{
    return new SplashScreenRuntime
    {
        TitleText = "Name Entry Demo",
        DescriptionText = "Tutorial for creating a name entry screen",
        NextScreen = () => new NameEntryRuntime(),
    };
}
```

This code checks if the currently selected button is the `NameEntryButton` we created, and if so it returns an instance of the splash screen with information about the screen we will transition to.  The splash screen takes a function that will create our `NameEntryRuntime` and automatically execute it.  

We can verify this works by running the `MeadowGum.ScratchPad.Monogame` project.


![tutorial-06](https://github.com/KallDrexx/MeadowGum/assets/139393/20591499-2819-480e-a8c2-3c7b4603c689)
