## Git usual cmd

```
git status
git add .
git commit -m "comment"
git push

git pull
```

To add all files but ones following a specific **pattern** : 
```
git add . ':!**__pycache__**'
```

will add alll but files with __pycache__ in the path 

```
Untracked files:
  (use "git add <file>..." to include in what will be committed)

	human_preferances/__pycache__/
	human_preferances/clip_managers/__pycache__/
	human_preferances/envs/__pycache__/
	human_preferances/logger/__pycache__/
	human_preferances/reward_models/__pycache__/
	human_preferances/utils/__pycache__/

```

## From a new branch

```
git checkout -b <NEW_BRANCH>
...
git checkout <BRANCH> 
...
git push -u origin <BRANCH>
```