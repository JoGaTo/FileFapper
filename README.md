# FileFapper



FileFapper brings gallery and video downloading, site browsing and a manageable download queue together in one Windows app. Paste a link, collect a search page from 120+ sites, or browse for your next favorite gallery without juggling a collection of separate tools.

**[Download FileFapper](https://github.com/JoGaTo/FileFapper/releases)** · [User guide](docs/USER-GUIDE.md) or [Tutorial](https://github.com/JoGaTo/FileFapper/wiki/FileFapper-Guide#filefapper-v10-tutorials) · [Site support](docs/SITE-SUPPORT.md) · [Write a site script](docs/SITE-SCRIPTS.md)

## Get started

1. Download **FileFapper.exe** (portable), the portable **ZIP**, or **FileFapper.msi** (installer) from the [releases page](https://github.com/JoGaTo/FileFapper/releases).
2. On Windows 10 or 11, 32/64-bit, run the portable app, extract the ZIP and run its `FileFapper.exe`, or install the MSI. FileFapper includes its browser and downloader.
3. Paste a supported gallery, artwork, post or chapter URL into **Download queue**, choose your settings and select **Add downloads**. To collect a listing, open it in **Browser** and choose **Queue galleries**.

The Windows builds are unsigned. Follow [the guide](docs/USER-GUIDE.md) or [this tutorial w/ pictures](https://github.com/JoGaTo/FileFapper/wiki/FileFapper-Guide#filefapper-v10-tutorials) for account access, downloads, sessions and troubleshooting.

### Other installation methods

| Method | Availability |
| --- | --- |
| ZIP / MSI / EXE | Windows x64/x86 release builds, when attached to the releases page. This is the only way to download and install this (for now...).  |
| Android | Nothing of yet...If anyone is capable of taking this and converting to a workable Android build please contact me. |
| macOS / Linux | No supported release builds at present. If anyone is capable of taking this and converting to a workable Mac/Linux build please contact me. |

Use the Windows downloads above until these other distribution methods are built and published. 

## Made for collecting

- **A queue you control.** Add multiple URLs, reorder and filter tasks, preview media, and pause, resume or stop work individually or in bulk. Manage up to 10 file workers per task, set request delay and adjust simultaneous tasks.
- **Collect more than one result.** Review supported search and category pages before adding individual galleries or posts. Some sites also support date ranges and continuation batches.
- **Choose your files.** Select original or resampled E-Hentai / ExHentai images when your account permits. Supported Pawchive and Kemono posts can include video, audio, archives and other attachments; Pixiv ugoira retains its original frames and timing.
- **Keep your place.** Tasks, preferences, tabs and saved searches persist locally. Export a session when you want a separate backup; cookies, passwords and keys are excluded.
- **Make it yours.** Pick from color themes and character artwork templates (I'll add them if you request them, but they must be wide), adjust background brightness and queue space, or add a reviewed Python site script.

Downloads are organized in a shared site-and-date folder, with the gallery ID or task identifier added to filenames to avoid collisions. See [the user guide](docs/USER-GUIDE.md) for file actions, limits and details.

## A browser built into your workflow

FileFapper's website tabs run in **Chromium Embedded Framework (CEF)**; Electron provides the surrounding app interface. Browse with up to **100 tabs**, restore tab sessions, use site shortcuts, and send supported galleries or loaded reader pages to the queue.

Browser tools include configurable ad and tracker filtering, popup controls, in-page translation, infinite scroll, auto-scroll and browsing-data controls. The bundled **ppixiv** integration can enhance Pixiv browsing. Your FileFapper browser has its own profile: it does not automatically share your personal browser's extensions, passwords or full browsing data. You can sign in or import your own cookies where a site requires them.

Site access, verification and page layouts vary; embedded browsing and download requests can behave differently from a regular browser. [Browser details](docs/BROWSER-CEF-1.0.md) · [Cookies and access help](docs/USER-GUIDE.md#cookies-accounts-and-access)

## Built-in site profiles

FileFapper v4.0 includes **122 site profiles**. In **Sites & Scripts**, choose a category or search by name, domain, language or reader. **Discover & Search** uses the same categories for profiles with a search option.

**Built-in reader** and **gallery-dl** accept supported work URLs in the download queue. For **Browser capture**, open an individual work, wait for it to load, and use **Queue rendered pages**. Expand a profile in FileFapper for supported formats and alternate hosts. Many sites require an account for some works. Links may lead to adult content. See [Site support](docs/SITE-SUPPORT.md) for reader details.

<details>
<summary>Comics &amp; galleries (66)</summary>

| Site | Interface language | Login or cookies | Reader | How to download |
| --- | --- | --- | --- | --- |
| [177漫畫](https://177picyy.com/) | Chinese UI · Japanese titles or works | May require cookies for restricted works | Built-in / Browser capture | Queue an individual numbered HTML gallery. |
| [18H 宅宅愛動漫](https://18h.animezilla.com/manga) | Chinese | May require cookies for restricted works | Built-in / Browser capture | Queue an individual gallery or manga reader URL. |
| [18H 漫畫](https://18h.mm-cg.com/en/) | Chinese UI · Japanese titles or works | May require cookies for restricted works | Built-in / Browser capture | Queue an individual gallery or manga reader URL. |
| [8Muses](https://comics.8muses.com/porn) | English | May require cookies for restricted works | Built-in / Browser capture | Queue an individual album or picture. |
| [9Hentai](https://9hentai.so) | English | No fixed requirement documented | Browser capture | Open one loaded gallery or chapter in Browser and choose **Queue rendered pages**. |
| [AllPornComic](https://allporncomic.com) | English UI | No fixed requirement documented | gallery-dl | Queue an individual `/porncomic/series/chapter` link. |
| [AnimeIDHentai](https://animeidhentai.com) | English | No fixed requirement documented | gallery-dl | Queue a supported episode or video page. |
| [BlackToon](https://blacktoon.me) | Korean | No fixed requirement documented | Built-in / Browser capture | Queue an individual chapter. For loaded reader pages, use **Queue rendered pages**. |
| [Cartoon18 · 色漫網](https://cartoon18.com/) | Chinese | May require cookies for restricted works | Built-in / Browser capture | Queue an individual full chapter such as `/story/ID/full`. |
| [Comick](https://comick.io) | English (former site) | Closed | Directory only | Directory entry for the original domain. |
| [Comix](https://comix.to) | English | No fixed requirement documented | Built-in / Browser capture | Queue one chapter on `.to`, `.ws` or `.st`. For loaded reader pages, use **Queue rendered pages**. |
| [DoujinHentai](https://doujinhentai.net) | Spanish | No fixed requirement documented | Built-in / Browser capture | Queue an individual chapter. For loaded reader pages, use **Queue rendered pages**. |
| [Doujiva](https://doujiva.com/) | Multilingual | May require cookies for restricted works | Built-in / Browser capture | Queue an individual manga or chapter. |
| [E-Hentai](https://e-hentai.org) | English UI · gallery languages vary | For original files · sync E-Hentai cookies | gallery-dl | Queue a `/g/ID/token` gallery. Choose resampled or authorized originals. Collect search results in Browser. |
| [EAHentai](https://eahentai.com) | English | No fixed requirement documented | Browser capture | Open one loaded gallery or chapter in Browser and choose **Queue rendered pages**. |
| [ExHentai](https://exhentai.org) | English UI · gallery languages vary | Required · sync authorized ExHentai cookies | gallery-dl | Queue a `/g/ID/token` gallery. Choose resampled or authorized originals. Collect search results in Browser. |
| [Hentai18](https://hentai18.net) | English | No fixed requirement documented | Browser capture | Open one loaded gallery or chapter in Browser and choose **Queue rendered pages**. |
| [Hentai2Read](https://hentai2read.com) | English | May require cookies for restricted works | Built-in / Browser capture | Queue a chapter reader URL with its chapter ID. For loaded pages, use **Queue rendered pages**. |
| [Hentaidad](https://hentaidad.com) | English | No fixed requirement documented | gallery-dl | Queue an individual gallery. |
| [HentaiDB](https://hentaidb.xyz/) | English | May require cookies for restricted works | Built-in / Browser capture | Queue a comic chapter. |
| [HentaiEnvy](https://hentaienvy.com) | English | May require cookies for restricted works | Built-in reader | Queue a gallery, view, or `/g/ID` link. |
| [HentaiEra](https://hentaiera.com) | English | May require cookies for restricted works | Built-in reader | Queue a gallery, view, or `/g/ID` link. |
| [HentaiForce](https://hentaiforce.net) | English | No fixed requirement documented | Browser capture | Open one loaded gallery or chapter in Browser and choose **Queue rendered pages**. |
| [HentaiFox](https://hentaifox.com) | English | May require cookies for restricted works | Built-in reader | Queue a gallery, view, or `/g/ID` link. |
| [HentaiHand](https://hentaihand.com) | English UI · gallery languages vary | May require cookies for restricted works | Built-in reader | Queue an individual comic or chapter link. |
| [HentaiHere](https://hentaihere.com) | English | May require cookies for restricted works | Built-in / Browser capture | Queue a chapter reader URL with its chapter ID. For loaded pages, use **Queue rendered pages**. |
| [HentaiNexus](https://hentainexus.com) | English | No fixed requirement documented | gallery-dl | Queue a `/view/ID` gallery. |
| [HentaiPaw](https://hentaipaw.com) | English | No fixed requirement documented | Browser capture | Open one loaded gallery or chapter in Browser and choose **Queue rendered pages**. |
| [HentaiRox](https://hentairox.com) | English | May require cookies for restricted works | Built-in reader | Queue a gallery, view, or `/g/ID` link. |
| [HentaiUncensored](https://hentaiuncensored.to) | English | No fixed requirement documented | Browser capture | Open one loaded gallery or chapter in Browser and choose **Queue rendered pages**. |
| [HentaiZap](https://hentaizap.com) | English | May require cookies for restricted works | Built-in reader | Queue a gallery, view, or `/g/ID` link. |
| [Hentalk](https://hentalk.pw) | English | No fixed requirement documented | Browser capture | Open one loaded gallery or chapter in Browser and choose **Queue rendered pages**. |
| [Hitomi.la](https://hitomi.la) | English UI · gallery languages vary | No fixed requirement documented | gallery-dl | Queue a gallery or work URL ending in `.html`. |
| [Ho5ho](https://ho5ho.com/) | Chinese | May require cookies for restricted works | Built-in / Browser capture | Queue one chapter or capture its loaded pages. |
| [Hotcomics](https://hotcomics.io) | English / German | No fixed requirement documented | Browser capture | Open one loaded gallery or chapter in Browser and choose **Queue rendered pages**. |
| [HQHentai](https://hqhentai.online) | English | No fixed requirement documented | Browser capture | Open one loaded gallery or chapter in Browser and choose **Queue rendered pages**. |
| [Ikuhentai](https://ikuhentai.net) | Spanish | No fixed requirement documented | Built-in / Browser capture | Queue an individual chapter. For loaded reader pages, use **Queue rendered pages**. |
| [ILikeComix](https://ilikecomix.com/en-comics/) | English | May require cookies for restricted works | Built-in / Browser capture | Queue an individual comic post. |
| [IMHentai](https://imhentai.xxx) | English UI · gallery languages vary | May require cookies for restricted works | Built-in reader | Queue a gallery, view, or `/g/ID` link. |
| [JMComic · 禁漫天堂](https://18comic.vip) | Chinese | No fixed requirement documented | Built-in reader | Queue an `/album/ID` or `/photo/ID` link. |
| [Luscious Community](https://www.luscious.net/) | English | May require cookies for restricted works | gallery-dl / Browser capture | Queue an individual album. |
| [Manga18.club](https://manga18.club) | English | No fixed requirement documented | Browser capture | Open one loaded gallery or chapter in Browser and choose **Queue rendered pages**. |
| [MangaDex](https://mangadex.org/) | Multilingual | May require cookies for restricted works | gallery-dl | Queue one `/chapter/UUID` link. |
| [Manhwa18](https://manhwa18.org) | English | No fixed requirement documented | Browser capture | Open one loaded gallery or chapter in Browser and choose **Queue rendered pages**. |
| [ManhwaRead](https://manhwaread.com) | English | No fixed requirement documented | Browser capture | Open one loaded gallery or chapter in Browser and choose **Queue rendered pages**. |
| [MioHentai](https://miohentai.com) | English | No fixed requirement documented | Browser capture | Open one loaded gallery or chapter in Browser and choose **Queue rendered pages**. |
| [MuchoHentai](https://muchohentai.com) | Spanish | No fixed requirement documented | Browser capture | Open one loaded gallery or chapter in Browser and choose **Queue rendered pages**. |
| [Mundo Hentai Oficial](https://mundohentaioficial.com) | Spanish / Portuguese | No fixed requirement documented | Browser capture | Open one loaded gallery or chapter in Browser and choose **Queue rendered pages**. |
| [My Hentai Gallery](https://myhentaigallery.com) | English | No fixed requirement documented | gallery-dl | Queue an individual gallery. |
| [MYCOMIC · 我的漫畫](https://mycomic.com/) | Chinese | May require cookies for restricted works | Browser capture | Open an individual chapter, load the pages, then choose **Queue rendered pages**. |
| [NamiComi](https://namicomi.com) | Multilingual UI and chapters | No fixed requirement documented | Browser capture | Open one loaded gallery or chapter in Browser and choose **Queue rendered pages**. |
| [nhentai](https://nhentai.net) | English UI · gallery languages vary | No fixed requirement documented | gallery-dl | Queue a `/g/ID` gallery. |
| [Simply Hentai](https://www.simply-hentai.com) | English | No fixed requirement documented | gallery-dl | Queue an individual gallery. |
| [TheHentai](https://thehentai.net) | English | No fixed requirement documented | Browser capture | Open one loaded gallery or chapter in Browser and choose **Queue rendered pages**. |
| [TheHentaiWorld](https://thehentaiworld.com) | English UI | No fixed requirement documented | gallery-dl | Queue an individual image, manga, or doujin post. |
| [Toonkor](https://toonkor0.org) | Korean | No fixed requirement documented | Built-in / Browser capture | Queue an individual chapter. For loaded reader pages, use **Queue rendered pages**. |
| [UncensoredHentai](https://uncensoredhentai.xxx) | English | No fixed requirement documented | Browser capture | Open one loaded gallery or chapter in Browser and choose **Queue rendered pages**. |
| [WNACG · 紳士漫畫](https://www.wnacg.com) | Chinese | No fixed requirement documented | Built-in reader | Queue an individual album URL. |
| [YagaHentai](https://www.yagahentai.com) | Spanish | No fixed requirement documented | Browser capture | Open one loaded gallery or chapter in Browser and choose **Queue rendered pages**. |
| [哔咔漫畫 (PicaWeb)](https://www.picacge.com/) | Chinese | Required for EPUB/MOBI · sign in in Browser | Browser capture | On the comic page, choose EPUB or MOBI, then select **下載** beside the volume. |
| [大白兔漫畫](https://dabaitu-mh.cc/) | Chinese | May require cookies for restricted works | Built-in / Browser capture | Open a chapter and choose **Queue rendered pages**. Direct reading is provisional. |
| [污污漫畫 (55Comic)](https://www.55comic.com/) | Chinese | May require cookies for restricted works | Browser capture | Open an individual chapter, load the pages, then choose **Queue rendered pages**. |
| [漫小肆韓漫](https://www.ikanwzd.cc/) | Chinese | May require cookies for restricted works | Built-in / Browser capture | Queue an individual chapter link. |
| [火星漫畫 · Kasei](https://kasei.cc/) | Chinese | May require cookies for restricted works | Built-in / Browser capture | Queue a numeric chapter link or capture the loaded scroll reader. |
| [禁漫島 (91JMD)](https://91jmd.com/) | Chinese | May require cookies for restricted works | Built-in / Browser capture | Queue an individual chapter link. |
| [肉漫屋 (Rouman5)](https://rouman5.com/books) | Chinese | May require cookies for restricted works | Browser capture | Open an individual chapter, load the pages, then choose **Queue rendered pages**. |

</details>

<details>
<summary>Booru &amp; imageboards (17)</summary>

| Site | Interface language | Login or cookies | Reader | How to download |
| --- | --- | --- | --- | --- |
| [AIBooru](https://aibooru.online/) | English UI · tags and posts vary | No fixed requirement documented | Built-in reader | Queue a `/posts/ID` link or collect supported results in Browser. |
| [AllGirl Booru](https://allgirl.booru.org) | English UI · tags and posts vary | No fixed requirement documented | gallery-dl | Queue an individual post or a supported tag or favorites URL. |
| [Danbooru](https://danbooru.donmai.us) | English UI · tags and posts vary | No fixed requirement documented | Built-in reader | Queue a post or pool. Collect supported search results in Browser. |
| [e621 / e926 / e6AI](https://e621.net) | English UI · tags and posts vary | No fixed requirement documented | gallery-dl | Queue a post, pool, or supported tag search on e621, e926 or e6AI. The e621.cc and e621.anthro.fr search links are supported. |
| [Gelbooru](https://gelbooru.com) | English UI · tags and posts vary | No fixed requirement documented | Built-in reader | Queue an individual post with `s=view&id=…`. |
| [Kurosearch](https://kurosearch.com/) | English UI · tags and posts vary | No fixed requirement documented | Built-in / Browser capture | Queue a recognized Rule34 post, collect supported results in Browser, or capture loaded media. |
| [Nozomi.la](https://nozomi.la) | English UI · tags and posts vary | No fixed requirement documented | gallery-dl | Queue an individual post or tag link. |
| [R34.app](https://r34.app/posts/rule34.xxx) | English UI · tags and posts vary | No fixed requirement documented | Built-in / Browser capture | Queue a recognized Rule34 post, collect supported results in Browser, or capture loaded media. |
| [Rule34](https://rule34.xxx) | English UI · tags and posts vary | No fixed requirement documented | Built-in reader | Queue an individual post with `s=view&id=…`. |
| [Rule34 AI Art](https://rule34ai.art/) | English | May require cookies for restricted works | Built-in / Browser capture | Queue the individual numbered post or capture loaded media. |
| [Rule34 React](https://kurozenzen.github.io/r34-react/) | English UI · tags and posts vary | No fixed requirement documented | Built-in / Browser capture | Queue a recognized Rule34 post, collect supported results in Browser, or capture loaded media. |
| [Rule34 Scroller](https://rule34.pw/) | English | May require cookies for restricted works | Built-in / Browser capture | Queue an individual `/post/ID` link. |
| [Rule34 World](https://rule34.world) | English UI · tags and posts vary | No fixed requirement documented | gallery-dl | Queue an individual `/post/ID` link. |
| [Rule34.us](https://rule34.us/) | English | May require cookies for restricted works | Built-in / Browser capture | Queue an individual post with `s=view&id=…`. |
| [Rule34Hentai](https://rule34hentai.net) | English UI · tags and posts vary | No fixed requirement documented | gallery-dl | Queue a post or tag listing. |
| [The Big ImageBoard](https://tbib.org/) | English UI · tags and posts vary | No fixed requirement documented | Built-in reader | Queue an individual post with `s=view&id=…`. |
| [Yande.re](https://yande.re) | English UI · tags and posts vary | No fixed requirement documented | Built-in reader | Queue an individual `/post/show/ID` link. |

</details>

<details>
<summary>Art &amp; portfolios (6)</summary>

| Site | Interface language | Login or cookies | Reader | How to download |
| --- | --- | --- | --- | --- |
| [ArtStation](https://www.artstation.com) | Multilingual | No fixed requirement documented | gallery-dl | Queue an artwork project or album. |
| [FapReactor](https://fapreactor.com/) | Russian | No fixed requirement documented | gallery-dl | Queue an individual `/post/ID` link. |
| [Hentai Foundry](https://www.hentai-foundry.com/) | English | May require cookies for restricted works | gallery-dl | Queue an individual picture. Collect supported artist or tag results in Browser. |
| [Newgrounds](https://www.newgrounds.com) | English UI | May require cookies for restricted works | gallery-dl | Queue an artwork or supported portal submission. |
| [Nijie / Horne](https://nijie.info) | Japanese | Required · sync Nijie or Horne cookies | gallery-dl | Queue an illustration, doujin or creator listing on Nijie or Horne. |
| [Pixiv](https://www.pixiv.net) | Japanese · localized UI available | For restricted works · sync cookies or use the configured gallery-dl login | Built-in reader | Queue one artwork or creator URL. Supports original pages and ugoira. |

</details>

<details>
<summary>Creator platforms (6)</summary>

| Site | Interface language | Login or cookies | Reader | How to download |
| --- | --- | --- | --- | --- |
| [Fantia](https://fantia.jp) | Japanese | For member posts · sync cookies from an account with access | gallery-dl | Queue an individual creator post. |
| [Kemono](https://kemono.cr) | Multilingual | No fixed requirement documented | gallery-dl | Queue a creator or individual post URL. Supported attachments can include images, video, audio, and archives. |
| [Patreon](https://www.patreon.com) | Multilingual | For member posts · sync cookies from an account with access | gallery-dl | Queue an individual creator post. |
| [Pawchive](https://pawchive.pw) | Multilingual | No fixed requirement documented | gallery-dl | Queue a creator or individual post URL. Supported attachments can include images, video, audio, and archives. |
| [pixivFANBOX](https://www.fanbox.cc) | Japanese | For member posts · sync cookies from an account with access | gallery-dl | Queue an individual creator post. |
| [Skeb](https://skeb.jp) | Japanese | No fixed requirement documented | gallery-dl | Queue an individual `/@artist/works/ID` link. |

</details>

<details>
<summary>AI art &amp; models (7)</summary>

| Site | Interface language | Login or cookies | Reader | How to download |
| --- | --- | --- | --- | --- |
| [AnimeGenius](https://animegenius.live3d.io) | English | No fixed requirement documented | Browser capture | Open an individual artwork or post and choose **Queue rendered pages** for displayed media. |
| [Civitai](https://civitai.com/images) | Multilingual | May require cookies for restricted works | gallery-dl | Queue an image or post. |
| [Hugging Face](https://huggingface.co/models) | Multilingual | Public files supported | Built-in reader | Queue a file’s `blob` or `resolve` URL from **Files and versions**. |
| [PixAI](https://pixai.art/) | Multilingual | No fixed requirement documented | Built-in / Browser capture | Queue an `/artwork/ID` link for the original media. |
| [SeaArt AI](https://www.seaart.ai/explore) | Multilingual | No fixed requirement documented | Built-in / Browser capture | Queue an individual Explore post. |
| [Tensor Art](https://tensor.art/) | Multilingual | No fixed requirement documented | Browser capture | Open an individual artwork or post and choose **Queue rendered pages** for displayed media. |
| [TensorHub](https://tensorhub.art) | English | No fixed requirement documented | Browser capture | Open an individual artwork or post and choose **Queue rendered pages** for displayed media. |

</details>

<details>
<summary>Social &amp; federated (9)</summary>

| Site | Interface language | Login or cookies | Reader | How to download |
| --- | --- | --- | --- | --- |
| [BDSMLR](https://bdsmlr.com) | English | No fixed requirement documented | Browser capture | Open an individual blog post and choose **Queue rendered pages**. |
| [Bluesky](https://bsky.app) | Multilingual | No fixed requirement documented | gallery-dl | Queue an individual post or a profile’s **Media** page. |
| [Instagram](https://www.instagram.com) | Multilingual | May require cookies for restricted works | gallery-dl | Queue a post or reel. |
| [Mastodon](https://mastodon.social) | Multilingual · instance defaults vary | Public posts · instance visibility applies | gallery-dl | Queue a public status, user or tag URL on a listed instance. |
| [Misskey](https://misskey.io) | Multilingual · instance defaults vary | Public posts · instance visibility applies | gallery-dl | Queue a note or a profile’s `/notes` page on a listed instance. |
| [Pinterest](https://www.pinterest.com) | Multilingual | No fixed requirement documented | gallery-dl | Queue an individual pin. |
| [TikTok](https://www.tiktok.com) | Multilingual | May require cookies for restricted works | gallery-dl | Queue a photo or video post, or a supported TikTok short link. |
| [VK](https://vk.com) | Russian · localized UI available | May require cookies for restricted works | gallery-dl | Queue a supported photo album or wall post. |
| [X / Twitter](https://x.com) | Multilingual | May require cookies for restricted works | gallery-dl | Queue a status URL or a profile’s **Media** page. |

</details>

<details>
<summary>Video &amp; media (11)</summary>

| Site | Interface language | Login or cookies | Reader | How to download |
| --- | --- | --- | --- | --- |
| [AVBebe](https://avbebe.com/) | Multilingual | May require cookies for restricted works | Built-in / Browser capture | Queue an `/archives/ID` post. Supports complete on-demand HLS. |
| [EroMe](https://www.erome.com) | English UI | No fixed requirement documented | gallery-dl | Queue an individual `/a/ID` album. |
| [Hentaigasm](https://hentaigasm.com) | English | No fixed requirement documented | Browser capture | Open a video post in Browser, load its player, then choose **Queue rendered pages** for exposed media. |
| [Iwara](https://www.iwara.tv/) | Multilingual | May require cookies for restricted works | gallery-dl | Queue one `/video/ID` or `/image/ID` post. |
| [NoodleMagazine](https://noodlemagazine.com/home) | Multilingual | May require cookies for restricted works | Built-in / Browser capture | Open a `/watch/ID` page in Browser, then queue it. Supports complete on-demand streams. |
| [OnlyHentaiStuff](https://onlyhentaistuff.com/) | English | May require cookies for restricted works | Built-in / Browser capture | Queue a `/videos/ID/title` link for the published MP4. |
| [RedGIFs](https://www.redgifs.com) | Multilingual | No fixed requirement documented | gallery-dl | Queue an individual watch or embed link. |
| [xHamster](https://xhamster.com) | Multilingual | Depends on gallery or video visibility | gallery-dl / Browser capture | Queue a photo gallery directly. For video, open the player in Browser and use **Queue rendered pages** for exposed media. |
| [XVideos](https://www.xvideos.com) | Multilingual | Depends on gallery or video visibility | gallery-dl / Browser capture | Queue a photo gallery directly. For video, open the player in Browser and use **Queue rendered pages** for exposed media. |
| [ZhenTube](https://zhentube.com) | English | No fixed requirement documented | Browser capture | Open a video post in Browser, load its player, then choose **Queue rendered pages** for exposed media. |
| [ZozoVideo](https://zozovideo.com/) | English | No fixed requirement documented | Built-in / Browser capture | Queue an individual numbered video post. |

</details>


## Build from source

The desktop release targets Windows x64/x86. Building requires Windows 10/11, Node.js 24+, Python 3.14+, .NET SDK 8 or later and access to the required dependencies. From PowerShell in the source directory:

```powershell
.\build.ps1
```

The build script prepares dependencies, runs core checks and builds the worker, CEF helper and Windows app. To build an MSI from the resulting payload, run `node tools/build_msi.cjs`. For development, install dependencies first, then use `npm start`; `npm test` runs the JavaScript test suite. See [the CEF guide](docs/BROWSER-CEF-1.0.md) and the build script for runtime details.

## License and contributions

FileFapper is licensed under **GPL-2.0-only**. See [LICENSE](LICENSE) and [third-party notices](THIRD-PARTY-NOTICES.md) for bundled components and redistribution details. Site layouts and availability change; focused bug reports with the site, URL shape and error message are useful. Never include cookies, passwords or private account information in an issue.
