Building Firefox on MacOS is more steps than the Mozilla site mentions. So here we go:

- Get Homebrew:
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

- Get pyenv:
```
brew install pyenv
```

- Get pyenv-virtual env:
```
brew install pyenv-virtualenv
```

- Add pyenv init to your shell to enable shims and autocompletion. (If you are not using bash, place this in the appropriate file for your shell.) After this completes, restart your shell.
```
$ echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n  eval "$(pyenv init -)"\nfi' >> ~/.bash_profile
```

- Add these to your profile
```
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
```

- Use pyenv to download python 2.7.11 (since the mozilla website says this version is able to build firefox), then create a python 2.7.11 virtual environment and to activate it:
```
pyenv install 2.7.11
pyenv virtualenv 2.7.11 <name your environment>
pyenv activate <name of your environment>
``` 

- Install other dependencies:
```
brew install openssl readline sqlite3 xz zlib
```

- Install Xcode
Can be done via the app store.

## Now you are ready to follow the Firefox MacOS dev page instructions: https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/Build_Instructions/Mac_OS_X_Prerequisites

- Run bootstrap.py
Once you have the pyenv 2.7.11 activated, you should be able to run the bootstrap.py file.

- Clone the Hg repo with mozilla-central if it was not downloaded by the boostrap.py file.
```
hg clone https://hg.mozilla.org/mozilla-central/
```

- Build Firefox
```
cd mozilla-central
./mach build
```

# Wait 2+ hours and hope it builds successfully!