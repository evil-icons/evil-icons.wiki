1. [Using local folders](#local-folder-method)
2. [Forking on github](#forking-method)

---

## Local folder method
1. Clone the repo into a local folder
2. Add custom icons into ```assets/icons``` naming them like this ```ei-icon-name.svg```
3. CD to the repo folder
4. Run ```bundle install```
5. Run ```rake evil_icons:process```

### Rails and Sinatra
1. Add ```gem "evil_icons", "~> 1.7.2", :path => "/path/to/repo"``` to your project's Gemfile
2. Run ```bundle install``` on first install or ```bundle update``` to update the repo

### Other
Copy and use this files in your project instead of CDN:
* ```assets/evil-icons.min.css```
* ```assets/evil-icons.min.js```
* ```assets/sprite.svg```


## Forking method
1. Fork the repo and clone it somewhere
2. Add custom icons into ```assets/icons``` naming them like this ```ei-icon-name.svg```
3. CD to the repo folder
4. Run ```bundle install```
5. Run ```rake evil_icons:process```
6. Commit and push the changes

### Rails and Sinatra
1. Add ```gem "evil_icons", "~> 1.7.2", :github => "your_name/evil-icons"``` to your project's Gemfile
2. Run ```bundle install``` on first install or ```bundle update``` to update the repo

> Don't forget to push the changes or your app will use stale files!!!

### Other
Copy and use this files in your project instead of CDN:
* ```assets/evil-icons.min.css```
* ```assets/evil-icons.min.js```
* ```assets/sprite.svg```