**22/12/2026**
- **LINUX UBUNTU COMMANDS**

    - **Creating a new directory**
        - mkdir -p ~/projects  && cd ~/projects
        - **OR** mkdir -p $HOME/projects \  && cd $HOME/projects

    - where mkdir ---> makedirectory

    - **Updating Ubuntu's  package list and Ruby + build tools**

      - sudo apt update  && sudo install -y ruby-full build-essential zlib1g-dev
  
    - **Configure Ruby gems to install in the  user directory (avoids needing sudo later)**  
        - echo '# Ruby Gems exports' >> ~/.bashrc 
        - echo 'export GEM_HOME="$HOME/gems"' >> ~/.bashrc
        - echo 'export PATH="$HOME/gems/bin:$PATH"' >> ~/.bashrc
        - source ~/.bashrc

    - **Open Linux project in Vscode**
        - code .


     