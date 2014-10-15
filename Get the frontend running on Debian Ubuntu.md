Run the following lines in bash:

Install all necessary tools:    

    cd r2r-designer
    sudo apt-get install nodejs
    sudo apt-get install npm
    sudo apt-get install ruby-full
    sudo npm install -g bower
    sudo npm install -g grunt-cli
    sudo gem install compass

Get project from GitHub and deploy:

    git clone https://github.com/LinDA-tools/r2r-designer.git
    git checkout develop
    sudo npm install
    bower install

Run grunt server. This will start a page in your default browser.

    grunt serve