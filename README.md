# Your Private AI Advisory Board

Three AI advisors you can talk to any time, right inside Claude Code:

- **Alex Hormozi** for the money side: offers, pricing, lead gen, sales and scaling.
- **Rick Rubin** for taste and creativity: what to make, what to cut, whether the thing you built is actually good or just finished.
- **Naval Ravikant** for the long game: wealth, leverage, judgment and thinking clearly about big decisions.

Each one is a Claude Code "skill" built on that person's books, talks and interviews. You install them once, then call them whenever you want a second opinion. They answer in that person's actual style.

---

## What you need before you start

1. **A Claude subscription** (Pro or Max).
2. **Claude Code** installed on your computer.

If you don't have Claude Code yet, install it first by following Anthropic's official guide (search "install Claude Code" or open the Claude Code docs). Get it working so you can open it and type a command, then come back here. The rest takes about 30 seconds.

---

## Install in 5 steps

### Step 1. Download this bundle
At the top of this page, click the green **Code** button, then **Download ZIP**. Save it somewhere easy like your Desktop.

### Step 2. Unzip it
Double-click the downloaded file to unzip. You'll get a folder containing three folders (`naval`, `hormozi`, `rubin`) and this README.

### Step 3. Open your Claude Code skills folder
This is where Claude Code looks for skills:

- **Mac:** `~/.claude/skills/`
  (In Finder, press `Cmd+Shift+G` and paste `~/.claude/skills`)
- **Windows:** `C:\Users\YOUR-NAME\.claude\skills\`
  (Replace `YOUR-NAME` with your Windows username)

If there's no `skills` folder inside `.claude`, just create one and name it `skills`.

### Step 4. Drag the three folders in
Drag `naval`, `hormozi` and `rubin` from the unzipped folder into your `skills` folder. Keep the `SKILL.md` file inside each one. When you're done it should look exactly like this:

```
.claude/
  skills/
    naval/
      SKILL.md
    hormozi/
      SKILL.md
    rubin/
      SKILL.md
```

The folder name (`naval`) and the file name (`SKILL.md`) both matter. Don't rename them.

### Step 5. Restart Claude Code
Close it fully and open it again so it picks up the new skills.

---

## Check it worked

Open Claude Code and type:

```
/naval
```

If you see Naval come up as a command, you're done. Do the same with `/hormozi` and `/rubin`.

---

## How to use them

Type a slash command, then whatever's on your mind:

```
/naval should I take on a co-founder or stay solo?
/hormozi my offer isn't converting, here's the landing page
/rubin this piece of content feels off and I can't tell why
```

Each advisor digs underneath the surface question before answering.

**The board move:** run the same decision past all three. Hormozi pressure-tests the economics, Rubin checks whether it's true to you, Naval checks the long game. One question, three angles.

---

## If something's not working

**The command doesn't show up.**
Check the folder structure matches the picture in Step 4 exactly. The most common mistake is dragging the `SKILL.md` file in on its own without its folder, or having an extra folder layer (like `naval/naval/SKILL.md`). It must be `skills/naval/SKILL.md`.

**Still nothing after fixing the folders.**
Make sure you fully closed and reopened Claude Code (Step 5). A reload isn't always enough; quit it completely.

**Can't find the `.claude` folder.**
It's hidden by default. On Mac press `Cmd+Shift+.` in Finder to show hidden files. On Windows, turn on "Hidden items" in the File Explorer View menu. It lives in your home / user folder.

---

## Credit

The idea and these advisor skills come from **"Your Private AI Board" by Ahmed Alassafi (Altari)**. Full guide: https://altari.ai/guide/advisors

I'm just sharing how I installed them and use them day to day. All credit to Ahmed for building them.

---

## Who shared this

Ben Tan, building in public.
Instagram: [@heybentan](https://instagram.com/heybentan)
