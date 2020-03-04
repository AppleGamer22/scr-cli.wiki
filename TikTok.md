# `$ scr tiktok --help`
Command for scraping TikTok post file.
## Before Usage
1. Type your VSCO username in the `username:` input.
2. Type your VSCO password in the `password:` input.
3. Wait until `> Log-in successful.` is printed.
## Usage
`$ scr tiktok POST`
## Options
* `-h`, `--headless`: Toggle for background scraping.
## How Does It Work?
1. The user specifies the social network and the desired post ID.
2. The Chromium bot browser is opened.
3. Puppeteer navigates to the post.
4. Puppeteer loads all available files and their URLs.
5. The CLI downloads the files to the current codebase directory.
6. The bot browser is closed.
7. The command is terminated by the Node.js runtime.