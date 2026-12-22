**22/12/2026**

### STEP 1: Install Ruby & Build Dependencies (Pick the command for your operating system)


### Ubuntu / Debian / WSL:
 - sudo apt update && sudo apt install -y ruby-full build-essential zlib1g-dev

### WINDOWS ALTERNATIVE:
-  Download and run "Ruby+Devkit" from https://rubyinstaller.org


### STEP 2: Verify Installations & Get Bundler

#### Check that Ruby is installed and accessible in your PATH
 - ruby -v

### Check if Bundler (Ruby's dependency manager) is already installed
- bundle -v

### Install or update Bundler
- gem install bundler

### STEP 3: Navigate to Project & Configure Gemfile


#### Move into your local GitHub Pages repository folder
- cd ~/projects/your-repo-name

### (If starting a brand-new site from scratch, run this first:)
- jekyll new . --force

### Ensure your Gemfile includes GitHub Pages dependencies.
-  Create/edit 'Gemfile' in the root folder with:
-  source "https://rubygems.org"
-   gem "github-pages", group: :jekyll_plugins
-  gem "webrick"   # Required for Ruby 3.0 and newer



### STEP 4: Install Project Dependencies


### Reads your Gemfile and installs Jekyll + exact GitHub Pages plugins
- bundle install


### STEP 5: Build & Serve Locally
-  #### (Optional) Compile the static site into the '_site/' folder to check for errors
- bundle exec jekyll build

### Build the site, watch for file changes, and start the local web server
- bundle exec jekyll serve --livereload

#### Open your browser and visit: http://127.0.0.1:4000 (or http://localhost:4000)


## LINUX ALTERNATIVE

### STEP 1: Update Ubuntu & Install Ruby + Build Tools


### Refresh package lists and install Ruby along with compilers needed to build native gems
- sudo apt update && sudo apt install -y ruby-full build-essential zlib1g-dev


### STEP 2: Configure Gem Path (Avoids Permission Errors)

### Tell Ubuntu to install Ruby gems inside your user home folder instead of system folders
- echo '# Install Ruby Gems to ~/gems' >> ~/.bashrc
- echo 'export GEM_HOME="$HOME/gems"' >> ~/.bashrc
- echo 'export PATH="$HOME/gems/bin:$PATH"' >> ~/.bashrc

### Reload your terminal configuration so the changes take effect immediately
- source ~/.bashrc


### STEP 3: Verify Ruby & Install Bundler

### Confirm Ruby is installed and check its version
- ruby -v

### Install Bundler (manages your project's exact gem versions)
- gem install bundler

### Confirm Bundler is ready
- bundle -v

### STEP 4: Set Up Your Project Folder

### Create a projects directory (if missing) and move into it
- mkdir -p ~/projects && cd ~/projects

### Clone your GitHub Pages repo (replace with your actual URL)
-  git clone https://github.com
-  cd your-repo-name


### STEP 5: Configure Gemfile for GitHub Pages


### Make sure a 'Gemfile' exists in the root of your project folder.
### If it doesn't exist yet, create one with these lines:
- cat << 'EOF' > Gemfile
source "https://rubygems.org"
gem "github-pages", group: :jekyll_plugins
gem "webrick"
EOF


### STEP 6: Install Dependencies & Run Locally


### Download and install Jekyll and all GitHub Pages plugins listed in Gemfile
- bundle install

### (Optional) Test building the static site into '_site/' without starting a server
- bundle exec jekyll build

### Build the site, start the local server, and auto-refresh on file saves
- bundle exec jekyll serve --livereload

#### Open your Windows browser and go to: http://localhost:4000
#### Press Ctrl + C in the WSL terminal when you want to stop the server


