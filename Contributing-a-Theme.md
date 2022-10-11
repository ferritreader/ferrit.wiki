### Important note

This page is adapted from the page [Contribute a theme](https://github.com/spikecodes/libreddit/wiki/Contribute-a-Theme) on the Libreddit wiki.

## Adding a theme

You must have a basic knowledge of CSS and GitHub to contribute themes.

Themes are defined in separate files in `static/themes/`. To add a theme, add a CSS file like the one below to that directory in this format (replace the class name and variable values with the correct one for your theme):
```css
/* Light theme setting */
.light {
	--accent: #009a9a;
	--green: #00a229;
	--text: black;
	--foreground: #f5f5f5;
	--background: #ddd;
	--outside: #ececec;
	--post: #eee;
	--panel-border: 1px solid #ccc;
	--highlighted: white;
	--visited: #555;
	--shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}
```

Then, [open a PR](https://github.com/libbacon/ferrit/compare) to request addition of your new theme to the code base.