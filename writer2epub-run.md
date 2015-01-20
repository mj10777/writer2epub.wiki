[<-- 'List of Themes'] (Home#themes) 

[<--'General Information about .oxt files (LibreOffice extentions)' ](LibreOffice-extentions)

[--> 'Running writer2epub'] (writer2epub-run)

---

Once installed, you should see 3 new Buttons in the `LibreOffice Writer`
* in this picture on the top/left side:
   * on the right hand side is the `writer2epub Preferences`
      * which was called after pressing the 3rd button 
 ![writer2epub Preferences](images/20150120.writer2epub.preferences.png)

Here I have set the `Keep working files`, to create an Image needed later
* which is the ePubDirectory that will be created when the plugin runs
   * when finished, the files of this directory will be collected in to a `.zip` file
      * which will have the `.epub` extension

---
The 1st and 2nd Buttons show the same Dialogue
* the 2nd button should be used for the **one** setting for a specific `eBook`
 ![writer2epub ePub-Meta-Data](images/20150120.writer2epub.meta_data.png)

This information is retained
* but don't ask where it is stored

---
When the `OK` button of the 1st Dialog is pressed
* the plugin will run and create the `.epub`
   * a Log-file will be shown, showing the results

 ![Log-dialog after running](images/20150120.writer2epub.compleated.png)

---
In this sample, `epub.Base.odt` was used
* the **.epub** will be called `epub.Base.epub`
* the **ePubDirectory** will be called `epub.Base_W2E_folder`
   * and will look like this inside:

 ![Log-Dialog after running](images/20150120.writer2epub.epub_structure.png)

For those who have used the original writer2epub
* you will notice that there is no `OEBPS` directory
   * most `ebooks` write there files in the root directory
      * and not inside an extra `OEBPS` directory

There is now also a `fonts` directory
* I prefer a specific font to be embedding into the `.epub`
   * since I often have problems reading many `default` fonts installed

In this sample, a `fonts` directory was in the same directory as the `epub.Base.odt`
* when the plugin runs and finds a `fonts/` directory
   * it will copy all found `.ttf` files into `ePubDirectory/fonts`
* a `font-face` entry is, at the moment hard-coded, into the css file
   * which has been renamed to `style_epub.css`
   * this hard-coding will be changed at some time in the future

When `Keep working files` is **not** set
* this `ePubDirectory` is deleted upon completion

---
2015-01-20: Mark Johnson, Berlin Germany

---