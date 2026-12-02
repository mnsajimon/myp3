# Balanced MYP — Practice & Assessment

Six self-contained learning apps for **IB MYP 1 Mathematics**, **MYP 3 Mathematics** and **MYP 3 Science**. The landing page links to each practice and assessment site.

## Apps

| Subject | Practice | Assessment |
|---|---|---|
| MYP 1 Mathematics (Year 7) | `myp1_maths_practice.html` | `myp1_maths_assessment.html` |
| MYP 3 Mathematics (Year 9) | `myp3_maths_practice.html` | `myp3_maths_assessment.html` |
| MYP 3 Science (Year 9) | `myp3_science_practice.html` | `myp3_science_assessment.html` |

No build step, server, internet connection or external files are needed. Progress, points and badges are saved in each student's browser using local storage.

## Publish with GitHub Pages

1. Create a new **public** repository on GitHub, for example `balanced-myp-site`.
2. From this folder, connect it and push:

```bash
git remote add origin https://github.com/YOUR-USERNAME/balanced-myp-site.git
git push -u origin main
```

3. On GitHub open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then **Save**.
6. After a minute the site is live at:

```
https://YOUR-USERNAME.github.io/balanced-myp-site/
```

`index.html` opens automatically.

## Connect Netlify to GitHub (optional)

1. Push this repository to GitHub.
2. In Netlify choose **Add new site → Import an existing project → GitHub**.
3. Select the repository.
4. Leave the build command empty and set the publish directory to `.`.
5. Deploy. Netlify will redeploy automatically whenever `main` is updated.

`netlify.toml` is included with basic security and cache headers.

## Updating the site

Replace the relevant HTML file with the new version, then:

```bash
git add .
git commit -m "Update practice and assessment apps"
git push
```

GitHub Pages or Netlify will publish the change automatically.

## Privacy

The apps do not collect or send student data. Progress is stored only in the browser on the device being used.
