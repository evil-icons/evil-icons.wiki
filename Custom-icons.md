# How to add custom (_project dependent_) icons to evil-icons
1. [Using local folders](#local-folder-method)
2. [Forking on github](#forking-method)


## Local folder method
1. Clone the repo into a local folder
2. Add custom icons into ```assets/icons``` naming them like this ```ei-icon-name.svg```
3. CD to the repo folder
4. Run ```bundle install```
5. Run ```rake evil_icons:process```

### Rails and Sinatra
1. Add ```gem "evil_icons", "~> 1.7.2", :path => "/path/to/repo"``` to your project's Gemfile
2. Run ```bundle install``` on first install or ```bundle update``` to update the repo