## Snapshot of https://arm.jonpalmisc.com
a site that shows Arm64 / AArch64 CPU instruction in a nice format,
by breaking down every 32 bit binary instructions into chunks.<br>
*tool used for scrapping:* `httrack`

## view the snapshot 
you can directly go to the live page for this repo [here..](https://big-bad-dev.github.io/arm.jonpalmisc.com)<br>
but it has some issues rendering the stylesheets, which i am very lazy to fix.
I moved all the files from the directory `./latest_aarch64/` to the root of the folder to have all the linking work nicely
without me manually edit them. (only `index.html` file and other folders were on root. rest of the files were inside `./latest_aarch64/`).
this does work with all http servers too.

### example with nodejs + npm
install a server:
```
$ npm i -g serve
```
go inside the cloned repo and run:
```
$ serve
```
this will show you the snapshot as it was at nov 25, 2026.

