- Tento projekt demonstruje, jak načítat, upravovat a sdílet obrázky v Android aplikaci
- Uživatel může vybrat obrázek z galerie, aplikovat různé filtry a úpravy, uložit ho do galerie, nebo ho sdílet na sociálních sítích
- Aplikace je uživatelsky přívětivá díky jednoduchému rozhraní a přehlednému ovládání
# HLAVNÍ FUNKCE APLIKACE 
- můžeme vybrat obrázek z galerie pomocí `ActivityResultContracts.GetContent`
- lze ho i zároveň znovuuložit do galerie pomocí funkce `MediaStore`
- lze ho i sdílet pomocí `Intent.ACTION_SEND`
## MOJE PŘIDANÉ S POMOCÍ AI 
- GRAYSCALE - převedení obrázku na černobílou variaci. (zapomněla jsem implementovat i možnost vrácení k původnímu) `ColorMatrixColorFilter` - lze místo černobílé vybrat sépii a podobně 
- ROTACE - otočení obrázku o 90 stupňů pomocí `Matrix`
- SAMOLEPKA - vložení samolepky do obrázku 
# VYUŽITÉ METODY 
- `applyImageEnhancements(uri: Uri)` - zpracuje vybraný obrázek z galerie 
- `rotateImage(angle: Float)` - otočení obrázku 
- `applyGrayscaleFilter()` - převede obrázek na černobílý pomocí `ColorMatrix`
- `saveImageToGallery()` - uložení obrázku do galerie pomocí MediaStore
- `shareImage()` - sdílení obrázku 
## CO DÁL LZE PŘIDAT?
- filtry jako je rozmazání, ...
- změnu rozměru obrázku 
- větší sada samolepek 
- ukládání pracovních verzí obrázků 
- přidání textu do obrázku 

