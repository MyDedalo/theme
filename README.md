# Make a theme for MyDedalo

A theme is a list of colours, one for light and one for dark, and four choices: letters, corners, spacing and icons. It has no code and no CSS, and
it cannot see anybody's data.

This one is complete: **Warm paper**, cream by day and dark brown by night. Change it into yours. It takes about ten minutes.

## 1. Make your own copy

You need a free GitHub account.

1. At the top of this page choose **Use this template**, then **Create a new repository**.
2. Give it a name, choose **Public**, and create it.

You can do this as often as you like: one repository for each add-on.

**If you use Fork instead**, that works too, but GitHub allows only one fork for each account, and it switches two things off in
a fork. Turn them on: **Actions**, then the button that enables workflows; and **Settings**, **General**, **Features**, then
**Issues**, so that people can report problems.

## 2. Change it

Open a file, choose the pencil, change it, and commit. There are two that matter:

- **`mydedalo.json`** says what it is. Change `name`, `title`, `description`, `author` and `tags`. The name stays the same for good.
- **`theme.json`** holds the colours. Write them as `#fbf6ec`, or `rgba(0, 0, 0, 0.6)`. Give every colour in both `light` and `dark`;
  one that you leave out is that of the original look.

| Name | What it colours |
|---|---|
| `--bg`, `--side`, `--fill`, `--sel` | The page, the sidebar, what is under the pointer, the page you are on |
| `--text`, `--muted`, `--text-hover` | Text, quiet text, a black button under the pointer |
| `--accent` | The main colour: main buttons, what is switched on, the newest bar in charts. The text on it is chosen by MyDedalo |
| `--line`, `--edge`, `--bar` | Thin lines, borders of fields, the bars of earlier days in charts |
| `--ai`, `--ai-soft` | What your AI did: text, and the colour behind it |
| `--danger`, `--danger-hover`, `--danger-soft`, `--on` | Errors and Delete, the same under the pointer, behind an error, text on Delete |
| `--scrim` | The veil over the page behind a dialog |

Below the colours are four choices. Each may be left out.

| Name | What it can be |
|---|---|
| `font` | `schibsted` (ours), `inter`, `atkinson` (for weak eyes), `nunito`, `source-serif`, `jetbrains-mono`, `device` (the font of the device) |
| `corners` | `square`, `soft`, `round`, `extra` |
| `spacing` | `tight`, `normal`, `roomy` |
| `icons` | `line`, `light`, `bold`, `sharp`, `tinted` |

**You can also make it in MyDedalo:** Settings, Appearance. Choose until you like it, then **Save as a theme file**, and put that file here as `theme.json`.

Where two colours are too close to read, MyDedalo shows a stronger one than yours. Better to choose strong ones yourself: the preview says which are weak.

The MyDedalo logo at the top left stays as it is in every theme.

**Or let an AI write it.** Give it this repository and one sentence, such as "a theme like a forest in the morning". [AGENTS.md](AGENTS.md) tells it how.

## 3. Look at it

Download your repository (**Code**, then **Download ZIP**), unpack it, open `preview.html` in a browser, and choose your `theme.json`
there. You see a small page in light and in dark, and whether every text can be read. It sends nothing anywhere. To see all of MyDedalo in it:
Settings, Appearance, **Open a theme file**. Only you see it.

## 4. Test it

GitHub checks your add-on each time you save. Open **Actions** and the newest run: a green tick means it is right. If not, the page
of the run says what is wrong, and where.

On your own computer, with Python 3.10 or newer: `python3 check.py` (on Windows `python check.py`). It is the same check that
MyDedalo makes when an entry is added.

This checks that it is a theme and nothing else. Whether it can be read, the preview says.

## 5. Hand it in

1. Is the tick under **Actions** green, and your name in `mydedalo.json`?
2. Open the page of your newest commit (**Commits**, then the top one) and copy its whole id: 40 letters and digits.
3. Fill in [the form](https://github.com/MyDedalo/marketplace/issues/new?template=hand-in.yml).

We add exactly this commit. What you change afterwards reaches nobody until you hand it in again, with a higher `version`.
At first people see **Not checked**. When one of us has read it, they see **Checked by MyDedalo**, with the date and what we looked at. A new version
is "Not checked" again; until then, people who have the checked one keep it. We cannot promise when we get to it.

People may install a theme before we have looked at it, after a warning.

**What we look at in a safety check**

- Every text can be read, in light and in dark. The preview shows no "Too weak".
- Nothing is hidden: errors, Delete, and what your AI did look different from the rest.
- Nobody could take it for somebody else's, or for one of ours.

## Licence

MIT, see [LICENSE](LICENSE): everybody may use and change it, also what you make from it. You may choose another licence for your own work.
Then change `licence` in `mydedalo.json`, add its text, and keep our notice for the parts that came from here.
