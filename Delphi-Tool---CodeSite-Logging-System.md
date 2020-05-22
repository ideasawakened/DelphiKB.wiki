# CodeSite Logging System

* Advanced debugging and application logging system
  * Live logging and file logging, local and remote
  * From Raize Software: [HomePage](https://raize.com/codesite/)
  * [CodeSite Customer Support Forum](https://raize.com/forums/forum/codesite/)
    * Note, new forum as of 2018-08-12, light amount of traffic
  * Supports RAD Studio 2009 - 10.3 RIO, Visual Studio 2008-2017
  * Freely redistributable CodeSite Tools:
    * CodeSite Dispatcher, Live Viewer, File Viewer, CodeSite Controller
    * Download link: [CS5_Tools.zip](https://raize.com/wp-content/uploads/CS5_Tools.zip)

## CodeSite Express
* Free version is included with Delphi and is available via GetIt
  * Logs basic data types to Live Viewer or local log file
  * First included with Delphi XE

## CodeSite Studio 
* Enhanced paid version includes:
  * Many more data types supported
    * Color, Point, Size, Rectangle structures
    * Bitmaps, Icons, Images, Screen Shots
    * Collections and Variants
    * Files, Streams, and File Version Info
    * System Info, Memory Status, and Stack Trace
    * Xml Data and Xml Files
    * Datasets
  * Remote Destinations
  * Send Custom Data & Define Custom Formatters
  * File Logging by Date
  * High Precision Timer
  * Compressed Messages and Log Files
  * OnSendMsg event
  * SendIf and ScratchPad Write methods
  * Windows Event Log methods:  LogEvent, LogWarning, LogError
  * Method Tracer for Delphi
  * `2020-05-22` Current price is $399

## GetIt Issues
* There are some problems during installation with GetIt:
  * You may need to manually restart the IDE after installing from GetIt
  * 2019-08-25 **Forum Message** by Ray Konopka [Help file not included, download manually](https://raize.com/forums/topic/codesite-express-help-files-missing/)
    * [Download link](https://raize.com/wp-content/uploads/CodeSite5Help.zip)
    * Unzip to new **Help** folder under {installpath}\Raize\CS5
    * Ensure to 'Unblock' the CHM file in Explorer's file properties
    * `Delphi IDE->Tools->CodeSite->CodeSite Help` menu option should now work

## Other notes
* Note problems using CodeSite with Windows Services
  * 2019-08-08 **Forum Message** by Warren Postma with response from Ray Konopka [Code Site Limitations and Annoyances for Client Server and Service Development](https://raize.com/forums/topic/code-site-limitations-and-annoyances-for-client-server-and-service-development/)
    *  Some problems due to default transport method (wm_CopyData) 
    * > logging from services really is best served with the ability to allow the service itself to be able to log CodeSite messages directly to an isolated log file without requiring coordination from an external application

## External Links
* `2018-11-24` **Announcement** from Raize Software [CodeSite, DropMaster, and Inspex Now Support RAD Studio 10.3](https://raize.com/codesite-dropmaster-and-inspex-now-support-rad-studio-10-3/)
  * CodeSite 5.3.3 released
* `2017-03-26` **Announcement** from Raize Software [CodeSite, DropMaster, and Inspex Now Support RAD Studio 10.2](https://raize.com/2017/03/)
  * CodeSite 5.3.2 released
* `2016-10-01` **Announcement** from Raize Software [CodeSite Returns to Raize Software](https://raize.com/2016/10/)
  *  Raize Software reacquired CodeSite from Embarcadero
* `2015-08-28` **YouTube** from Embarcadero by Ray Konopka [CodeSite Studio - Delphi demo](https://youtu.be/KQcxH5qbl5M)
* `2015-07-28` **Blog Post** from Marco Cantu [Embarcadero Buys Raize Components and CodeSite](https://blog.marcocantu.com/blog/2015-july-embarcadero-buys-raize-tools.html)
* `2015-07-28` **Announcement** from Raize Software [Embarcadero Acquires Raize Components](https://raize.com/2015/07/)
  * Embarcadero Technologies has acquired Raize Components, CodeSite, and Radiant Shapes from Raize Software.
* `2015-07-28` **Press Release** from Embarcadero [Acquisition of Raize Components](https://www.embarcadero.com/press-releases/embarcadero-acquires-raize-components-introduces-new-windows-ui-and-logging-products-for-delphi-and-c-builder-developers)
* `2012-12-20` **YouTube** from Embarcadero by Ray Konopka for CodeRage7 [CodeSite Express vs CodeSite Studio](https://youtu.be/rHhtlAcQJF4)

----