assetsTV snippet shows files, uploaded with assetTV custom TV input. 
So first, you need to create this TV and set "assetstv" as input type.
In input type parameters set atvPath e.g. assets/lib/[year]/[id]/
Create a Resource, upload files. Sort them, add Alt and Description if you want.
Now you can show uploaded files with this snippet.
Also you can double click on file in TV to add it to TinyMCE or CKEditor.

Usage `[[!assetsTV? &resId=`` &tv=`assetsTV` &tpl=`assetsTV-tpl-file`]]`

Parameters:

**resId** — resource ID. (optional)

**limit**

**types** — comma separated list of allowed file types (You can set them in TV properties): 
*   image (jpg, png, gif, svg),
*   document (doc, docx, xls, xlsx, ppt, pptx),
*   archive (zip, rar, 7z, gz),
*   video (mp4, webm, avi, mkv, wmv),
*   audio (mp3, ogg, wav, aac, wma),
*   pdf,
*   file (default)

**extensions** — comma separated list of allowed extensions

**execute_types** — comma separated list of file types you don't want to show

**execute_extensions** — comma separated list of extensions you don't want to show

**sortBy** — you can sort by: 
*   index (default, file order in TV), 
*   filename, 
*   date, 
*   type, 
*   extension, 
*   alt, 
*   description, 
*   size

**sortDir** — ASC or DESC

In tpl you can use fillowing placeholders:
* `[[+atv.url]]` - path to file
* `[[+atv.filename]]`
* `[[+atv.index]]` - file order in TV
* `[[+atv.alt]]` - set in TV
* `[[+atv.description]]` - set in TV
* `[[+atv.extension]]`
* `[[+atv.type]]`
* `[[+atv.bytesize]]` - file size in bytes
* `[[+atv.size]]` - file size in Kb, Mb, Gb etc
* `[[+atv.date]]` - Unix Time. You can use input modifiers like `[[+atv.date:date=`%d %B %Y %H:%M:%S.`]]`
* `[[+atv.odd]]` - odd or even file