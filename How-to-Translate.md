# Background Information

The language files are stored in `src/main/resources/assets/nbteditor/lang`. This fork keeps everything on the `master` branch, so the language files you see there are always the latest version. If you would like to contribute improvements or fixes back to the original mod, refer to the upstream wiki's [How to Translate](https://github.com/mega12345mega/NBT-Editor/wiki/How-to-Translate) page instead.

The English language file is what should be referred to when translating. It is called `en_us.json` ("English in the United States"). Refer to the Minecraft Wiki page on [Languages](https://minecraft.wiki/w/Language) to see the name for every language Minecraft supports (files are named using the `Locale code > JE` column).

Language files use the JSON format, which looks like this:
```json
{
    "key": "value",
    "another.key": "another value",
    "a_key_with_a_new_line": "Line 1\nLine2"
}
```

For languages, the `"key"` on the left is used by the code to query the language-specific text that appears on the right as the `"value"`. Everything must be in quotes as shown above. `\n` is used to create new lines (not all places where the text is shown in-game supports new lines; make sure to test it).

# Adding a New Language

1. Download the latest version of the English language file (from the `master` branch)
2. Rename it to match the language you are adding
3. Translate all of the values into the new language (see guidelines below)
4. Test it (see below)
5. Submit it (see below)

# Updating a Language

First you need to determine the last time the language was updated. When going to the language file, you will see something like this:
> <img width="617" height="102" alt="image" src="https://github.com/user-attachments/assets/945aed9a-94a1-4292-bec0-050fea212638" />

When clicking on the circled text shown above, it will send you to the commit that last modified the file. If that commit updated that language (it says either `<username> updated <your language>` or `<username> added <your language>`), then you have found the commit you're looking for and can skip to the numbered list below. However, it may have instead been a different language file getting updated with that translator getting added to the credits, or some other adjustment made to all of the files simultaneously. In that case, you need to continue looking for the commit:

Click on the parent commit to get past the problematic commit:
> <img width="250" height="33" alt="image" src="https://github.com/user-attachments/assets/952fb45d-32f2-4805-9964-41c76525aa3d" />

Click `Browse files` to see that version of the code:
> <img width="128" height="36" alt="image" src="https://github.com/user-attachments/assets/186d6db7-0242-4a5d-992b-ec72345a4aae" />

Now when navigating to the language file, it will show the second latest commit that modified that file. Repeat if necessary.

1. You should now have a commit hash:
> <img width="470" height="222" alt="image" src="https://github.com/user-attachments/assets/2455e843-9a74-4c7e-95a0-9f2a341a8a96" />
2. Go to this URL to see what changes have been made to `en_us.json` since: `https://github.com/xjjakm/NBT-Editor26.1.x/compare/<COMMIT HASH>..master` (but with your commit hash instead)
3. Find `en_us.json` by using `Ctrl + F` or clicking on the `* changed files` link to see the list of files that you can then jump from
4. Download the latest version of your language file from `master` (in a different tab)
5. Make all of the changes that have been made to `en_us.json` to your language file (keep in mind some changes may have already been made if they were formatting changes for example) (see guidelines below)
6. Test it (see below)
7. Submit it (see below)

If desired, you can compare any two versions of the code to see what was changed when, for example: `https://github.com/xjjakm/NBT-Editor26.1.x/compare/<FROM>..<TO>`

# Guidelines

* I have a language file formatting tool that standardizes the formatting of the JSON, so don't worry about making it perfect. However, it doesn't handle everything:
  * It will change all indention to tabs
  * It will add and remove blank lines to form the sections
  * It will NOT reorder lines, will break if the wrong number of key-value pairs is provided, and doesn't check if the keys match, so please keep the order the same and make sure you are catching all of the added and removed keys (note that sometimes keys are renamed along with the value changing)
  * I do check that everything looks reasonable and usually catch errors, but I'm not perfect obviously
* If this is your first time adding/updating a language, please add yourself to the credits (it's near the bottom of the file), especially if you have a preferred username
* If you are not sure what something is referring to, please open an issue and I can provide instructions on how to find that text in-game
* Keep in mind the special characters:

## Special Characters

* `\n` creates a new line (do not create a new line yourself by hitting enter)
* `\"` creates a double quote without breaking the JSON
* `§` is used to modify the color and format of the text that follows (see [Formatting codes](https://minecraft.wiki/w/Formatting_codes) on the Minecraft Wiki)
* `[LINK]` causes the following link to be formatted as a link in-game. These lines shouldn't be modified
* `[FORMAT]` causes the following text to be formatted using the custom text format (see `/get help textformat`). Only the parts that appear in-game should be translated; stuff like `[run_command]{/some command}` shouldn't be modified, but the following `(click me!)` should
  * A few entries use this format without specifically declaring it with `[FORMAT]` (for example `nbteditor.get.lost_item.history_hint`)

# Testing Your Translation

The standard way to test a translation is to add it using a [Resource pack](https://minecraft.wiki/w/Resource_pack) (the Minecraft Wiki has a [tutorial](https://minecraft.wiki/w/Tutorial:Creating_a_resource_pack)). Use the resource pack to introduce the file `assets/nbteditor/lang/<your file.json>`, and then enable the resource pack in-game.

Alternatively you can use a tool like [7-Zip](https://www.7-zip.org) to edit the `.jar` file for NBT Editor directly, where you can insert the file into `assets/nbteditor/lang/<your file.json>`.

Once you have launched Minecraft with NBT Editor running (you will need the latest build; see the [How to Download Dev Builds](How-to-Download-Dev-Builds) tutorial on how to get them), you can activate the language in Minecraft's settings.

# Submitting Your Translation

Create a pull request on GitHub. If you choose to make a pull request, please click the button that allows maintainers to edit it so formatting mistakes can be fixed directly. Alternatively, you can just include the file in an issue or message.