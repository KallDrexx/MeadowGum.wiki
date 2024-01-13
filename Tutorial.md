This guide will walk you through the process of getting Gum up and running and adding a new screen to an existing `MeadowGum` application.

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



