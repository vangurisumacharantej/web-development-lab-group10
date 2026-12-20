Experiment 10 - deployment instructions

This is a plain static site. There is no build command. The publish directory is the site folder (repository root if you create the Git repository inside this folder).

GitHub Pages:
1. Create an empty GitHub repository.
2. From this folder, add that repository as origin and push branch main.
3. In the repository, open Settings > Pages. Set source to Deploy from a branch, choose main and /(root), then save.
4. Wait for the Pages deployment. Open the published URL and record it.

Netlify:
1. In Netlify choose Add new site > Import an existing project.
2. Connect GitHub and select the same repository.
3. Keep build command empty; set publish directory to . (repository root). Deploy the site.
4. Open the generated Netlify URL and record it.

Update verification:
After both first deployments are live, change the main heading in index.html, commit and push the change. Wait for both deployment statuses to finish, refresh both URLs, and capture the changed heading on each site.

Do not put passwords, tokens, private student details, or other secrets in this public static site.

