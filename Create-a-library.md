The first time Miam-Player is launched, a [[QuickStart|class-QuickStart]] object is displayed on screen. It performs a scan on the hard-drive and looks for audio files in the default Music folder.

![Quick Start scan](images/quickstart_scan.png)

Empty folders are automatically unchecked.

When the player is showing for the first time, it is represented by the following [sequence diagram](http://en.wikipedia.org/wiki/Sequence_diagram):

![Init the MainWindow class](images/sequence_diagrams/init_MainWindow_1.png)

Otherwise, library is loaded from a local database described in this page: [[Load a database]]. Its sequence diagram:

![Init the MainWindow class](images/sequence_diagrams/init_MainWindow_2.png)

Suppose One has clicked on the **Apply** button to add these 10 folders to the library. This is how files are scanned and added:

![Search and add audio files to library](images/sequence_diagrams/create_library.png)

