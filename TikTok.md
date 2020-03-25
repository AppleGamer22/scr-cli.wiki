# `$ scr tiktok --help`
Command for scraping TikTok post file.
## Usage Responsibilities
* You should use this software with responsibility and with accordance to [TikTok's terms of use](https://www.tiktok.com/legal/terms-of-use):
> You may not:
> * use automated scripts to collect information from or otherwise interact with the Services;
## Usage
`$ scr tiktok USER POST`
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