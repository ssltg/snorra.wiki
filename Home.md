 This Webpage is designed to help translate Valkyrie scenarios. (Valkyrie is a tool for Fantasy Flight Board Games by [NPBruce](https://github.com/NPBruce/valkyrie">https://github.com/NPBruce/valkyrie)

It`s currently in Alpha State, so don't rely on the functionality and backup your progress often. (nothing is more frustrating then an evening of work for the trashbin). So I repeat "SAVE OFTEN".

[Introduction Video](https://www.youtube.com/watch?v=tOjYgzyyzgc)

To backup your current state you can use the button under the "Export" pane.

The Page itself is intended to be self explaining, but here are some basics:

First you should paste the contents of the file "Localization.English.txt" from the Scenario you want to translate to the Textfield under the "Import"-Pane. (If your source language is other then english you should paste the appropriate file (e.g. "Localization.Spanish.txt" or "Localization.French.txt") ) for sure.

Then you hit the "Import" button.

Now the contents are stored in the storage of your browser.

Next click on the button "Show Translation Panel". Here you can see a select box with all the translation keys. You also see 2 Textfields. The left one is the source field. You should not change the contents (also changes here will not be saved anywhere).

The right field is the translation field. Here you can edit your translations. As long as you didn't changed anything, this field also shows the source-text.

All your changes in the right field will be saved regulary to the storage.

You can change the current translation with the select field on the top left.

On the bottom you see 2 buttons. "SourceView" will change the textfields to a view where you can see the source without rendering (e.g. &lt;b&gt;important&lt;/b&gt; instead of **important**).

The "copy source top clipboard and open deepl" button will do exactly that. It copies the current content of the left text field (source) to your clipboard and opens deepl in a new tab. So you can just paste the text to the left field of deepl and it can help you translate.

On the top you see different "styling" buttons. Some of the MoM symbols which will be replaced by the appropriate tags for Valkyrie (e.g. {MAD20} or {action}). The "Instructions", "Reference" and "Attention" buttons will colorize your selected text to provide a good readability.

Beware that Valkyrie cannot render every html tag and some characters (as the " for example) can break your Localization file. So try to only use standard characters and the styling possibilities provided by the buttons.

As the import and export of " can cause many errors, all the " (double quotes) in the source Localization will be replaced by ' (single quotes).

Do regular backups of your work by the "Export Current Working State" button under the "Export" Pane. This will let you download the current storage to your local computer.

When you continue work, or experience troubles, you can reimport this state with the "Browse..." (The File selection Input) under the "Import" Pane when you click on "Advanced".

This will import your backup and overwrite all current storage.

### Shortcuts on the Translation Panel:
                                    
* strg + → : Next Text Snippet
* strg + ← : Previous Text Snippet