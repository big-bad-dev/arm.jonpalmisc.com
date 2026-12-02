## Snapshot of https://arm.jonpalmisc.com
a site that shows Arm64 / AArch64 CPU instruction in a nice format.
it breaks down every 32 bit binary instructions into chunks and describes them.<br>
*tools used:*
- `httrack` - for scraping.
- `pagefind 1.5.2` - to generate search index inside `./pagefind/`. (`httrack` does not scrape the search index. so it was manually generated to fix the searchbox.)

## view the snapshot 
you can directly go to the live page for this repo [here..](https://big-bad-dev.github.io/arm.jonpalmisc.com)<br>
You can also run it locally with any http server. refer to the example below 👇🏻

### run with python
go inside the cloned repo and run:
```
python -m http.server
```
this will run it locally, And show you the snapshot from nov 25, 2026.

