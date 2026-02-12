# WhatsApp Family Chat → Digital Photo Album

Turn any WhatsApp group chat export into a beautiful, live digital photo album website — in one prompt.

**[Live example →](https://singular-kheer-47a280.netlify.app)**

---

## How to use

1. Export your WhatsApp chat: open the group → ⋮ menu → **More → Export chat → Include media**
2. Unzip the exported folder on your computer
3. Open [Claude Code](https://claude.ai/code) in that folder
4. Paste the prompt below

---

## The Prompt

```
# WhatsApp Family Chat → Digital Photo Album

## What to do
I have a WhatsApp chat export folder on my computer. It contains a `_chat.txt` file, photos (.jpg), and videos.
Your goal is to create a beautiful digital photo album website from it and deploy it live so I can share a link with my family.

## Working directory
The chat folder is at: [PASTE THE FULL PATH TO YOUR CHAT FOLDER HERE]
e.g. /Users/yourname/Downloads/WhatsApp Chat - Family Group

## Step 1 — Read and understand the chat
- Read `_chat.txt` (it may be large, read it in chunks of 200 lines at a time)
- Identify all family members: their names, nicknames, relationships, personalities
- Identify key events of the year: birthdays, holidays, trips, milestones
- Build a clear picture of who is who before touching any photos

## Step 2 — Select 30–50 photos
- List all .jpg files in the folder
- View them using the Read tool (it renders images visually)
- Pick the best 30–50 from the past year, aiming for a good mix:
  - Children alone, adults alone, couples, full family groups
  - Milestone events (birthdays, holidays, first days of school, etc.)
  - Candid everyday moments alongside formal celebrations
  - A range of settings: indoors, outdoors, travel, beach, home
- Skip blurry photos, screenshots, memes, and non-family content

## Step 3 — Create the album HTML
Write a single `album.html` file in the chat folder using Python (NOT the Write tool directly — see note below).
The album must include:

**Design:**
- Warm, family-album aesthetic (cream/gold/rose color palette)
- Google Fonts: Heebo (Hebrew) + Playfair Display
- Fully responsive — looks good on mobile and desktop
- Smooth hover effects on photo cards
- Dark cover page with the family name and year in large type

**Structure:**
- Cover page with family name and year
- Family member introduction section (cards with emoji, name, role)
  - Group cards by nuclear family: parents together, then each child's family unit
  - List grandchildren under their correct parents (not mixed up)
- Photos organized into themed chapters, e.g.:
  - "When We Were All Together"
  - "Birthdays"
  - "Champion Kids"
  - "Holidays & Celebrations"
  - "Trips & Landscapes"
  - "Art, Love & Longing"
  - etc.
- Each photo card shows: the photo, a date, a caption, and a real quote pulled from the chat context
- Mix of grid layouts: 2-col, 3-col, hero/featured, horizontal scroll strips

**Important — writing the file correctly:**
Do NOT use the Write tool to create album.html — it sometimes creates a directory instead of a file.
Instead, write the HTML using Python:

```python
import os
path = os.path.join("/path/to/chat/folder", "album.html")
with open(path, "w", encoding="utf-8") as f:
    f.write("""...full HTML content...""")
print("Written:", os.path.getsize(path), "bytes")
```

After writing, verify it is a file (not a directory):

```python
import os
p = "/path/to/chat/folder/album.html"
print("is file:", os.path.isfile(p))   # must be True
print("is dir:", os.path.isdir(p))     # must be False
```

If it is a directory (this can happen), extract the content and fix it:

```python
import os, shutil
inner = os.path.join(p, "index.html")  # content ends up here
with open(inner, "r", encoding="utf-8") as f:
    content = f.read()
shutil.rmtree(p)
with open(p, "w", encoding="utf-8") as f:
    f.write(content)
print("Fixed!")
```

## Step 4 — Deploy to Netlify

**Why not deploy the whole folder:**
The chat folder is typically 500MB–1GB (too large). Only deploy the album HTML + the ~40 photos it references.

**4a — Build a minimal deploy folder:**

```python
import os, shutil, re

src = "/path/to/chat/folder"
dst = os.path.expanduser("~/Downloads/album-deploy")

if os.path.exists(dst):
    shutil.rmtree(dst)
os.makedirs(dst)

with open(os.path.join(src, "album.html"), "r", encoding="utf-8") as f:
    html = f.read()

# Save as index.html so the root URL opens the album directly
with open(os.path.join(dst, "index.html"), "w", encoding="utf-8") as f:
    f.write(html)

# Copy only the images referenced in the HTML
imgs = re.findall(r'src="([^"]+\.jpg)"', html)
for img in imgs:
    sp = os.path.join(src, img)
    if os.path.exists(sp):
        shutil.copy2(sp, os.path.join(dst, img))

total = sum(os.path.getsize(os.path.join(dst, f)) for f in os.listdir(dst))
print(f"Deploy folder: {len(imgs)} images, {total/1024/1024:.1f} MB")
```

**4b — Install Netlify CLI (if not installed):**

```bash
npm install -g netlify-cli
```

**4c — Log in to Netlify:**

```bash
netlify login
```
(This opens a browser — approve access, then return here.)

**4d — Find the correct site ID:**
The Netlify project URL looks like: `https://app.netlify.com/projects/singular-kheer-47a280`
But the --site flag needs the UUID, not the project name. Run:

```bash
netlify sites:list
```
Copy the UUID (format: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`) for your project.

**4e — Deploy:**

```bash
netlify deploy --prod --dir "$HOME/Downloads/album-deploy" --site YOUR-UUID-HERE
```

**4f — Share the live URL:**
After deploy you will see: `https://your-project-name.netlify.app`
That is the link to share with your family.

## Notes
- All photo captions must use real quotes or context pulled from `_chat.txt` — nothing invented
- If the family chat is in Hebrew, support RTL (dir="rtl") in the HTML
- The album should work offline too (no external JS dependencies, only Google Fonts CDN)
- The deploy folder should stay under 50MB for fast uploads
```

---

## Requirements

- [Claude Code](https://claude.ai/code) — the AI that runs the whole process
- [Node.js](https://nodejs.org) — needed to install the Netlify CLI
- A free [Netlify](https://netlify.com) account — for hosting
- A WhatsApp chat exported with media included

## Credits

Built and tested by [@regevaz](https://github.com/regevaz)
