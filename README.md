# Hello World

My first Git repository for practicing Git and GitHub.

## Check Yourself

1. Why is it better to make two small commits instead of one?

Each commit represents one specific change, making the project history easier to understand, review, and debug.

2. What would happen to main if you deleted the branch without merging it?

The main branch would remain unchanged because the changes were made only on the separate branch.

3. Why do Jupyter notebooks cause merge conflicts more often than .py files?

Jupyter notebooks contain code, outputs, metadata, and execution counts in JSON format, while Python files are plain text and easier to merge.

## Lab Session 2 – Check Yourself Answers

**1. What would go wrong if you ran pip freeze without activating the environment first?**

It would list packages installed in the system Python instead of the project’s virtual environment. This may include unnecessary packages and incorrect dependencies.

**2. Compare pyproject.toml, poetry.lock and requirements.txt. Which file records a version range, and which record exact versions? Why does the range stop before the next major version?**

The pyproject.toml file records the allowed version range. The poetry.lock and requirements.txt files record exact package versions. The range stops before the next major version to avoid installing versions that may introduce breaking changes.

**3. You fix a small bug in greet. What should the new version number be, and why?**

The new version should be 0.1.1 because fixing a small bug is a patch update. It does not add new features or introduce major changes.