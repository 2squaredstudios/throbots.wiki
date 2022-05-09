[Home](Home)

## The easy way

To install ThroBots, please download the latest stable version from the [website](https://2squaredstudios.github.io/throbots/). Or, if you consider yourself a risk-taker, you can get the ultra-latest bleeding-edge version from the Actions page. (Note: You must be logged in to do this. Also, this build may not work. The ThroBots developers are not responsible if your entire hard drive gets wiped because you downloaded an Actions build. I mean, that probably won't happen but be careful.)

Once it's downloaded, you just need to extract the .zip file and run the `throbots.exe` executable on Windows or `ThroBots.app` on MacOS, or extract the .tar.gz and run `throbots` on Linux.

MacOS also has a special DMG installer if you download it from the Releases page. Just download the installer, run it, and drag the ThroBots icon to the Applications icon.

If you have Debian/Ubuntu or a Debian/Ubuntu-based Linux distro, you can also use the .deb installer. If you have Linux but not Debian/Ubuntu, sorry, we don't have a package for you. You'll need to use the `.tar.gz`.

## The hard way (because you don't trust us)

If you are uber-skeptical about this project, by all means, build it yourself from source. You need NPM and NW.js for this. Just clone/download the repository, install dependencies with `npm install`, and copy the repo to the app.nw or package.nw folder in the NW.js binary folder.
