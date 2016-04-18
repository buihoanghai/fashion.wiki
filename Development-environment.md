# Introduction
This is s step by step guide to set up a development environment for the Fashion Store.
# Software requirements
## Nodejs
Install Nodejs by downloading here: https://nodejs.org/en/download/
## Ruby
Install Ruby by downloading here: http://www.ruby-lang.org/en/downloads/
#First time - Step by step
1. Clone the repository: https://github.com/buihoanghai/fashion/
2. Open a terminal, and change path to where your cloned repository is. You should be at the folder client of the project.
3. Install SASS
 When you've confirmed you have Ruby installed, run `gem install sass` to install Sass.
4. Install grunt-cli
`npm install -g grunt-cli`
5. Npm install
`npm install`
6. Bower install
`npm install -g bower` then
`bower install`
Note: If bower request you version of the library, you just choice option which advice by the project
7. Grunt develop
`grunt develop`

After finishing this step you can use the Internet Information Services Manager(IIS) for creating a new site then set physical path to folder `client/frontend/dist/deverlop`. Then enjoy it.

# Run unit test
`grunt karma`

Open file index.html in the folder `client/frontend/source/grunt_assets/coverage/`
You will see the statistics of unit test.
# Build product file
Adjust version in package.json then

 `grunt release`

It will build 3 versions: develop, full, minified in folder `client/frontend/dist'

# Help

If you meet any problem just contact with me, I will support you.

skype: hoanghai_bui2003

mail: hoanghaibui2003@gmail.com
