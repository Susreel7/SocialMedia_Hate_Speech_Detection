# Git Push Instructions

Follow these steps to push your project to your GitHub repository:

## 1. Initialize Git (if not already done)
Open your terminal in the project directory (`d:\Downloads\projects\HateSpeechDetection-Govardhan\HateSpeechDetection-Govardhan\Hate_Speech_Detection-main`) and run:

```bash
git init
```

## 2. Add All Files
Stage all your files for the commit:

```bash
git add .
```

## 3. Commit Changes
Commit your files with a message:

```bash
git commit -m "Initial commit: Hate Speech Detection project with full pipeline and app"
```

## 4. Rename Branch (Optional but recommended)
Rename the default branch to `main`:

```bash
git branch -M main
```

## 5. Add Remote Repository
Link your local repository to your GitHub repository:

```bash
git remote add origin https://github.com/Susreel7/SocialMedia_Hate_Speech_Detection.git
```

## 6. Push to GitHub
Push your code to the remote repository:

```bash
git push -u origin main
```

---

**Note:** If you encounter an error saying the remote already exists, you can remove the old one first:
```bash
git remote remove origin
```
Then repeat step 5 and 6.

**Note:** If you encounter an error about "refusing to merge unrelated histories" (because the repo on GitHub is not empty), use:
```bash
git pull origin main --allow-unrelated-histories
```
Then resolve any conflicts if necessary, and push again.
