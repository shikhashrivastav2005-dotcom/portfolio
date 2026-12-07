# Data Analyst Portfolio Website

A responsive, dark-blue-and-white portfolio starter built with HTML, CSS and JavaScript.

## Files
- `index.html` — page content and sections
- `style.css` — layout, colors and responsive styling
- `script.js` — mobile navigation and current year
- `assets/` — put your resume PDF and project screenshots here

## Step 1: Personalize the content
Open `index.html` in VS Code and use Find/Replace:
- Replace `Your Name` and `YourName` with your preferred display name.
- Replace `your.email@example.com` with your professional email.
- Replace LinkedIn and GitHub placeholder links with your profile URLs.
- Add your college name and graduation year.
- Replace each `https://github.com/` project link with the actual repository or dashboard URL.
- Edit project descriptions so they accurately describe what you have completed.

## Step 2: Add your resume
Export your resume as a PDF and save it as:
`assets/Your_Name_Resume.pdf`
If you use a different filename, update the `href` in the Download resume link in `index.html`.

## Step 3: Add real project screenshots
Create screenshots of your finished Power BI / Tableau dashboards. Save them in `assets/`.
You can replace each decorative project-art block in `index.html` with an image, for example:
`<img class="project-screenshot" src="assets/healthcare-dashboard.png" alt="Healthcare Power BI dashboard">`
Then add this CSS:
`.project-screenshot { width:100%; height:235px; object-fit:cover; display:block; }`
Do not present the sample mock metrics in this starter as real results; they are illustrative design elements.

## Step 4: Preview locally
1. Open the folder in Visual Studio Code.
2. Open `index.html` in a browser, or use the Live Server extension.
3. Test the navigation, links, resume download and mobile layout.

## Step 5: Publish free with GitHub Pages
1. Create a GitHub repository, e.g. `my-data-analyst-portfolio`.
2. Upload `index.html`, `style.css`, `script.js` and the `assets` folder.
3. Open repository Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Your public URL will look like:
   `https://YOUR-USERNAME.github.io/my-data-analyst-portfolio/`

## Before sharing with recruiters
- Replace every placeholder and test every link.
- Include only projects you can explain in an interview.
- Make sure your resume PDF is the correct version.
- Use real dashboard screenshots and explain the business question, data preparation, analysis and insights.
- Never publish passwords, private datasets or personal information you do not want public.
