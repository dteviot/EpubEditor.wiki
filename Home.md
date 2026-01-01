# Welcome to the EpubEditor wiki!


## How to unscramble ChrysanthemumGarden

When reading Epubs created from https://chrysanthemumgarden.com, you will find gibberish text between normal words and sentences.
This is because the site uses multiple substitution cyphers. The text is unscrambled by the browser using custom fonts.
And I think they keep generating new cyphers.

To obtain the decryption keys needed to unscramble an epub.
1. When you open EpubEditor,
2. BEFORE you click 'clean Chyrsanthemum Garden', Open the Chrome Dev tools and go to the Console tab.
3. Click 'clean Chyrsanthemum Garden"
4. On the console tab you should now see something like the image below. Make a note of the red lines with the text "Unknown cypher" (note, you might need to scroll up, they will probably be at the top of the list)
<img width="663" height="393" alt="image" src="https://github.com/user-attachments/assets/471377d2-77f2-4561-afde-1e091381c514" />


5. Unzip the epub. In the \OEBPS\Fonts folder there will be a set of woff2 files with the same name as the cyphers.
<img width="828" height="713" alt="image" src="https://github.com/user-attachments/assets/bcd516b2-aea8-4e3f-836b-aec8ed0fb5ca" />

6. You can then look at the fonts for the unknown cyphers with a font viewer such as https://opentype.js.org/glyph-inspector.html
e.g. This is what you see if you load the file Degoefaiuy.woff2

<img width="828" height="327" alt="image" src="https://github.com/user-attachments/assets/ac679b80-fc5e-46e7-ad1e-0c9a7524bf11" />


7. From this, you can get the decode key for the "Degoefaiuy" cypher.
e.g. From SwordShadesOfSunset's post, he gave the decode key for this cypher as
```javascript
decrypt("lMiDtBgoaKXzIhdLfGjQScPbTEHNemZkCxuRFUqvnJwsVyOrWYAp", "span[style*='Degoefaiuy']");
```

Basically, you take the letters from boxes 27 to 52, then the letters from boxes 1 to 26.

Once you have the decode key, you just add it to the rest of the keys in the script https://github.com/dteviot/EpubEditor/blob/master/mutators/chrysanthemumgarden-UnscrambleTextV2.js

And ideally, post it to https://github.com/dteviot/WebToEpub/issues/2173 for others to use.







