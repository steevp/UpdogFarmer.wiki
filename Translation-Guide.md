# Creating a new translation
* Most of the English strings used in the app can be found in [strings.xml](https://raw.githubusercontent.com/steevp/UpdogFarmer/master/app/src/main/res/values/strings.xml), use this file as the base for your new translation.
* Copy and Paste the text from strings.xml into a text editor (e.g. [notepad++](https://notepad-plus-plus.org/)) and begin editing.

# Translating strings
* strings.xml contains items that look like below, these are your strings:
```
<string name="status">Status</string>
```
* You only need to translate the part between the opening and closing `<string>` tags, leave the `name=key` part untranslated. For example (from the [Bulgarian translation](https://github.com/steevp/UpdogFarmer/blob/master/app/src/main/res/values-bg/strings.xml)):
```
<string name="status">Статус</string>
```

# Translating plurals
* strings.xml contains other items that look like below, these are your plurals:
```
<plurals name="games_left">
    <item quantity="one">%d game left to idle</item>
    <item quantity="other">%d games left to idle</item>
</plurals>
```
* `<item quantity="one">` is the string used when there is only one item (e.g. "1 *game* left to idle")
* `<item quantity="other">` is the string used when there is any other number of items (e.g. "2 *games* left to idle")
* Example translation ([German](https://github.com/steevp/UpdogFarmer/blob/master/app/src/main/res/values-de/strings.xml)):
```
<plurals name="games_left">
    <item quantity="one">%d Spiel kann noch inaktiv im Hintergrund laufen</item>
    <item quantity="other">%d Spiele können noch inaktiv im Hintergrund laufen</item>
</plurals>
```
(Note that `%d` here is always replaced with the number of items)

# Translating the "About" page
* The about page is a static html file found [here](https://raw.githubusercontent.com/steevp/UpdogFarmer/master/app/src/main/assets/about.html). Just open that file with your text editor and translate any English words. You can see examples of other translations for the about page in the [assets](https://github.com/steevp/UpdogFarmer/tree/master/app/src/main/assets) directory.

# Finishing
* Send an email to steevsapps@gmail.com with the files attached, the name you want to be credited as, and whether or not you'd like me to link to your Steam profile in the about section.