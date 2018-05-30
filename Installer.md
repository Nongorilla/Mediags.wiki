## Requirements

* Windows XP or later with .NET 4.0 or greater
* Or alternate OS with latest Mono

## Installation

### Installation by xcopy

All programs are self-contained executables and may be installed by either:

* Copying any of them to a directory in your path and running them from the command line.
* Copying any of them to any directory and executing them using the fully qualified path.

### Installation using the provided `.msi` installer

Running the provided installer will typically place all programs into the `Program Files (x86)\UberApps` directory by default.

Below are all the dialogs of the `UberApps.msi` setup wizard.
The build tool is a bit primitive so all dialogs are displayed whether they need to be or not.

[[images/Install-01.png]]

The default for the next dialog is only **UberLAME->Sign (EAC 1.x)** checked.
All programs in the suite will be installed regardless of which are checked.

[[images/Install-02.png]]

The default for the next dialog is no items checked.

[[images/Install-03.png]]

The default for mirrored output is **unchecked**.

[[images/Install-04.png]]

The below **Signature** is required for enforcing rip correctness for MP3 LAME rips and FLAC rips.

[[images/Install-05.png]]

The default for the next dialog is **V2** which indicates actual `lame.exe` arguments of `-V 2`.

[[images/Install-06.png]]

The default for the next dialog is **ShortTitle**.
This strategy will include artist name only when the artist differs from the album artist.

[[images/Install-07.png]]

The default for the next dialog is **Verbose**.
**Advisory** omits track names unless they have issues.

[[images/Install-08.png]]

[[images/Install-09.png]]

After the next dialog, a UAC screen may appear.

[[images/Install-10.png]]

A quick churn...

[[images/Install-11.png]]

We're done!

[[images/Install-12.png]]

## Executing

### Using Explorer's right-click menu

The `.msi` installer configures up to six additions to Explorer's right-click menu.
The above walk-thru added only two:

[[images/Explorer-01.png]]

Choosing **UberLAME->Sign (EAC 1.x)** runs this command prompt:

[[images/RCity-LAME-01.png]]

### Using the command line

Running directly from a console window provides the greatest flexibility but requires the most typing.
See the [Home](../wiki/Home) wiki for available options and examples.

### Using desktop shortcuts

Desktop shortcuts provide a good balance of flexibility and productivity.

1. In Explorer, right click on any of the provided executables then from the **Send to** menu select **Desktop (create shortcut)**.
2. Edit the shortcut properties to append parameters to the **Target** field.
Be sure to include `/k` to wait for the escape key or the console window will vanish.
3. Invoke by dragging either files or directories from Explorer and dropping on the created shortcut.

Next is an example shortcut that checks FLAC rips with the `/prove` and `/ubertags` switches.

[[images/Shortcut-01.png]]
