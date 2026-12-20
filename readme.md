[![Code of Conduct](https://img.shields.io/badge/%E2%9D%A4-code%20of%20conduct-blue.svg?style=flat)](https://github.com/edgi-govdata-archiving/overview/blob/master/CONDUCT.md)

# Awesome Website Change Monitoring [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

> A ~curated~ _comprehensive_ list of awesome tools for website diffing
> and change monitoring.

Unlike many awesome lists, this area is so small that we are currently
aspiring to map the whole tool landscape :)

For a more in-depth comparison of these tools, please see our [Google Spreadsheet][spreadsheet]. All contributions are welcome!

[![Comparison Spreadsheet](https://i.imgur.com/dtT1Cjj.png)][spreadsheet]


## Contents

- [Content Diffing](#content-diffing)
  - [Open Source](#open-source)
  - [Hosted Services](#hosted-services)
- [Content Extraction](#content-extraction)

| Legend |
|--------|
| :beer: Free |


## Content Diffing

### Open Source

- [DiffEngine][].
- [EDGI Web Monitoring][edgi-webmon]
- [Huginn][].
- [Klaxon][]. [code][klaxon-code]
- [n8n Website Change Monitor][n8n-website-change-monitor]. Free n8n workflow (MIT) that e-mails a diff image when a page's screenshot changes; the screenshots come from a pay-per-result hosted service.
- [NewsDiffs][]. [code][newsdiffs-code]
- [NYTdiff][]. [code][nytdiff-code]
- [Pagelyzer][]. [code][pagelyzer-code]
- [shiftdiff][]. Python library and CLI (MIT) for screenshot diffs that aligns rows first, so content pushed down by an inserted banner isn't reported as changed.
- [Time Machine][timemachine-code]
- [Website Change Monitor][website-change-monitor].


### Hosted Services

Closed source unless indicated otherwise.

- [Distill][]
- Distill Web Monitor browser extension. [Chrome][distill-chrome] - [Firefox][distill-ff]. (Formerly Alertbox.)
- [changed.online][]
- [ChangeFlow][] (Fomerly [Trackly])
- [changedetection.io][]. Also available under the Apache License (2.0).
- [ChangeTower][]
- [Fluxguard][] (Formerly [Versionista][])
- [Follow That Page][]
- [OnWebChange][]
- [PageFreezer][]
- [PageCrawl][]
- [TheWebWatcher][] :beer:
- [VisualPing][] Has [chrome browser extension][visualping-chrome].
- [Wachete][]
- [WatchThatPage][]

## Content Extraction

- [Diffbot][]


## Contribute

Contributions welcome! Read the [contribution guidelines](https://github.com/edgi-govdata-archiving/awesome-website-change-monitoring/blob/master/CONTRIBUTING.md) first.


## License

[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](http://creativecommons.org/publicdomain/zero/1.0)

To the extent possible under law, Patrick Connolly has waived all copyright and
related or neighboring rights to this work.

   [huginn]: https://github.com/huginn/huginn
   [klaxon]: https://www.newsklaxon.org/
   [klaxon-code]: https://github.com/themarshallproject/klaxon
   [pagelyzer]: http://pagelyzer.openpreservation.org/
   [pagelyzer-code]: https://github.com/openpreserve/pagelyzer
   [changeflow]: https://changeflow.com/
   [trackly]: https://trackly.io/stay
   [fluxguard]: https://fluxguard.com/
   [versionista]: https://versionista.com/
   [visualping]: https://visualping.io/
   [visualping-chrome]: https://chrome.google.com/webstore/detail/visualping/pemhgklkefakciniebenbfclihhmmfcd
   [follow that page]: https://www.followthatpage.com/
   [diffbot]: https://www.diffbot.com/
   [pagecrawl]: https://pagecrawl.io/
   [pagefreezer]: https://www.pagefreezer.com/
   [diffengine]: https://github.com/DocNow/diffengine
   [nytdiff]: https://bsky.app/profile/nytdiff.bsky.social
   [nytdiff-code]: https://github.com/j-e-d/NYTdiff
   [onwebchange]: https://onwebchange.com/
   [thewebwatcher]: http://www.thewebwatcher.com/
   [changed.online]: https://changed.online/
   [ChangeTower]: https://changetower.com/
   [ChangeDetection]: https://www.changedetection.com/
   [WatchThatPage]: http://www.watchthatpage.com/
   [NewsDiffs]: http://newsdiffs.org/
   [newsdiffs-code]: https://github.com/ecprice/newsdiffs
   [wachete]: https://www.wachete.com/
   [spreadsheet]: https://docs.google.com/spreadsheets/d/1TqKX1PA2eOszLgb8Vejw5GPe4STJkHWFe2_IUa3t5gM/edit#gid=0
   [distill]: https://distill.io/
   [distill-ff]: https://addons.mozilla.org/en-US/firefox/addon/distill-web-monitor-ff/
   [distill-chrome]: https://chrome.google.com/webstore/detail/distill-web-monitor/inlikjemeeknofckkjolnjbpehgadgge?hl=en
   [edgi-webmon]: https://github.com/edgi-govdata-archiving/web-monitoring
   [timemachine-code]: https://bitbucket.org/metamorfozis/news
   [website-change-monitor]: https://github.com/JuanmaMenendez/website-change-monitor
   [changedetection.io]: https://changedetection.io/
   [n8n-website-change-monitor]: https://github.com/Zapparelo/n8n-website-change-monitor
   [shiftdiff]: https://github.com/Zapparelo/shiftdiff

