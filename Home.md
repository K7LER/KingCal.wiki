# King Calendar Components for Delphi 
Release v2.0 06/28/2018

***

## INTRODUCTION

King Calendar is a calendar component for Delphi developed by Mark Lussier and
his company AppVision. The component originated originated in Delphi 1.x, then 
was updated to Delphi 2.x and 3.x. 

As Mark moved on from active development, the components became abandoned.
Lance Rasmussen from CDE Software in Seattle has actively updated the component
to the newer Delphi versions and in June 2018, received the permission from Mark
to move the component set to open source and place in source control.

The initial distribution will be for Delphi 10.2 Tokyo. Later, older IDE's will
be added. 

If you wish to contribute source code improvements, please contact Lance Rasmussen
with the source changes.

## Screen Shots

[[https://github.com/K7LER/KingCal/blob/master/screenshots/demo.png|alt=KingCalDemo]]
[[https://github.com/K7LER/KingCal/blob/master/screenshots/dragdrop.png|alt=DragDrop]]
[[https://github.com/K7LER/KingCal/blob/master/screenshots/navigational.png|alt=Navigation]]
[[https://github.com/K7LER/KingCal/blob/master/screenshots/spinnercombolabels.png|alt=spinnercombolabels]]
[[https://github.com/K7LER/KingCal/blob/master/screenshots/popup.png.png|alt=popup]]

## INSTALLING KING CALENDAR

### Delphi 10.2 Tokyo Instructions

1. Using GitHub, download the project to the desired folder or download the ZIP archive and extract to the desired folder.
Open the IDE and go to Tools > Options > Delphi Options > Library
1. For 32 bit - Add the LIB25x32\RELEASE directory (or LIB25x32\DEBUG) to the Library Path
1. For 64 bit - Add the LIB25x64\RELEASE directory (or LIB25x64\DEBUG) to the Library Path
1. Add the SOURCE directory to the Browsing path. Close the Options.
1. Open the KingCalD102All.groupproj project group.
1. Change the Release of the runtime package to 32 bit and to either Release or Debug mode depending on your preference based in step 1.
1. Compile the non-DCL package.
1. Change the Release of the designtime package to 32 bit and to either Release or Debug mode depending on your preference based in step 1.
1. Compile the designtime package.
1. Right-click on the designtime package and select install.
1. Change the Release of the runtime package to 64 bit and to either Release or Debug mode depending on your preference based in step 1.
1. Compile the runtime package.

## REMOVING KING CALENDAR

### Delphi 10.2 Tokyo Instructions
 
To un-install the KingCalendar Components from the Delphi IDE perform the
following steps.

1. Use Options |Install Components... Select KINGCAL from the list box on the
   left.. Clik the Remove Button.. Click Ok.
2. Remove the KingCal directory.

## UPDATES

The project and updates are currently maintained in Github at:
[https://github.com/K7LER/KingCal](https://github.com/K7LER/KingCal)

## SUPPORT

There is no official support of the component. If you have questions or wish to contribute
code updates, please contact Lance Rasmussen at lancerasmussen@gmail.com

