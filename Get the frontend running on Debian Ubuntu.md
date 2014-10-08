Run the following lines in bash:

Install all necessary tools:    

    cd r2r-designer
    sudo apt-get install node
    sudo apt-get install npm
    sudo apt-get install ruby-full rubygems1.8
    sudo ln -s /usr/bin/nodejs /usr/bin/node
    sudo ln -s /usr/bin/nodejs /usr/sbin/node
    sudo ln -s /usr/bin/nodejs /usr/sbin/nodejs
    sudo npm install -g bower
    sudo npm install -g grunt-cli
    sudo gem install compass

Get project from GitHub and deploy:

    git clone https://github.com/LinDA-tools/r2r-designer.git
    git checkout develop
    npm install
    bower install

Run grunt server. This will start a page in your default browser.

    grunt serve