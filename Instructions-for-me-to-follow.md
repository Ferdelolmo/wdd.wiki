**Instructions**:
1. Clone big-day-pages repo locally
git clone https://github.com/Ferdelolmo/big-day-pages.git
cd big-day-pages
Check existing branches:
git branch -a
Add wdd as a new remote named wddremote:
git remote add wddremote https://github.com/Ferdelolmo/wdd.git
Fetch only to confirm connection:
git fetch wddremote
Create a new branch testing locally if you haven’t yet:
git checkout -b testing
Push local testing branch to wddremote:
git push -u wddremote testing
4. Work with wdd/testing branch remotely: https://github.com/Ferdelolmo/wdd
Apply the changes
npm run build
cp dist/index.html dist/404.html
rm -rf docs
cp -r dist docs
git add docs
git commit -m “adding a URL“
5. If changes are not accepted in the remote branch, then 
git push --force origin testing


To merge your local testing branch into your local main branch—so that the changes from testing prevail

Switch to your main branch
git checkout main
Merge the testing branch into main
git merge testing
This applies all changes from testing into main. If there are conflicts, Git will pause the merge and ask you to resolve them. After fixing conflicts, run:
git add <conflicted-file>
git merge --continue
Delete my testing branch
git branch -d testing

Pull changes from my remote to my local

git checkout testing
git fetch wddremote 
git checkout -b testing wddremote/testing
git pull wddremote testing

Applying changes

npm i
npm run dev
git remote add origin https://github.com/Ferdelolmo/big-day-pages.git 
Change vite.config.ts    <-- the endpoint should be changed
Change package.json.     <-- adding the steps to follow
npm run build
cp dist/index.html dist/404.html
rm -rf docs
cp -r dist docs
git add docs
git commit -m "adding a URL"
git push

git remote -v
git remote set-url origin https://github.com/Ferdelolmo/wdd.git
git remote add origin https://github.com/Ferdelolmo/wdd.git
git fetch origin
**If you want to ensure you get updates from a specific remote branch (main, testing, etc):**
git fetch origin
git checkout main
git merge origin/testing    
git push origin main   or if it doesn't work git push --force origin main                                   


