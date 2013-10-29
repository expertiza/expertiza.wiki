Run the following commands once you log into the VCL machine to set up Expertiza. Replace any values in angled brackets (`<value>`) with your specific information. Short explanations for each command are provided as a trailing comment.

```sh
source /etc/profile.d/rvm.sh # Make sure rvm is a shell function
rvm install 1.9.3-p429 # Install the proper version of ruby
rvm use --default 1.9.3-p429

git clone https://github.com/<username>/expertiza # clone the project
cd expertiza/
gem install bundler # Bundler is needed to use a Gemfile
bundle # Install gems for Expertiza
cp config/database.example config/database.yml # Use default database config
rake db:migrate # Run pending migrations
rails server # Start the server
```