First browse to `/usr/share/fonts` where your fonts are stored. then pick a font (fontawesome/fa is often a good choice, there's also notosanssymbols)

Drop your selected font onto this page: https://fontdrop.info/?darkmode=true

This will allow you to view all the font glyphs and their associated unicode value.

Here's an example potential replacement for the loop symbol for instance:

![25-06-0-chromium](https://github.com/user-attachments/assets/b2116d62-3667-48c0-8d27-346b530d123d)

Once you have this unicode value you can test it in a terminal to make sure it will look right.

![25-06-4-kitty](https://github.com/user-attachments/assets/7b173fd8-116a-4417-91e9-ee2e6b2e1562)


After that, to get the mpv compatible decimal code run this (where F021 is the unicode value for our target glyph):

```bash
echo -e \uF021 | od -An -t u1 | sed 's: :\\\:g' | sed 's:\\\\\\\.*::g'
```
<details>
<summary>Alternate method for unicode values that contain more than 4 characters (like 01F5D8)</summary>

If the unicode value is more than 4 characters the bash command will not work. I have not been able to find a bash command that'll work with more than a 4 character unicode, therefore you will have to use a lua script to do it.

```lua
glyph='\u{01F5D8}' output=''
for i = 1, #glyph do output = output .. '\\' .. string.byte(glyph, i) end
print(output)
```

Which can be executed with `lua script.lua`
</details>

You should get a code like this: `\239\128\161`

Which you can then place in `~/.config/mpv/scripts/osc.lua` under `local icons = {` to replace the icon for one of the buttons defined in there.

Like so:
![25-06-2-featherpad](https://github.com/user-attachments/assets/5c96957f-9c24-41c6-8bf5-3851e84bc506)

And now my loop icon has been replaced with the example icon:
![25-06-3-mpv](https://github.com/user-attachments/assets/4c10bd20-4e7e-4abf-a55f-0ab06e6d4e47)

