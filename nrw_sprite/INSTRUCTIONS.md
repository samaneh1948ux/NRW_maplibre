# NRW hexagon sprite: how to use it

## What is in the folder
- sprite.png, sprite.json (normal screens)
- sprite@2x.png, sprite@2x.json (sharp screens, twice the size)
- hex_symbol_layer.json (the symbol layer to paste into Maputnik)

Icons: hex_res_1 (value below 1,000), hex_res_2 (1,000 to 3,000), hex_res_3 (3,000 to 10,000), hex_res_4 (10,000 to 25,000), hex_res_5 (above 25,000).

## Size
The ArcGIS symbols are PNG pictures saved at 96 dpi, so 1 point = 4/3 pixel (for example 27 x 23 points = 36 x 31 pixels). I kept these real pixel sizes: sprite.png uses pixelRatio 1 and icon-size 1, so the icons look as large as in ArcGIS Online. The @2x files are the same pictures enlarged 2 times (pixelRatio 2). They are not new high-resolution drawings, because ArcGIS only stores one resolution, so on sharp screens they may look a little soft.

## Step 1: put the files on GitHub (you do this)
1. Open your public repository on github.com, click Add file > Upload files.
2. Upload the 4 sprite files into a folder named nrw_sprite (type nrw_sprite/ in the file name box when you drag them, or create the folder first). Commit to the main branch.
3. The sprite URL is then (no .png or .json at the end; MapLibre adds that itself):
   https://raw.githubusercontent.com/YOUR-USERNAME/YOUR-REPOSITORY/main/nrw_sprite/sprite
   Test: add .json at the end and open it in the browser. You must see the text with hex_res_1.

## Step 2: change the style (Maputnik: Style Settings)
The sprite field must list both sprites, so your Esri sprite is kept:
"sprite": [
  { "id": "default", "url": "YOUR ESRI SPRITE URL" },
  { "id": "nrw", "url": "https://raw.githubusercontent.com/YOUR-USERNAME/YOUR-REPOSITORY/main/nrw_sprite/sprite" }
]
Icons of the sprite with id "default" need no prefix. Icons of the new sprite are written nrw:hex_res_1 and so on. This is what hex_symbol_layer.json uses.

## Step 3: add the layer
In Maputnik: Layers > Add layer > then use the JSON editor (or Open JSON in the code view) and paste hex_symbol_layer.json. Source is NRW_DOTSRC; the icon follows sum_res_flag with the 5 classes.

## If Maputnik will not accept a list for the sprite
Then use only one sprite: set sprite to the single URL above (no id). In the layer, change "nrw:hex_res_1" to "hex_res_1" (and the same for 2 to 5). You then lose every icon that came from the Esri sprite, and any layer using them will show nothing, so check this first.

## Checked and not checked
Checked: the layer JSON passes the official @maplibre/maplibre-gl-style-spec validator (version 27.1.0) with both a sprite list and a single sprite. The sprite.json positions fit inside the PNGs, and all 5 icons are filled orange (255,138,61). The MapLibre spec allows a sprite list with id and url, and the id:name syntax.
Not checked: how the icons look on a map or in Maputnik, whether Maputnik's Style Settings box accepts the list (I could not open Maputnik), the oldest MapLibre version with sprite lists, and your GitHub URL (I need your GitHub username and repository name). I could not reach ArcGIS from my workspace; the symbols come from the layer.json you uploaded.
