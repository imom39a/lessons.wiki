# Mac OSX Bootstrapping

## Quick Start
Please run:
```bash
sh -c "`curl -fsSL https://github.build.ge.com/raw/212392778/pw-mac-bootstrap/master/install.sh`"
```

## What does this script do?
This script installs a number of tools used for development along with some configuration files
with important settings such as the proxy pre-configured. The goal is to get a workstation ready
to start developing with minimal effort. The choice in tools and configuration is completely
subjective, so it will not fit all needs. Some care was taken not to include too many personal
opinions in the configuration of tools.

### Tools installed
* Git - Updated version from the base OSX install
* Maven
* [Homebrew](http://brew.sh/) - Command line package manager
* Java 7 JDK
* NodeJS

## Installation
1. Run the installer script. This installs the tools and base configuration.

    ```bash
    sh -c "`curl -fsSL https://github.build.ge.com/raw/212392778/pw-mac-bootstrap/master/install.sh`"
    ```
2. Accept the command line tools installer. Do not press Return in the command prompt until the installer has completed.

3. Install additional tools.

## Additional Tools
This is a list of additional tools you may want to install:
* IDEs:
  * [Spring Tool Suite](https://spring.io/tools) - Eclipse with extra tools for working with Spring. `brew cask install sts`
  * [Netbeans](https://netbeans.org/) - A good general purpose free IDE. `brew cask install netbeans`
  * [Eclipse](https://eclipse.org/) - An IDE that does everything. There is almost certainly a plugin for whatever you want to do. `brew cask install eclipse-ide`
  * [IntelliJ IDEA](https://www.jetbrains.com/idea/) - Both a free and paid version available. Free version does not include support for all frameworks used in the office.
  * [XCode](https://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12) - Required for iOS and OSX development.
* Tools:
  * [Spectacle](http://spectacleapp.com/) - Keyboard hotkeys for controlling window size and placement. `brew cask install spectacle`
  * [NoSleep](https://code.google.com/p/macosx-nosleep-extension/) - Keep your Macbook awake with the lid closed. Great for long running tasks. `brew cask install nosleep`
  * [Caffeine](http://lightheadsw.com/caffeine/) - Keep your mac awake even when you aren't using it. `brew cask install caffeine`
  * [Alfred](http://www.alfredapp.com/) - Intelligent launcher. `brew cask install alfred`
  * [YADR](https://github.com/skwp/dotfiles) - An opinionated collection of shell and vim configurations
  * [Oh My Zsh](http://ohmyz.sh/) - Another opinionated collection of configurations
* Browsers:
  * Chrome `brew cask install google-chrome`
  * Firefox `brew cask install firefox`
* Text Editors:
  * [Atom](https://atom.io/) - `brew cask install atom`
    * Proxy setup: `apm config set proxy http://iss-americas-pitc-cincinnatiz.proxy.corporate.ge.com:80` 
  * [Sublime Text 2](https://www.sublimetext.com/) - `brew cask install sublime-text`
  * [Sublime Text 3](https://www.sublimetext.com/3) - `brew cask install sublime-text3`
  * [Visual Studio Code](https://code.visualstudio.com/) - `brew cask install visual-studio-code`
