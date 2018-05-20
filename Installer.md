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

The default for the next dialog is **Verbose**. **Advisory** omits track names unless they have issues.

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
