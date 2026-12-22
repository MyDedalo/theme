# For an AI that builds a MyDedalo theme here

The person says in a sentence how it should look. You make it by changing two files: `mydedalo.json` and `theme.json`.
A theme is a list of colours and four choices, not CSS. Do not add styles, scripts, fonts or pictures: they do nothing, or are refused.

## Steps

1. `README.md`, part 2, says what each colour is for, and what `font`, `corners`, `spacing` and `icons` can be. Keep exactly these names, and give all of them in both `light` and `dark`.
2. Choose the page's colours first (`--bg`, then `--side`, `--fill`, `--sel`: small steps away from it), then the text, then `--ai` and `--danger`.
   Dark is a design of its own, not light turned round.
3. Work out the contrast (WCAG) and correct until all of this holds, in light and in dark:
   - at least 4.5: `--text` on `--bg`, `--side`, `--sel`, `--fill`; `--muted` on `--bg`, `--side`, `--fill`; `--bg` on `--text-hover`; `--ai` on `--bg`
     and `--ai-soft`; `--danger` on `--bg` and `--danger-soft`; `--on` on `--danger` and `--danger-hover`;
   - at least 3: `--edge` and `--accent` on `--bg`.
4. Keep `--danger` a colour of warning, and `--ai` different from it and from `--text`.
5. Fill in `mydedalo.json` (keys and tags: `REFERENCE.md`): a new `name` that stays for good, `title`, a true `description` of at most 200 characters, `tags` with `look`.
   Ask the person which name to use as `author`; do not guess it.
6. Run `python3 check.py` until it says "Good". Then ask the person to open `preview.html` and choose `theme.json` in it, and to open
   the same file in MyDedalo: Settings, Appearance, "Open a theme file".
7. Rewrite the first lines of `README.md`: how the theme looks.

## Do not

- write addresses, `url()`, `var()`, gradients or slashes as a value: only colours, such as `#1f5a63`. Only `--scrim` may let something through: `rgba(0, 0, 0, 0.6)`;
- change `check.py`, `.github/`, `preview.html` or `REFERENCE.md`;
- write that MyDedalo made, checked or approved it, or use that name in the title, name or author.

After each change that people should get: a higher `version`, and `changes` in `mydedalo.json` with what is new.
