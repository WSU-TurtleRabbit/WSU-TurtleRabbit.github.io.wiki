#### 1. get update
  ``` bash
  sudo apt-get update
  ```
#### 2. get upgrade
  ```bash
  sudo apt install upgrade
  ```

#### 3. Install the package python environment - [pyenv](https://github.com/pyenv/pyenv)
  ``` bash 
  curl https://pyenv.run | bash
  ```

#### 4. go to the nano editor
  ```bash
  sudo nano ~/.bashrc
  ```
#### 5. now you are at the nano editor, go to the end of the file and copy and paste the following
  ```bash
  export PATH="$HOME/.pyenv/bin:$PATH"
  eval "$(pyenv init --path)"
  eval "$(pyenv virtualenv-init -)"
  ```
#### 6. use `ctrl +s` and `ctrl + x` to exit back to the terminal.

#### 7. now you can close the current terminal and open a new one. or type in `exec $SHELL`

#### 8. now copy and past to insert the following on to the raspberry pi
  ```bash
  sudo apt-get install --yes libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev libgdbm-dev lzma lzma-dev tcl-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev wget curl make build-essential openssl
  ```

#### 9. setting up pyenv
  ```bash
  pyenv update
  ```
  try running the following, if successful, you should be able to see a large list.
  ```bash
  pyenv install --list
  ```
  Since we are trying to get the python down to 3.7, installing version 3.7.12 will do just fine ! 
  ```bash
  pyenv install 3.7.12
  ```


#### 10. now there's a few options : 
  | LOCAL | SHELL | GLOBAL |
  9.1 Local - it will run this python for this directory only (aka. file path)
  9.2 SHELL - it will run this python for this terminal only
  9.3 GLOBAL - it will always be running this python version everywhere.

  so after you have made your choice, you should do one of the following : 
  ```bash 
  pyenv shell 3.7.12
  pyenv local 3.7.12
  pyenv global 3.7.12
  ```
### The following is for Uninstalling PYENV, skip to 13. Unless you know what you're doing
#### 11. if you ever need a reset, you can use one of the following 
  ```bash
  pyenv local --unset
  pyenv shell --unset
  pyenv global ---unset
 ```
#### 12. for whatever reason you would like to uninstall, do the following : 
  ```bash
  rm -fr ~/.pyenv
  ```
  also the 3 lines added to the nano editor in the above.

### ALL INFORMATION WAS OBTAINED FROM [[https://www.samwestby.com/tutorials/rpi-pyenv.html]]


### Now since we all have a 3.7 something version of python, we can complete the following easily