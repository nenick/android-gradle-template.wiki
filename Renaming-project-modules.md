# Avoid pitfalls at module renaming ...

**Main module must be the first entry in alphabetical order, or gradle buid will fail.**

Miss naming is show by error message: "The 'android' or 'android-library' plugin is required."

## AndroidSample occurrences

* root/build.gradle
* root/settings.gradle
* root/Scripts/*
* root/*TestsRobolectric/build.gradle
* root/*TestsRobolectric/src/test/resources/org.robolectric.Config.properties
* root/GenerateDatabaseContent/build.gradle

## *TestRobolectric occurrences

* root/build.gradle
* root/settings.gradle