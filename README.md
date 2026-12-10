# Fresh CI/CD Portfolio

A beginner-friendly static website for practicing GitHub Actions deployment to Ubuntu EC2 with Nginx.

## Files
- `index.html` — page content
- `style.css` — design
- `script.js` — small JavaScript file
- `.github/workflows/deploy.yml` — automated deployment workflow

## Deployment flow
1. Push code to the GitHub `main` branch.
2. GitHub Actions connects to your EC2 instance using SSH.
3. The workflow installs/enables Nginx if needed.
4. The workflow synchronizes the website into `/var/www/fresh-cicd-portfolio`.
5. Nginx serves the website on HTTP port 80.

See the setup instructions provided with this project before running the workflow.
