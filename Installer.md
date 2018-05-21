## Requirements

* Windows XP or later with .NET 4.0 or greater
* Or alternate OS with latest Mono

## Installation

### Installation by xcopy

All programs are self-contained executables and may be installed by either:

* Copying any of them to a directory in your path and running them from the command line.
* Copying any of them to any directory and executing them using the fully qualified path.

### Installation using the provided `.msi` installer

Running the provided installer will place all programs into the `Program Files (x86)\UberApps` directory by default.

Below are all the dialogs of the `UberApps.msi` setup wizard.
The build tool is a bit primitive so all dialogs are displayed whether they need to be or not.

[[images/Install-01.png]]

The default for the next dialog is only **UberLAME->Sign** checked.
All programs in the suite will be installed regardless of which are checked.

[[images/Install-02.png]]

The below **Signature** is required for signing.

[[images/Install-03.png]]

The default for the next dialog is **V2** which indicates actual `lame.exe` parameters of `-V 2`.

[[images/Install-04.png]]

The default for the next dialog is **unchecked** because this feature requires a web connection.

[[images/Install-05.png]]

The default for the next dialog is **ShortTitle**.
This stragegy will include artist name only when the artist differs from the album artist.

[[images/Install-06.png]]

The default for the next dialog is **Verbose**.
**Advisory** omits track names unless they have issues.

[[images/Install-07.png]]

[[images/Install-08.png]]

After the next dialog, a UAC screen may appear.

[[images/Install-09.png]]

[[images/Install-10.png]]

We're done!

[[images/Install-11.png]]

Checking **UberLAME->Sign** and **UberFLAC->Sign** adds two options to Explorer's context menu:

[[images/Explorer-01.png]]

Choosing **UberLAME->Sign** runs this command prompt:

[[images/RCity-LAME-01.png]]

## Executing

### Using Explorer's right-click menu

The `.msi` installer configures up to four additions to Explorer's right click menu.
The above installion walk-thru only chose two:

[[images/Explorer-01.png]]

Choosing **UberLAME->Sign** runs this command prompt:

[[images/RCity-LAME-01.png]]

### Using the command line

Running directly from a console window provides the greatest flexibility but require the most typing.
See the Home wiki for the available options.

### Using desktop shortcuts

Desktop shortcuts provide a good balance of flexibility and productivity.

1. In Explorer, right click on any of the provided executables and from the **Send to** menu select **Desktop (create shortcut)**.
2. Edit the shortcut properties append parameters to the **Target** field.
Be sure to include `/k` to wait for the escape key or the console window will vanish.
3. Invoke by dragging either files or directories from Explorer and dropping on the created shortcut.
