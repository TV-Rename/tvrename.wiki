# Changelog

## 2.3.0

### New Features

* Added logging to /log directory next to the XML files (keeps 10 archives and rolls log file on each execution of TV Rename) ([#25](https://github.com/TV-Rename/tvrename/issues/25))
* New logo on the splash screen
* Links to new website and forums in the help menu

### Bug Fixes

* Fix to issue that meant that the new quickstart page is not displayed ([#172](https://github.com/TV-Rename/tvrename/issues/172))
* Fix bug that meant that missing XML was not updated in certain circumstances (jamoamo/tvrename@f5f8c50)
* Fix bug that meant that the 'copy not move' setting was ignored ([#170](https://github.com/TV-Rename/tvrename/issues/170))
* Fix bug that meant that multi-episode NFO files were not output in Kodi format properly ([#126](https://github.com/TV-Rename/tvrename/issues/126))
* Fix issue with episode names with trailing spaces
* Fix to try an ensure that users do not 'jump back in time' WRT TVDB update time and get stuck there (https://groups.google.com/forum/#!topic/tvrename/31J1LfLmPWw)
* Fix statistics file crash [#182](https://github.com/TV-Rename/tvrename/issues/182)

### Technical Changes

* Move to Visual Studio 2017 and .NET 4.0
* Add [NLog](http://nlog-project.org/) to act as logging framework
* Move to build using [AppVeyor](https://www.appveyor.com/) ([#187](https://github.com/TV-Rename/tvrename/issues/187))
* Improved installer script

# Release History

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
