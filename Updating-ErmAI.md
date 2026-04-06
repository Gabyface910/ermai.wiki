If ErmAI releases a new feature and your version is not up to date, here's how to update it!

## Step 1
First (if you haven't already), delete the original folder you `git clone`d into.
## Step 2
Second, run this:
```
pip uninstall ermai --break-system-packages
```
Don't worry about that `--break-system-packages`, it won't do anything harmful!
## Step 3
NOW run this to get ErmAI back online:
```
git clone https://github.com/Gabyface910/ErmAI
cd ErmAI
pip install . --ignore-installed --break-system-packages
```
## Step 4
Enjoy the new ErmAI experience! :)