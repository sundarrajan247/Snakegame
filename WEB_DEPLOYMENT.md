# How to Deploy Your Snake Game to Web (GitHub Pages)

I have already set up the necessary code (`main.py` update) and automation (`.github/workflows/main.yml`) for you.

## Steps

### 1. Upload to GitHub
Follow the instructions in `GITHUB_GUIDE.md` to upload your files to GitHub.
**Make sure you include the hidden `.github` folder.**
- If you are dragging and dropping on the website, you might need to create the `.github/workflows/main.yml` file manually or ensure your system shows hidden files to select it.

**Alternative for Web Upload:**
1.  On your GitHub repo page, click **Add file** -> **Create new file**.
2.  Name it `.github/workflows/main.yml`.
3.  Copy the content from the local file `c:\Antigravity\Snake Game\.github\workflows\main.yml`.
4.  Commit the file.

### 2. Configure Settings
1.  Go to your repository **Settings**.
2.  Click **Pages** (in the sidebar).
3.  Under **Build and deployment**, keep the source as "Deploy from a branch".
4.  **Important**: The automation (Action) I created will automatically push a `gh-pages` branch for you *after the first successful run*.
    -   Wait a few minutes after uploading your code.
    -   Check the **Actions** tab to see if `Build and Deploy to Pages` is green.
    -   If it passed, come back to **Settings -> Pages**.
    -   Change the **Branch** to `gh-pages` and save.

### 3. Play!
GitHub will give you a link (usually `https://username.github.io/snake-game-python/`). Click it to play your game in the browser!
