When a CD is ripped to FLAC there are two options of producing an MP3 encoding of the same disc.

1. Rip again to MP3
2. Transcode the FLAC rip to MP3

This wiki walks thru the second option of transcoding using foobar2000.

## Installation

If you do not have foobar200 installed, do so now.
On the features dialog, ensure that **Converter** is checked or transcoding will not be available.

Since foobar2000 does not include a LAME MP3 encoder you will need to get one.
Download the RareWares `.zip` from the link in [Recommended Tools](../wiki/Recommended-Tools) and extract `lame.exe`.
If you do not extract to either the foobar2000 installation directory or a directory in your path,
foobar2000 will ask for its location when you attempt your first transcode.

Now launch foobar2000.

## Transcoding

Once foobar2000 is launched, here are the steps to transcode your FLAC files to MP3:

#### 1. Load the tracks to convert onto your playlist.
#### 2. Select all tracks to be transcoded.
#### 3. Right click on the selection and select **Convert->...** from the context menu.

[[images/Transcode-01.png]]

#### 4. Configure for MP3 transcoding using by clicking **Output format**.

[[images/Transcode-02.png]]

Select **MP3 (LAME)**. If the setting needs adjusted, click **Edit** to adjust the compression level.

[[images/Transcode-03.png]]

#### 5. Move the slider to the appropriate position (typically V2).

[[images/Transcode-04.png]]

Click **OK** to return to the **Converter Setup** dialog.

#### 6. Configure the destination of the transcodes by clicking **Destination**.

[[images/Transcode-05.png]]

Select **Source track folder** to place transcodes in the same directory as the source files.

[[images/Transcode-06.png]]

Click **Back** to return to the **Converter Setup** dialog.

#### 7. Finally, click **Convert** to begin transcoding.

[[images/Transcode-07.png]]

The **Converting** progress dialog will appear during the transcoding.

[[images/Transcode-08.png]]

After completion, the transcodes must be moved to their own directories.
Create those directories and move the transcodes.
Also include a copy of the EAC log and artwork as appropriate.
If the source rip was signed by UberFLAC, be sure to rename the copy of the log to remove the signing details.

## Advanced setup

### Specifying a transcode destination directory

The above walkthru places transcodes in the same directory as the source files.
An alternative is to set the destination to a different directory.
At the expense of complexity, advantages are:

* Improves performance if the destination is on a different spindle than the source.
* Automatically creates the new MP3 directories.
* Copies additional files such as artwork and EAC log.

To configure a transcode destination directory, open the **Choose Destination** dialog:

1. Select **Specify folder** and input the parent of the album directories to be created.
2. In the name format box, input the file name using [title formatting](https://wiki.hydrogenaud.io/index.php?title=Foobar2000:Title_Formatting_Reference) such as

`%album artist% - %date% - %album%\%track% - %artist% - %title%`

[[images/Transcode-10.png]]

In the above example, the new MP3 directories are placed within the `T:\XCode` parent directory.

### **Other** settings

By default, transcoding removes any ReplayGain tags from the transcodes.
The **Other** setting dialog can be used to change this behavior to copy ReplayGain tags.
However, ReplayGain peak tags are not copied so this setting may not be advisable.
This dialog may also be used to configure transcoding to copy files when a transcode target directory is different than the source directory.

[[images/Transcode-11.png]]

Here all files ending with `.log` or `.jpg` will be copied to the destination.

### **Preferences** setting

The location of the transcoder (e.g. `lame.exe`) can be explicitly set in foobar2000 preferences:

* Tools &rarr; Converter &rarr; Additional command-line encoder paths

The directory specified by this setting takes lower precedence than

* The directory containing `foobar.exe`.
* Directories specified by the `PATH` environment variable.
