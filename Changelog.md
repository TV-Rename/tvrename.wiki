
## Version 2.3.1

Quick Bug-Fix Release on top of the recent 2.3 release.

Fixes:
 * #267 TV Rename Moves file when it should Copy
 * #266 TV Rename crashes rather than creates missing settings directory


## Version 2.3.0

*Finally we have a new production release for TV Rename. This is the result of many years of work, so there are quite a lot of changes here, both obvious and more subtle ones behind the scenes*

**Main New Features**
* Makes use of new TheTVDB json API
* Vastly improved configuration of different media centres (Kodi, Mede8er, pyTivo etc)
* Support for 'series.jpg' and 'folder.jpg' downloads
* Support for fanart, banners, season specific and show posters
* Option to recycle rather than delete files/folders
* Added Quick Scan option (just missing from the recent (7 by default) days plus any matching series identified from files in the download directories

**Other New Features**
* Added logging to /log directory next to the XML files (keeps 10 archives and rolls log file on each execution of TV Rename) (https://github.com/TV-Rename/tvrename/issues/25)
* Auto Folder Monitor can now be used to do a Quick, Recent or Full scan rather than just the full scan.
* Quick Filters on 'My Shows' list
* Added text file output of all shows
* Support for filesystems with >256 character paths
* Can auto-add folders when missing
* Can clean up download folders by deleting already obtained episodes from download folder and/or tidying away unused directories after files have been copied from them
* New Splash Screen
* New images view under 'My Shows'
* Ability to update images only
* New website and Logo
* Drag & Drop to link files from filesystem into missing files identified
* Shrink Mede8er image files

**Bug Fixes**
* Does not popup error message boxes when running hidden or unattended
* Improved resilience if 'The TVDB' is down or returning unexpected results 
* Added Dutch 'Seizoen' to the list of words that describe a season [Forum Link](https://groups.google.com/forum/#!topic/tvrename/WpuR5qVggiw)
* Fixed bug that meant that Exporters were not run in certain circumstances #226 
* Fixed bug that meant the uTorrent was not found at certain times
* Removed dead RSS and Search URLs
* Fixed issue with main screen appearing behind already running windows #180 
* Fix to issue hat meant that the new quickstart page is not displayed (https://github.com/TV-Rename/tvrename/issues/172)
* Fix bug that meant that Missing XML was not updated in certain circumstances (https://github.com/jamoamo/tvrename/commit/f5f8c503225cd463291568a51b5e73504b1b5f67)
* Fix bug that meant that the 'copy not move' setting was ignored  (https://github.com/TV-Rename/tvrename/issues/170)
* Fix bug that meant that multiepisode NFO files were not output in Kodi format properly (https://github.com/TV-Rename/tvrename/issues/126)
* Fix issue with episode names with trailing spaces
* Fix to try an ensure that users do not 'jump back in time' WRT tvdb update time and get stuck there (https://groups.google.com/forum/#!topic/tvrename/31J1LfLmPWw)
* Fix #182 
* Auto folder monitor no longer falls over if it is called when it is already running
* Fixed bug that removed too many items from the UI when ignoring an entire series
* Matching files now works against any alias and not just the show name
* Speed updates when accessing filesystem
* Fixed bug with trailing spaces from episode names
* Improved error handling and robustness of XML setting/cache file parsing
* Fix bug that corrupted stats file broke application - now it restarts the statistics
* Prevent 2 scans running concurrently
* Improvements to non-English support

**Technical**
* Improvements to the build, deploy and installer process
* Removal of some unused code
* Implement Singletons for TheTVDB and Settings
* Refactor of some methods into helper classes (from Version.cs)
* IPC Refactor
* Licence, standards and contribution guidelines formalisation
* Refactor finders, exporters and download identifiers into new classes to make it easier to add new media centre systems in the future
* Documentation updates
* Move to VS 15 and .NET 4 
* Add nlog to act as logging framework
* Move to build using AppVeyor
* Better helper methods for XML production
* Better encapsulation for TVDB classes


# Prior Release History

* Version 2.3.0b1 released 18 August 2017
* Version 2.2.3 released 20 August 2012, r214
* Version 2.2.2 released 19 August 2012, r209
* Version 2.2.2a1 released 18 August 2012, r207
* Version 2.2.1 released 12 August 2012, r204
* Version 2.2.0b10 released 7 October 2011, r173
* Version 2.2.0b9 released 18 June 2011, r161
* Version 2.2.0b8 released 18 June 2011, r159
* Version 2.2.0b7 released 20 January 2011, r143
* Version 2.2.0b6 unofficial released 2010
* Version 2.2.0b5 released 2 May 2010, r133
* Version 2.2.0b4 released 26 April 2010, r128
* Version 2.2.0b3 released 16 April 2010, r110
* Version 2.2.0b2 released 14 April 2010, r108
* Version 2.2.0b1 released 9 April 2010, r94
