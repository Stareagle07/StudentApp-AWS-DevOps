# GitHub publishing checklist

## 1. Inspect before staging

Run from the repository root in WSL Ubuntu:

```bash
cd ~/CDEC-studentapp
git status
find . -type f \( -name ".env" -o -name "*.pem" -o -name "*.key" \) -not -path "./.git/*"
```

Inspect tracked files for credentials and personal/account data. Do not paste secrets into chat.

## 2. Update ignore rules

Merge these patterns into the existing `.gitignore`:

```gitignore
.env
.env.*
!.env.example
*.pem
*.key
.aws/
target/
node_modules/
dist/
*.log
```

Do not blindly overwrite an existing `.gitignore`.

## 3. Add documentation

Copy the supplied `README.md`, `docs/` folder, and `LINKEDIN-POST.txt` into the project root. Update the README's repository tree to match the real source layout.

## 4. Review staged content

```bash
git add README.md docs/ LINKEDIN-POST.txt .gitignore
git status
git diff --cached
```

Only add application source files after reviewing them for secrets. Do not add build outputs, credentials, private keys, or local IDE files.

## 5. Commit and push

After creating an empty repository on GitHub and choosing its URL:

```bash
git add <reviewed-source-files>
git commit -m "Add StudentApp AWS DevOps project documentation"
git branch -M main
git remote add origin https://github.com/<YOUR-USERNAME>/<YOUR-REPOSITORY>.git
git push -u origin main
```

If `origin` already exists, inspect it with `git remote -v` rather than adding it again.

## 6. Verify before deleting AWS resources

- Open the GitHub repository in a private/incognito browser window.
- Confirm README, source files, architecture image, and Mermaid source render correctly.
- Search the repository and Git history for secrets.
- Keep a separate local backup.
- Only then proceed with AWS cleanup.
