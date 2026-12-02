CLYRA APPLICATION PORTFOLIO - QUICK START

1. Extract this ZIP file.
2. Open VS Code.
3. Select File > Open Folder and choose the extracted "clyra_portfolio" folder.
4. Open index.html and replace every placeholder:
   - Your Name
   - YOUR_GITHUB_USERNAME
   - YOUR_LINKEDIN_USERNAME
   - YOUR_EMAIL@example.com
5. Replace generic GitHub project links with the correct repository URLs.
6. Check that every listed skill and project is accurate and that you can explain it.
7. Preview: install the "Live Server" extension in VS Code, right-click index.html,
   and select "Open with Live Server".

PUBLISH WITH GITHUB PAGES

1. Sign in to GitHub.
2. Create a new public repository named: your-github-username.github.io
   (replace with your actual GitHub username).
3. In VS Code, open Terminal > New Terminal.
4. Run these commands from this project folder:

   git init
   git add .
   git commit -m "Create personal portfolio"
   git branch -M main
   git remote add origin https://github.com/YOUR_GITHUB_USERNAME/YOUR_GITHUB_USERNAME.github.io.git
   git push -u origin main

5. On GitHub, open the repository > Settings > Pages.
6. Under "Build and deployment", choose "Deploy from a branch".
7. Select branch "main" and folder "/ (root)", then click Save.
8. Wait a few minutes. Your site should appear at:
   https://YOUR_GITHUB_USERNAME.github.io/

If Git asks you to sign in, complete the GitHub authentication prompt.
Do not put passwords or access tokens in the commands or in your website files.
