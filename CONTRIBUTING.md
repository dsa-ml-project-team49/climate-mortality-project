# How we work together

Fifty people share this repository. These rules keep everyone's work safe.

## The golden rules
1. **Never push directly to `main`.** All work goes through a pull request (PR).
2. **Work on your own branch** and in files with your own name.
3. **One task per branch, one task per PR.** Small PRs get reviewed fast.
4. **Never commit data files, passwords, or API keys.**
5. **Pull the latest `main` before you start** every time.

## Step by step

### One-time setup
```bash
git clone https://github.com/dsa-ml-project-team49/climate-mortality-project.git
cd climate-mortality-project
git config --global user.name "Your Name"
git config --global user.email "your-github-email@example.com"
```

### For every task
```bash
git checkout main
git pull
git checkout -b yourname/short-task-name
```
Do your work, then:
```bash
git status
git add path/to/your_file
git commit -m "Short clear message about what you did"
git push -u origin yourname/short-task-name
```
Then open GitHub, click **Compare & pull request**, fill in the template, link your Issue (write `Closes #12`), and request a review from your team lead.

### After review
- If changes are requested, fix them locally, commit and push again. The PR updates by itself.
- When approved, the PR is merged. Then start again from `git checkout main` and `git pull`.

## Naming
- **Branches:** `yourname/task`, for example `amina/eda-age-plots`
- **Notebooks:** `yourname_topic.ipynb`, for example `amina_eda_age.ipynb`
- **Commit messages:** say what changed. "Fix missing ages in train data" is good. "update" is not.

## Notebook rules
- Work in your **own** notebook. Do not edit someone else's.
- Run **Kernel, Restart and Run All** before committing, so it runs top to bottom.
- Keep outputs small. Clear huge outputs.
- No hard-coded paths such as `C:\Users\...`. Use `data/Train_1.csv`.
- Put reusable code (cleaning functions, metrics) in `src/` as `.py` files.

## Modelling rules (so all results are comparable)
- Use only `Train_1.csv`. Never use `Test.csv`.
- Split with `train_test_split(test_size=0.20, stratify=y, random_state=42)`. Tune with cross-validation on the 80% only. Evaluate once on the 20% at the end.
- Fit scalers and encoders on the training part only (use a scikit-learn `Pipeline`).
- Report accuracy, precision, recall, F1 and ROC-AUC.
- Never use the target column as a feature. Document how you handle `location`.
## Reviewing a PR
Open the **Files changed** tab and check: does it run, is it clear, are there leftover data files or local paths, does it follow the rules above? Comment on specific lines, then **Approve** or **Request changes**. Please review within 24 hours.

## If you get a merge conflict
```bash
git checkout main
git pull
git checkout yourname/short-task-name
git merge main
```
Open the file, keep the correct version, delete the `<<<<<<<`, `=======` and `>>>>>>>` lines, then `git add`, `git commit`, `git push`. Ask your team lead if you are stuck.
