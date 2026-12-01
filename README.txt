SCHEME OF EVALUATION STUDIO - NETLIFY VERSION (no API key needed by faculty)

1. Put this whole folder on Netlify (keep the netlify folder, netlify.toml and index.html together).
   - Easiest: upload the folder to a GitHub repository, then in Netlify choose Add new site > Import from Git.
   - Or use the Netlify CLI: netlify deploy --prod
   (Drag-and-drop of a folder may also work, but Git or CLI is more reliable for functions.)
2. In Netlify: Site configuration > Environment variables, add:
   ANTHROPIC_API_KEY = your key from console.anthropic.com
   ACCESS_CODE       = any code you choose (optional but recommended; share it only with faculty)
   MODEL             = optional, to change the AI model
3. Trigger a new deploy after adding the variables.
4. Share the site link. Faculty enter the access code once in the page and generate schemes.
