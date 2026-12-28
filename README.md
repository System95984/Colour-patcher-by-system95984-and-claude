Custom Skin Color for Mii Maker (3DS, all regions)

Replaces one Mii skin tone with gray (or any color), only on your console.
Requires Luma3DS and GodMode9.
Tested on EUR only. Other regions are UNTESTED, please report results!
Made with help from Claude (AI).

STEP 1 - Get your Mii Maker code
1. Back up your SD card.
2. Hold START while turning on the console to open GodMode9.
3. Go to [1:] SYSNAND CTRNAND > title > 00040010 > your region folder:
   EUR/AUS 00022700    USA 00021700    JPN 00020700
   CHN 00026700        KOR 00027700    TWN 00028700
4. Open "content", select the largest .app file and press A.
5. Choose "NCCH image options" > "Extract .code".
   Do not delete anything. If asked to unlock SysNAND writing, say no.
6. The file is saved to SD:/gm9/out and ends with .dec.code

STEP 2 - Make the patch
1. Open MiiSkinPatcher.html in a browser on your computer.
2. Load your .dec.code file.
3. Pick your region, the skin tone to replace and the new color.
4. Click "Make code.ips".

STEP 3 - Install
1. Copy code.ips to SD:/luma/titles/<title ID>/
   EUR/AUS 0004001000022700    USA 0004001000021700
   JPN     0004001000020700    CHN 0004001000026700
   KOR     0004001000027700    TWN 0004001000028700
2. Hold SELECT while turning on the console.
3. Tick "Enable game patching" and press START to save.
4. Open Mii Maker and give your Mii the tone you replaced.

Every Mii with that tone will change. Works only in Mii Maker.
To uninstall, delete code.ips.
Please do not share your .dec.code file. It is Nintendo's code.
