# Start template based dev

_for how to get started read the readme.md_

**Clone project**

`git clone https://github.com/nenick/android-gradle-template.git your-app-name`

**replace git history with clean one**

```
cd your-app-name
rm -rf .git
git init
```

**Decide what you need** _(template configuration by deletion)_

you don't plan to include database `rm -rf GenerateDatabaseClasses`

you don't plan to include network `rm -rf GenerateJsonRestModel Wiremock`

Also remove them from the `settings.gradle` and `App/build.gradle` file.

**Rename your app**

`AndroidManifest.xml` change the name at `android:label="TemplateApp"`

**For more tips see other dev marked wiki articles**

good approach

1. design your database https://github.com/nenick/android-gradle-template/wiki/Dev-Database