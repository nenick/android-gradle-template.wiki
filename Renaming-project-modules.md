# Avoid pitfalls at module renaming

**An android or library module must be the first entry in build order, or gradle build will fail.**

Wrong order is show by message `The 'android' or 'android-library' plugin is required.` See also https://github.com/novoda/gradle-android-test-plugin/issues/7

For current interpreted build ordern start `./gradlw clean -i` and read the output line starting with "Included projects: [root project ..." expecting main module is first entry after project root folder.

**When this error message occur then follow this:**

1. Your main module is on first position in alphabetical order (MainModule, LibraryForMain, TestModule)
2. Use upper **or** lower case letters for **all** modules.  (Upper letter are alphabetical before lower letters, you can proof it with a simple `ls` command)

# Some other position which could be forget

`Scripts/*.sh` Modify start scripts
`Scripts/jacoco-support.gradle` app source collection
`AppUnitTests/src/test/resources/org.robolectric.Config.properties` Point to AndroidManifest.xml `AppComponentTests/src/test/resources/org.robolectric.Config.properties` Point to AndroidManifest.xml
