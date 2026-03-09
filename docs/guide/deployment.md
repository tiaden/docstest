# Deployment

This starter deploys the built `site/` output to **GitHub Pages** using **GitHub Actions**.

## What to configure

Update these values in `mkdocs.yml`:

```yaml
site_url: https://YOUR_GITHUB_USERNAME.github.io/YOUR_REPOSITORY_NAME/
repo_url: https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY_NAME
repo_name: YOUR_GITHUB_USERNAME/YOUR_REPOSITORY_NAME
```

## Repository settings

On GitHub:

1. Open your repository
2. Go to **Settings → Pages**
3. Set the source to **GitHub Actions**

## Deployment workflow

The workflow will:

1. Check out your repository
2. Install Python and dependencies
3. Run `mkdocs build`
4. Upload the generated `site/` folder
5. Publish it with GitHub Pages
