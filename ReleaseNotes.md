# Release Notes

## Next release

* If all goes well, at least the [new commits in master since last release](https://github.com/NitorCreations/RobotFramework-EclipseIDE/compare/release...master) will be included in the next release.

## 1.4.0 2014-02-15

* Issues implemented/fixed:
 * [#58](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/58) - Support for .robot file format
 * Add support for new keyword-taking keywords "Run Keyword And Return", "Run Keyword And Return If" and "Run Keyword And Return Status".

## 1.3.0 2013-09-05

* Issues implemented/fixed:
 * [#9](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/9) - Preference pages now considered implemented.
 * [#12](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/12) - Content assist Ctrl-space completion improvements. New completion features:
  * Complete table names (*Variables *Keywords etc - formatting editable by new preference page)
  * Complete setting keys in *Settings table (Test Setup, Documentation etc)
  * Complete undefined keywords in *Kewords table (i.e. some local test case / keyword refers to a keyword that cannot be found - this way it's easy to implement them by just hitting ctrl-space on an empty line)
 * [#51](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/51) - Several operations failed in an completely empty robot file, now fixed.
 * Fixed detection of local templates a) not to "bleed" to next test case if there are no empty rows between and b) not to stop looking beyond empty rows
 * Show error message if file with Mac OS 9 line endings is opened
 * Bug fixed that resulted in poor variable completions in middle of argument. Now one can properly complete multiple individual variable references inside a single argument.

## 1.2.0 2013-03-28

* Issues implemented/fixed:
 * [#36](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/36) - Add syntax coloring preferences, improve default colors.

## 1.1.1 2013-03-11

* Issues implemented/fixed:
 * [#50](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/50) - Fix to resolve paths in an operating-system-independent way.

## 1.1.0 2013-02-25

* Issues implemented/fixed:
 * [#23](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/23) - variable proposals in Variable & Setting tables; In Variable table no longer propose imported variables. In Variable table provide variable proposals only from declarations found in Variable tables "earlier" in the file. In Setting table provide variable proposals only from declarations found in Variable tables or in imports by Setting tables "earlier" in the file.
 * [#34](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/34) - maven m2e compatibility for subprojects
 * [#35](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/35),[#37](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/37) - fix not to show keyword duplicates in content assist & hyperlinks
 * [#39](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/39) - Update site added
 * [#43](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/43) - improve variable replacement region i.e. when you have entered `${HEL` and hit ctrl-space then `${HEL` will be replaced with whatever you selected.
* Issues otherwise closed in the meantime:
 * [#38](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/38) - wiki bugfix
 * [#41](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/41) - invalid

## 1.0.6 2012-10-13

* First public release
* Issues implemented/fixed: [#3](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/3), [#4](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/4), [#5](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/5), [#6](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/6), [#10](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/10), [#11](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/11), [#13](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/13), [#15](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/15), [#16](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/16), [#17](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/17), [#19](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/19), [#20](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/20), [#21](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/21), [#22](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/22), [#24](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/24), [#29](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/29) and [#33](https://github.com/NitorCreations/RobotFramework-EclipseIDE/issues/33)
