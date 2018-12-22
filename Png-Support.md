Mod-sdk provides native png support for a number of images that would be otherwise a mess to edit.

## Room backgrounds and masks
`common\bg\ROOM_xyy_zz.png`<br />
`common\bg\ROOM_xyy_zz_mask.png`<br />
`x` (hexadecimal, counting from 0) is the STAGE, `yy` (hexadecimal, counting from 00) is the ROOM, `zz` (decimal counting from 00) is the CAMERA.
## Item large icons
`common\bin\item_xxx.png`<br />
`xxx` (decimal, counting from 000) is the item id.
## ADT images
* data\Title_bg.adt: 320x240 image
## FILE images
`common\file\filexxU\yy.png`<br />
`xx` (hexadecimal, counting from 00) is the file number, `yy` (decimal counting from 00) is the page number. First three pages are respectively a blank image (background fill), the background image of a document, and the file title. These are not included in the file page count. For each following page add 1 to the respective counter in `item.xml`.