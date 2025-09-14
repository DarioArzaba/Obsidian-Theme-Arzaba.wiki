I want to preface this by saying: I love Obsidian. Or more specifically, I love the idea it represents. For writers, programmers, and knowledge seekers, the promise of a tool like this is nothing short of tantalizing. So first off, thank you to the [Obsidian team](https://obsidian.md/about) for maintaining and updating such an incredible tool. ❤️ 

# Why

> TL;DR: I was bored, like obsidian and wanted to take my customization to the go to the next level. 

Obsidian has helped me so much that I wanted to give something back to the community. As much as I’d love to contribute something big and practical, I decided to start small: with a theme. But before diving in, I didn’t want to accidentally recolor an existing design. So (like any normal person would do lol) I went ahead and looked through the active themes, [roughly 360 of them](https://github.com/DarioArzaba/Obsidian-Theme-Arzaba/wiki/Theme-Classification). Here is what I learned:

1. Obsidian is extremely customizable. 
   * Everybody should make it their own, customization is part of its essence. Whether it’s changing the accent color, tweaking a downloaded theme with [Style Settings plugin](https://github.com/mgmeyers/obsidian-style-settings), or going all in and [building your own](https://docs.obsidian.md/Themes/App+themes/Build+a+theme), the process is simple, fun, and surprisingly rewarding.
2. Every theme is unique. 
   * They aren’t just utilitarian, they’re expressions of the taste, personality, and even mood of the authors and users. A theme is often less about strict functionality and more about capturing a vibe or aesthetic. 
3. The CSS code itself is wildly varied.
   * Some themes are beasts with deeply thought-out scope and structure like [Blue Topaz](https://github.com/PKM-er/Blue-Topaz_Obsidian-css/blob/master/theme.css), while others are lean and minimalistic, like [Cocoa](https://github.com/incantatem2/Obsidian-cocoa/blob/main/theme.css). Both have their place, and seeing them side by side in the theme browser is a reminder of just how diverse the approaches can be.
4. I started to define what I wanted for myself. 
   * For me, that meant a very dark, high-contrast base with a palette of vibrant colors. Up to now, I've been using a heavily modified version of the [Vicious ](https://github.com/zaheralmajed/vicious-theme-obsidian/tree/main) theme. But I realized I wanted something that felt mine with good typography, readable, and *very* colorful without feeling chaotic.
5. Themes age surprisingly well. 
   * While some older ones rely on macOS-only transparency effects or are a bit outdated, many themes from the earliest days of Obsidian still work out of the box without any major updates.
6. All themes **must** include the words *minimal, lightweight, subtle, clean, simple, modern, cozy, sleek and colorful* somewhere in their README.
7. Broadly speaking, you can classify the themes [into about 18 categories](https://github.com/DarioArzaba/Obsidian-Theme-Arzaba/wiki/Theme-Classification).

# How

Building a basic Obsidian theme comes down to three things: a color palette, a font, and a test note. For testing, use a file that includes every Markdown element. My [Obsidian Markdown Syntax Test File](https://gist.github.com/DarioArzaba/f33a8beb2864310c9133d1dd81d14bd5) works well. Open a note in source mode, paste it in, and you can see how your theme handles headings, lists, tables, code, and more.

Typography and color define the feel of the editor, so start with those. Borders and spacing can wait until later, since changing them too early usually makes the theme look broken compared to the default.

The best entry point is [Obsidian’s theming guide](https://docs.obsidian.md/Themes/App+themes/Build+a+theme). It provides a template repo and shows how to override CSS variables instead of targeting classes directly. The [CSS variables reference](https://docs.obsidian.md/Reference/CSS+variables/CSS+variables) lists all available options, but you’ll often need to check default values in the developer console or use community reference files like [this one](https://github.com/benjaminezequiel/playground-theme/blob/master/src/utils/var_reference.scss). The [unofficial Obsidian Hub documentation](https://publish.obsidian.md/hub/04+-+Guides%2C+Workflows%2C+%26+Courses/Guides/Default+Obsidian+Theme+Colors) and the [Hub theming guides](https://publish.obsidian.md/hub/04+-+Guides%2C+Workflows%2C+%26+Courses/Guides/How+to+Style+Obsidian) are also useful to keep on hand.

You don’t need advanced CSS. Variable overrides and the MDN [CSS reference](https://developer.mozilla.org/en-US/docs/Web/CSS) are enough to cover almost everything.

## Theme design

I set out to create a theme that would work out of the box. My initial plan was simple: define a default version with a main color palette and font, and then add additional variants accessible through the Style Settings plugin. After researching existing themes, I ended up with seven distinct variants:

1. **Default**: Modern, high-contrast dark theme with vibrant colors. Designed for long writing sessions while maintaining clear visual differentiation.
2. **Ivy**: Soft pink theme using muted pastels for a gentle, feminine aesthetic.
3. **Wiki**: Clean white and blue design inspired by Wikipedia’s layout.
4. **Black and White**: Pure monochrome theme emphasizing bold typography and impactful headers, like a newspaper.
5. **Future**: Cyberpunk-inspired theme with bright neon colors and modern but still readable fonts.
6. **Retro-Hacker**: 1980s CRT computer aesthetic. This one prioritizes atmosphere over readability.
7. **Past**: Soft brown theme with the warm, textured feel of old printed books.

## Font

To pick fonts for the theme, I started by browsing Google Fonts. There are plenty of other good sites for finding typefaces, such as [Best Free Fonts](https://bestfreefonts.com/), [FontSquirrel](https://www.fontsquirrel.com/), and [Font Collector](https://www.font-collector.com/). For my purposes Google Fonts was enough, especially combined with preview tools like [Eric Mathison’s previewer](https://eric-mathison.github.io/google-fonts-previewer/) and [Maper77’s previewer](https://maper77.github.io/Select2-Google-Fonts/), which made it easy to compare fonts in context before deciding.

Since Obsidian themes [require local embedding](https://docs.obsidian.md/Themes/App+themes/Embed+fonts+and+images+in+your+theme), I converted the fonts using [Greg’s base64 converter](https://hellogreg.github.io/woff2base/). Other tools like [Transfonter](https://transfonter.org/) also work, but they have limits and sometimes produce slightly inconsistent results.

My first draft used the following font sets:

|Set|Main Text|Interface|Monospace|Inline Title|Titles|
|---|---|---|---|---|---|
|Default|Open Sans|Nunito|Source Code|Nunito|Nunito|
|Ivy|Quicksand|Playwrite DE Grund|Inconsolata|Merriweather|Merriweather|
|Wiki|Arial|Noto Sans|IBM Plex Mono|Times New Roman|Times New Roman|
|Black and White|Roboto|Labrada|Cascadia Code|Texturina|Playfair Display|
|Future|Orbit|Ubuntu Mono|Share Tech Mono|Fira Code|Ubuntu Mono|
|Retro|VT323|VT323|VT323|VT323|VT323|
|Past|Cantarell|Cantarell|Cutive Mono|Pirata One|Cantarell|

However, embedding all of these fonts introduced too much overhead. To avoid performance issues, I consolidated the sets by reusing the monospace font where possible and mixing in a smaller number of carefully chosen families. The final selection looked like this:

|Set|Main Text|Interface|Monospace|Inline Title|Titles|
|---|---|---|---|---|---|
|Default Dark|Open Sans Light|Open Sans Light|Source Code Pro|Open Sans Light|Open Sans Light|
|Default Light|Open Sans Regular|Open Sans Regular|Source Code Pro|Open Sans Regular|Open Sans Regular|
|Ivy|Quicksand|Playwrite DE Grund|Source Code Pro|Playwrite DE Grund|Playwrite DE Grund|
|Wiki|sans-serif (Arial)|sans-serif (Arial)|IBM Plex Mono|serif|serif|
|Black and White|Cormorant|Cormorant|IBM Plex Mono|Playfair Display|Playfair Display|
|Future|Orbit|Orbit|Share Tech Mono|Share Tech Mono|Share Tech Mono|
|Retro|VT323|VT323|Cutive Mono|VT323|VT323|
|Past|Gentium|EB Garamond|Gentium|EB Garamond|EB Garamond|

I also considered creating a custom typeface from scratch. If I go down that route later, I’ll likely use [FontForge](https://fontforge.org/en-US/), which is a solid open-source tool for designing and editing fonts.

## Colors

I used several tools from this [awesome color palette collection](https://github.com/Siddharth11/Colorful) to choose colors for each theme. [Make Tints and Shades](https://maketintsandshades.com/) helped me find good variations of specific hex codes, [Material UI Colors](https://materialui.co/flatuicolors) provided solid foundational color ideas, and [Color Hex Palettes](https://www.color-hex.com/color-palettes/) helped me discover good color combinations. I also used the [Hex Color Visualiser](https://lawlesscreation.github.io/hex-color-visualiser/) to see how the final colors looked together using a list of hex codes. The final variant palettes look like this:

### Default Dark

<img alt="image-2" src="https://github.com/user-attachments/assets/df7604f0-1a25-4bf1-8f03-2d14dd6b6ad6" />

### Default Light

<img  alt="image-1" src="https://github.com/user-attachments/assets/4ee7b5a2-495c-43e3-8613-4ba9ccf53b1f" />

### Ivy Light

<img alt="image-3" src="https://github.com/user-attachments/assets/fc657bc4-0a1d-4bbb-8d58-aab9f51dc5c9" />

### Ivy Dark

<img  alt="image-4" src="https://github.com/user-attachments/assets/b32a8779-cb9a-4e28-b0a4-16964500cdb5" />

### Wiki Light

<img  alt="image-5" src="https://github.com/user-attachments/assets/a7745866-3786-4881-8de2-24898781ccc2" />

### Wiki Dark

<img  alt="image-6" src="https://github.com/user-attachments/assets/7f5642b9-87e3-4c1b-8c0c-4c492cb252db" />

### Black and White Light

<img  alt="image-7" src="https://github.com/user-attachments/assets/f9e1d0b5-ee7d-4799-a211-b5a45bd92721" />

### Black and White Dark

<img  alt="image-8" src="https://github.com/user-attachments/assets/6d3030cb-0029-4cbe-b814-817426ed76a3" />

### Future Light

<img  alt="image-9" src="https://github.com/user-attachments/assets/9bd6bbbc-24c7-4f25-9681-59b193223261" />

### Future Dark

<img  alt="image-10" src="https://github.com/user-attachments/assets/1a7360ac-4721-46ec-bcd7-7a9b9bac5330" />

### Retro Light

<img  alt="image-11" src="https://github.com/user-attachments/assets/fc6ffeb9-a3cf-4c7f-8109-32c2347feac8" />

### Retro Dark

<img  alt="image-14" src="https://github.com/user-attachments/assets/418603ef-2d8a-4e6f-ac5f-10790accf546" />

### Past Light

<img  alt="image-12" src="https://github.com/user-attachments/assets/f101b2b9-d7d3-494a-99eb-a475dcbd4e51" />

### Past Dark

<img  alt="image-13" src="https://github.com/user-attachments/assets/29ea6e3d-0711-456b-948f-8ee06fa170a8" />

