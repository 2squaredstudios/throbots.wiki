[Home](Home)

## Installation

### The easy way

To install ThroBots, please download the latest stable version from the Releases page. Or, if you consider yourself a risk-taker, you can get the ultra-latest bleeding-edge version from the Actions page. (Note: You must be logged in to do this. Also, this build may not work. The ThroBots developers are not responsible if you entire hard drive gets wiped because you downloaded an Actions build. I mean, that probably won't happen but be careful.)

Once it's downloaded, you just need to extract the .zip file and run the `throbots.exe` executable on Windows or `ThroBots.app` on MacOS, or extract the .tar.gz and run `throbots` on Linux.

MacOS also has a special DMG installer if you download it from the Releases page. Just download the installer, run it, and drag the ThroBots icon to the Applications icon.

If you have Debian/Ubuntu or a Debian/Ubuntu-based Linux distro, you can also use the .deb installer. If you have Linux but not Debian/Ubuntu, sorry, we don't have a package for you. You'll need to you the `.tar.gz`.

### The hard way (because you don't trust us)

If you are uber-sceptial about this project, by all means, build it yourself from source. You need NPM and NW.js for this. Just clone/download the repository, install dependencies with `npm install`, and copy the repo to the app.nw or package.nw folder in the NW.js binary folder.

## Getting into the game

Once you have downloaded and launched ThroBots, it's time to create or join a game.

### Create a game

#### Online game

Just click the Get Lobby ID button to create a new online game. To join it, copy the Lobby ID and send it to your friends. Then follow the "Join a game - Online game" steps below.

#### LAN game

If you want to play with others who are on the same network as you, you can create a LAN game. To do this, you'll need [Node.js](https://nodejs.org) installed.

1. Open Terminal or Command Prompt
1. `cd` to the game folder
1. `cd package.nw` on Windows or Linux, or `cd Contents/Resources/app.nw` on MacOS
1. `node server.js 25500 60 [worldfile]` where `[worldfile]` is the file name of the world that you want to play on
1. Now follow "Join a game - LAN game" to get into the game

### Join a game

The first step in joining a game is to give yourself a name. It will appear above your head in game. This must be unique and an error will pop up if it is the same as someone else's.

#### Online game

If you have recieved a Lobby ID from a friend, you can go ahead and enter it into the text box. To join the game, just click the color that you want your player to be!

#### LAN game

If a LAN game is hosted on your network, it should automatically appear after a few moments. You may need to refresh for it to show up. When you found the game that you want to join, just click the color that you want your player to be.