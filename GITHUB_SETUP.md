# GitHub Setup Instructions

Follow these steps to get your portfolio live on GitHub Pages:

## Method 1: Direct Upload (Easiest)

1. **Go to GitHub.com** and sign in
   
2. **Create a new repository**:
   - Click the "+" icon in the top right
   - Select "New repository"
   - Repository name: `portfolio` (or `yourusername.github.io` for custom subdomain)
   - Make it **Public**
   - ✅ Check "Add a README file"
   - Click "Create repository"

3. **Upload your files**:
   - In your new repository, click "Add file" → "Upload files"
   - Drag and drop these files:
     - `index.html` (your portfolio)
     - `.gitignore`
     - `README.md`
   - Scroll down and click "Commit changes"

4. **Enable GitHub Pages**:
   - Go to repository Settings (top menu)
   - Click "Pages" in the left sidebar
   - Under "Source", select:
     - Branch: `main`
     - Folder: `/ (root)`
   - Click "Save"

5. **Get your URL**:
   - GitHub will show you the URL where your site is published
   - It will be: `https://yourusername.github.io/portfolio/`
   - (If you named it `yourusername.github.io`, it will be `https://yourusername.github.io/`)

6. **Wait a few minutes** for the site to deploy, then visit your URL!

---

## Method 2: Using Git Command Line

If you have Git installed:

```bash
# 1. Navigate to this folder in terminal
cd /path/to/outputs/folder

# 2. Initialize git repository
git init

# 3. Add all files
git add .

# 4. Make your first commit
git commit -m "Initial commit - Portfolio website"

# 5. Create a repository on GitHub (through the website)
#    Then connect it with this command (replace with your username):
git remote add origin https://github.com/yourusername/portfolio.git

# 6. Push to GitHub
git branch -M main
git push -u origin main

# 7. Enable GitHub Pages in repository settings (see Method 1, step 4)
```

---

## Adding a Custom Domain (Optional)

If you own a domain like `irfanrafeek.com`:

1. **In your GitHub repository**:
   - Go to Settings → Pages
   - Under "Custom domain", enter your domain
   - Click "Save"

2. **In your domain registrar** (Namecheap, GoDaddy, etc.):
   - Add these DNS records:
     ```
     Type: A
     Host: @
     Value: 185.199.108.153
     
     Type: A
     Host: @
     Value: 185.199.109.153
     
     Type: A
     Host: @
     Value: 185.199.110.153
     
     Type: A
     Host: @
     Value: 185.199.111.153
     ```

3. Wait 24-48 hours for DNS to propagate

---

## Troubleshooting

**Site not loading?**
- Wait a few minutes after enabling Pages
- Check that `index.html` is in the root directory
- Verify the repository is Public

**404 Error?**
- Make sure the file is named `index.html` (not `index.htm`)
- Check Settings → Pages to ensure it's enabled

**Need help?**
- Check GitHub Pages documentation: https://pages.github.com/
- GitHub Support: https://support.github.com/

---

## What's Next?

- ✅ Your portfolio is live!
- Update content by editing `index.html` and pushing changes
- Add more projects by duplicating the project card structure
- Consider adding analytics (Google Analytics, Plausible, etc.)
- Share your portfolio URL on LinkedIn, resume, and social media

Enjoy your new portfolio! 🎉
