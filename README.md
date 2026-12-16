# Likhitha H K — Portfolio
React + Vite + Tailwind CSS personal portfolio.

## Run locally
Install Node.js, then open this folder in VS Code and run:
```sh
npm install
npm run dev
```

## Personalize
- Edit `src/profile.js` to change links and email.
- Add your own photo as `public/profile.jpg`, then change `photo: ''` to `photo: '/profile.jpg'`.
- Replace `public/Likhitha_H_K_Resume.pdf` with your approved public résumé, keeping the filename or changing the profile config.
- Edit projects, skills, and education in `src/main.jsx` and styling in `src/style.css`.
- The current project illustrations are conceptual, not actual screenshots.

## Deploy to Vercel
1. Create a GitHub repository (for example, likhitha-portfolio) and upload the files in this project folder, excluding node_modules and dist. 
2. Sign in at https://vercel.com/ with GitHub.
3. Add New → Project and import the repository.
4. Select the Vite framework preset, build command npm run build, output directory dist, and install command npm install.
5. Deploy and copy the assigned .vercel.app URL. Change the project name if you'd prefer a different available URL.
6. Verify the résumé download, email and social links, and mobile layout before sharing with recruiters.

This portfolio contains a public-friendly résumé generated from your existing résumé with phone number and photo omitted. Review all content before public deployment.
