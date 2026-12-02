## Snapshot of https://arm.jonpalmisc.com
a site that shows Arm64 / AArch64 CPU instruction in a nice format.
it breaks down every 32 bit binary instructions into chunks and describes them.<br>
*tool used for scrapping:* `httrack`

## view the snapshot 
you can directly go to the live page for this repo [here..](https://big-bad-dev.github.io/arm.jonpalmisc.com)<br>
The search function is broken though. just use `find in page` from your browser to search for CPU instructions.
it can be run locally with any http server. you can see an example below 👇🏻

### run with nodejs
install a server:
```
npm i -g serve
```
go inside the cloned repo and run:
```
serve
```
this will show you the snapshot as it was at nov 25, 2026.

