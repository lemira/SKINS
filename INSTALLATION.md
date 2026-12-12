# Installation and administration

## Requirements

Install Kunena 7.1.0, 7.1.1, or 7.1.2 before installing the skin. On the Joomla 6.2 series, Kunena 7.1.2 requires Joomla 6.2.2 or later. Each skin is a Joomla extension package that includes the required TreeK integration. A site runs one skin at a time.

If TreeK Free, TreeK Pro, or a different skin is already installed, select Aurelia as the default Kunena template and uninstall the existing Joomla package before installing the new one. To update the same skin, install the updated ZIP over the current version.

## Install and enable a skin

1. Choose Reddit-style or Lemmy-style on [Get Skin](https://treek.support/get-skin) and download the ZIP after your order is activated.
2. In Joomla, go to **System → Install → Extensions** and upload the ZIP.
3. In **Plugins**, enable **Treek - Add-on for Kunena Forum** and **System - TreeK integration monitor** if they are disabled.
4. In **Kunena → Templates**, set **TreeK** as the default template.

## Using the skin

On a desktop, **□** in the tree header restores a maximized tree to a smaller window. Drag the header to move the smaller window. Drag an edge or a corner to resize it. **❐** maximizes it again. On phones the tree fills the browser window.

The skin editor protects attachment tags in the text field. It blocks deleting or replacing a selection that includes part or all of an attachment tag. To remove the tag and its file, click **×** in the red attachment row below the text field. The link in the editor's warning takes you to that button. For a published attachment, the removal takes effect when you save the message.

## Return to the standard Kunena view

Set **Aurelia** as the default under **Kunena → Templates**. To re-enable the installed skin, select **TreeK** again.

To remove a skin, select **Aurelia** first. In **Joomla → System → Manage → Extensions**, set **Type** to **Package**, search for `TreeK`, and uninstall the entire **TreeK Kunena-Skins Reddit** or **TreeK Kunena-Skins Lemmy** package. To change styles, install the other skin after removing the first one.

## Localization

English (en-GB), German (de-DE), and Russian (ru-RU) are included. The skin uses the Joomla site language. Use **System → Manage → Language Overrides** and select the desired language for **Site**. The English keys are listed in `plugins/ajax/treek/language/en-GB/en-GB.plg_ajax_treek.ini`. For example, `TREEK_SKIN_SHARE` sets the Share label and `TREEK_SKIN_THANKS_SYMBOL` sets the 👍 symbol.

For bulk translations, add the keys and translated values to `language/overrides/<language-tag>.override.ini` in UTF-8. Keep placeholders such as `{style}` and `{share}`. Joomla keeps overrides when the package is updated.
