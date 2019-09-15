# `$ scr --help`
## Usage Responsibilities
* You should use this software with responsibility and with accordance to [Instagram's terms of use](https://help.instagram.com/581066165581870):
> * **You can't attempt to create accounts or access or collect information in unauthorized ways.**
> This includes creating accounts or collecting information in an automated way without our express permission.
## Prerequisites
* Google Chrome browser
* Unix terminal
* Node.js
* Node Package Manager (NPM)
## Usage
`$ scr [COMMAND]`
## Commands
* `login`: Command for supported social network log-in.
* `logout`: Command for supported social network log-out.
* `facebook`: Command for scarping Facebook post files.
* `help`: display help for sc
* `instagram`: Command for scarping Instagram post files.
* `vsco`: Command for scarping VSCO post files.
## How Does It Work?
1. The user puts Instagram/VSCO credentials ahead of post scraping.
2. The Chromium bot will remember the credentials entered the login form of the selected social network.
3. The user specifies the social network and the desired post ID.
4. The Chromium bot browser is opened.
5. Puppeteer navigates to the post.
6. Puppeteer loads all available files and their URLs.
7. The CLI downloads the files to the current codebase directory.
8. The bot browser is closed.
9. The command is terminated by the Node.js runtime.
