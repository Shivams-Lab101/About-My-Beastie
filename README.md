# 💌 "What I Think About My Bestie" — A Friendship Surprise Website

A multi-page, scroll-through-style **friendship story website** where you click through heartfelt (and funny) messages about your best friend — ending with a tear-jerker message. 

> **Perfect for:** Surprising your bestie on their birthday, friendship day, or just because.  
> **Vibe:** Wholesome, silly, emotional, and 100% platonic-friendly. 😌

---

## 🎯 What is this?

This is a **click-through story** website. Each page shows:

- 📸 A photo of you and your bestie (or a cute image)
- 💬 A message about your friendship
- ➡️ A "What??" button that takes you to the next page

It's like a **slideshow of your friendship** — 14 pages of memories, inside jokes, and a final emotional message that will (hopefully) make your bestie cry happy tears. 😭❤️

---

## 📁 Project Structure

```
bestie-story/
│
├── index.html          # Landing page — your intro + "How??" button
├── page2.html          # Story page 2
├── page3.html          # Story page 3
├── page4.html          # Story page 4
├── page5.html          # Story page 5
├── page6.html          # Story page 6
├── page7.html          # Story page 7
├── page8.html          # Story page 8
├── page9.html          # Story page 9
├── page10.html         # Story page 10
├── page11.html         # Story page 11
├── page12.html         # Story page 12
├── page13.html         # Story page 13
├── page14.html         # Final page — the emotional ending
│
├── style.css           # Styles for index.html
├── page2.css           # Styles for story pages (page2–page14)
├── page3.css           # (Unused/redundant — see note below)
│
├── shivam.PNG          # Your photo (landing page)
├── shivambg.PNG        # Background for landing page
├── bg3.png             # Background for story pages
├── bg2.jpg             # Background (unused — page3.css)
│
├── hopelove.JPG        # Page 2 image
├── batman.JPG          # Page 3 image
├── angrybite.JPG       # Page 4 image
├── cute1.JPG           # Page 5 image
├── cutemeandshe.JPG    # Page 6 image
├── cutecat.JPG         # Page 7 image
├── goodgirl.JPG        # Page 8 image
├── meribeastie.JPG     # Page 9 image
├── lovethrow.JPG       # Page 10 image
├── meyou1.JPG          # Page 11 image
├── miss.JPG            # Page 12 image
├── youmind.JPG         # Page 13 image
└── meishi2.png         # Page 14 image (final page)
```

---

## 🛠️ How to Customize (For Your Own Bestie)

### 1. **Download / Clone this repo**

```bash
git clone https://github.com/yourusername/bestie-story.git
cd bestie-story
```

### 2. **Replace the images**

Each story page has its own image. Just drop in your own photos with the **same filenames** (or update the `src` in each HTML file):

| Page | File | Suggested photo |
|------|------|-----------------|
| Landing | `shivam.PNG` | Your photo |
| Page 2 | `hopelove.JPG` | You + bestie |
| Page 3 | `batman.JPG` | Funny/meme photo |
| Page 4 | `angrybite.JPG` | Playful/angry photo |
| Page 5 | `cute1.JPG` | Cute photo |
| Page 6 | `cutemeandshe.JPG` | Photo together |
| Page 7 | `cutecat.JPG` | Cat/cute photo |
| Page 8 | `goodgirl.JPG` | Sweet photo |
| Page 9 | `meribeastie.JPG` | Bestie photo |
| Page 10 | `lovethrow.JPG` | Fun photo |
| Page 11 | `meyou1.JPG` | Photo together |
| Page 12 | `miss.JPG` | Missing-you vibe |
| Page 13 | `youmind.JPG` | Thinking-of-you vibe |
| Page 14 | `meishi2.png` | Final emotional photo |

### 3. **Edit the messages**

Open each HTML file and change the `<h1>` text inside `.info`. For example, in `page2.html`:

```html
<h1>Do you know, She is the best person I have ever met in my life and you know?</h1>
```

Change it to your own message. Keep it short and punchy — the "And you know?" cliffhanger is what drives the clicks.

### 4. **Change the names**

Search for **"Shivam"** and **"Ishi"** across all HTML files and replace with your own names.

Also update the landing page title:
```html
<title>What I think about my bestie</title>
```

### 5. **Change the backgrounds**

- Landing page background → `style.css` → `background-image: url('shivambg.PNG');`
- Story pages background → `page2.css` → `background-image: url('bg3.png');`

Replace those files with your own.

### 6. **Test locally**

Just open `index.html` in your browser. No server or build tools needed.

### 7. **Host it for free**

#### GitHub Pages (recommended)
```bash
git add .
git commit -m "My bestie story website"
git push origin main
```
Then: **Settings → Pages → Source: Deploy from branch → main → /root** → Save.

Your site will be live at:
```
https://yourusername.github.io/bestie-story/
```

#### Netlify Drop
Drag the folder into [netlify.com/drop](https://app.netlify.com/drop) — done.

#### Vercel
```bash
npm i -g vercel
vercel
```

---

## 🎨 Customization Tips

| Want to change... | Where |
|-------------------|-------|
| Button text ("What??") | Every HTML file — search for `What??` |
| Button color | `page2.css` → `.btn button { background-color: #E75480; }` |
| Message box opacity | `page2.css` → `.info h1 { opacity: 0.8; }` |
| Background image | `page2.css` → `body { background-image: url('bg3.png'); }` |
| Font | `page2.css` → `font-family: 'Courier New', Courier, monospace;` |
| Image size | `page2.css` → `.img img { width: 350px; }` |
| Page margin | `page2.css` → `body { margin: 100px; }` |

---

## ⚠️ Known Issues & Fixes

### 1. **`page3.css` is unused**
`page3.html` links to `page2.css`, not `page3.css`. `page3.css` is a duplicate with a different background (`bg2.jpg`). You can safely **delete `page3.css`** or use it if you want page 3 to have a different background.

**To use it:** In `page3.html`, change:
```html
<link rel="stylesheet" href="page2.css">
```
to:
```html
<link rel="stylesheet" href="page3.css">
```

### 2. **Typo in `index.html`**
`<title>What I think about my beastie</title>` — "beastie" should be "bestie". Fix it:
```html
<title>What I think about my bestie</title>
```

### 3. **`<Em>` tag in `page8.html`**
```html
<h1>I always call her <Em>Good Girl</Em> when every she aggre to me on any topic.🤭 And you know?</h1>
```
`<Em>` should be `<em>` (lowercase). Also "when every she aggre" → "whenever she agrees". Fix:
```html
<h1>I always call her <em>Good Girl</em> whenever she agrees with me on any topic.🤭 And you know?</h1>
```

### 4. **Typos to fix (optional but nice)**
| File | Current | Should be |
|------|---------|-----------|
| `page2.html` | "Do you know, She is..." | "Do you know? She is..." |
| `page4.html` | "Some time she run to bite" | "Sometimes she runs to bite" |
| `page7.html` | "I always pary for her relatationship" | "I always pray for her relationship" |
| `page10.html` | "I always wounder that she live near me" | "I always wonder that she lives near me" |
| `page11.html` | "Some time i become chape" | "Sometimes I become cheap" |
| `page14.html` | "best person i have ever met in may life" | "best person I have ever met in my life" |
| `page14.html` | "I dont want to lost you" | "I don't want to lose you" |

### 5. **Images are case-sensitive on GitHub Pages**
`shivam.PNG` ≠ `shivam.png` on Linux servers. Make sure the filenames in your HTML match the actual file names **exactly** (including `.PNG` vs `.png` vs `.JPG` vs `.jpg`).

---

## 🎵 Want to add music?

The original project had a background music system. If you want to add it, drop a `bgmusic.mp3` in the folder and add this before `</body>` in `index.html`:

```html
<audio id="bgm" src="bgmusic.mp3" loop></audio>
<script>
  const bgm = document.getElementById('bgm');
  bgm.volume = 0.3;
  function startMusic() {
    bgm.play().catch(() => {});
  }
  startMusic();
  ['click', 'touchstart', 'keydown', 'scroll'].forEach(evt => {
    document.addEventListener(evt, startMusic, { once: true, passive: true });
  });
</script>
```

Browsers block autoplay, so it will start on the first click/tap/scroll. That's normal.

---

## 📜 License

Free to use, modify, and share for personal, non-commercial purposes.  
If you make something cool with it, tag me — I'd love to see it! ❤️

---

## 💌 Final Words

This site is a **friendship story** told one click at a time. It's silly, it's sweet, and it ends with a message that says: *"You're the best person I've ever met, and I don't want to lose you."*

That's the whole point. Go make your bestie cry happy tears. 🥺❤️

---

**Made with ❤️ by Shivam for Ishi**  
*Replace this line with your own credit.*
