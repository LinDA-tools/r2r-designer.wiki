<pre>
#save config file
cd ~/github/r2r-designer
git stash save "config.coffee file"
git pull
git stash pop
cd ..
#integration
./r2r-integration.sh
</pre>