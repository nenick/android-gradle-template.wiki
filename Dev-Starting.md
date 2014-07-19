# Start template based dev

_for how to get started read the readme.md_

## Clone project

`git clone https://github.com/nenick/android-gradle-template.git your-app-name`

## replace git history with clean one

```
cd your-app-name
rm -rf .git
git init
```

## Import now in Android Studio

## Decide what you need 

_(template configuration by deletion)_

### no database 

* remove from `settings.gradle` the `GenerateDatabaseClasses` module
* remove from `App/build.gradle` the `GenerateDatabaseClasses` dependency 
* reimport gradle
* remove the `GenerateDatabaseClasses` module

### no network 

* remove from `settings.gradle` the `GenerateJsonRestModel` module
* remove from `App/build.gradle` the `GenerateJsonRestModel` dependency 
* reimport gradle
* remove the `GenerateJsonRestModel` module

## Rename your app

`AndroidManifest.xml` change the name at `android:label="TemplateApp"`

## For more tips see other dev marked wiki articles

next steps could be:

1. design your database https://github.com/nenick/android-gradle-template/wiki/Dev-Database