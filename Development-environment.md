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
5. npm install
`npm install`
6. bower install
`npm install -g bower`
`bower install`
Note: If bower request you version of the library, you just choice option which advices by the project
7. grunt develop
`grunt develop`
Note: After finishing this step you can use the Internet Information Services Manager(IIS) for creating a new site then set physical path to folder `client/frontend/deverlop`. Then enjoy it :)
# Run unit test
`grunt karma`
Note: Open file index.html in the folder `client/frontend/source/grunt_assets/coverage/`
# Build product file
`grunt release`