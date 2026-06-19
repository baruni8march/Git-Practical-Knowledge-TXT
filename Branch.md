Think your project has one main road:
main branch = final/stable road

Now you want to add login, but you do not want to break the main project.

So you create another road:
# feature-login branch = copy of main where you work safely

{After work is done, branch is merged into main.}

{
1. Everyone has same GitHub repo
2. main branch has stable code
3. Each person creates own branch
4. Each person works on their feature
5. They push their branch
6. Team checks code
7. Branch gets merged into main
8. Everyone pulls latest main

}

--------------------------------------------------------

1. git checkout main  (go to main)
   git pull      (get latest team code)

2. Create your own branch:
git checkout -b feature-ai-model  (Make a new safe workspace for your task)

3. git status
   git add .
   git commit -m "Add AI model API"

4. Upload your branch:
git push origin feature-ai-model

5. how team merges?
Open pull req on github -> click Compare & pull request -> team checks and if okay then clicks merge pull request

