# Avoid pitfalls at module renaming

**Main module must be the first entry in alphabetical order, or gradle buid will fail.**

Wrong order is show by message `The 'android' or 'android-library' plugin is required.` See also https://github.com/novoda/gradle-android-test-plugin/issues/7

## AndroidSample occurrences

* root/settings.gradle
* root/Scripts/*
* root/*TestsRobolectric/build.gradle
* root/*TestsRobolectric/src/test/resources/org.robolectric.Config.properties
* root/GenerateDatabaseContent/build.gradle

## *TestRobolectric occurrences

* root/settings.gradle