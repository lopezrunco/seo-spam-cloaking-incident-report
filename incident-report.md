# Incident Report: SEO-Spam Cloaking Kit Found in Seven Hosting Accounts

## Writing rules (delete before publishing)

1. **One claim = one piece of evidence.** If you cannot point to a screenshot, file, log line or hash, label the claim *Hypothesis* or *Unknown*.
2. **Never paste code or output you did not copy from the real evidence.** Give the file name, its hash and line numbers. If you simplify something, write "simplified".
3. **Numbers live in one place.** Decide the final count of domains, accounts and dates once, and reuse them everywhere.
4. **Times in UTC.** Say where each time comes from (file manager, log, header).
5. **Cite outside sources and write in your own words.** Do not copy sentences from articles.
6. **Redact with solid black boxes** (not blur). Defang indicators: `hxxps://example[.]com`.

---

| Field | Value |
|---|---|
| Author | `Damian Lopez Runco` |
| Report date | `7 Dec 2026` |
| Client / organisation | `Pet shop company from Uruguay` |
| Affected assets | `7 cPanel accounts under the agency's WHM (Live in 6. Account 7 is known from a 11 Aug 2026 backup)` |
| Incident type | `SEO-spam cloaking` |
| Detected | `10 Nov 2026, during a monthly AppSec audit of the company e-Commerce` |
| Estimated start | `8 Mar 2026, the earliest file modification date found in the compromised accounts (cPanel File Manager)` |
| Status | Malicious files removed from the six accounts where the kit was live (Account 1: 10 Nov 2026, Accounts 2 to 6: 8 Dec 2026). The kit of Account 7 was removed when the site was rebuilt in Aug 2026. Each cleaning was followed by a clean Googlebot `User-Agent` check. I kept the output only for Account 1. Root cause still unknown. |
| Confidentiality | `written permission from my manager, 9 Dec 2026` |

**Confidence labels:** *Confirmed* (seen in evidence I hold) · *Likely* (best-supported, not proven) · *Hypothesis* (plausible, needs evidence) · *Unknown* (not investigated or not answerable).

---

## 1. Executive summary

A routine AppSec audit of the client's e-commerce site revealed SEO-spam cloaking files in its filesystem.

The issue that triggered the investigation was the `about` (`/nosotros`) page, which lost its styles during the audit's update round. The cause was a folder named `/nosotros` in `public_html`, which had a static copy of the page, so the visitors were not getting the live Wordpress page.  

The compromise affected not only the hosting account of the client, but 7 accounts in total in the shared hosting account of the agency (live in 6 of them and the seventh from a backup of the old website from 11 Aug 2026). This means a reputational risk for the clients involved, as their websites were being used for SEO, which might trigger a blacklisting of their domains. 

The incident was reported to my manager.

At the date, I confirmed that seven accounts under the agency's WHM were compromised: six with the kit live and one from a backup. 
The cause is still unknown, but I suspect a compromise of the entire agency's reseller account, as all seven accounts share it.

Recommendations:
- Rotate the cPanel and CMS credentials of accounts 2 to 7. Only Account 1 and the WHM have been rotated.
- Check the rest of the agency's sites for the kit. I only checked the domains I recognised in the attacker's list.
- Implement a MFA policy for all the WHM accounts. 
- Ask the host provider for the logs of all the affected accounts mimimum since February 2026 as well as the WHM and reseller history. 

## 2. Scope, authorization, method and limitations
- The AppSec audit is mandatory in the agency and the investigation was authorized by my manager. The scope of my investigation goes from the e-Commerce administrator panel to the cPanel account of the website and all the cPanel accounts in our shared hosting.
- I had access to the filesystems of the sites and all of their CMS administrations. I didn't have shell access. The only acces logs I had were the cPanel raw access logs of Account 1, which only cover from `14 Nov 2026 12:16` to `15 Nov 2026 10:37` (UTC) and were downloaded after the cleanup. I also hold some `error_log` files collected together with the evidence (Appendix A), which I have not analysed yet.

- **Method**: 
    1. After finding the compromise in Account 1, download the evidence and hash it. I did the same for Accounts 2 to 6 when I found them. For Account 7, I extracted the kit files from my own backup of 11 Aug 2026 on 9 Dec 2026 and hashed them, together with the backup file itself.
    2. Rotate the credentials of the cPanel account and the CMS administrators of Account 1, and the WHM credentials (8 Dec 2026).
    3. Remove the malicious files from the filesystem of Account 1 (10 Nov 2026) and of Accounts 2 to 6 (8 Dec 2026). After each cleaning, run a Googlebot `User-Agent` check.
    4. Make a full backup of Account 1.
    5. Analyze previous backups to date the start of the intrusion, because the oldest file modification date I found is 8 March 2026, about 8 months before the discovery. So far I have only analysed my own backup of 11 Aug 2026. I have not looked at backups of the other accounts (Section 12, question 2)
    6. Update all plugins, themes and CMS core in the agency's scope.
    7. Report Accounts 2 to 6 to my manager (13 Nov 2026) and Account 7 (9 Dec 2026).
    8. Repeat the Googlebot `User-Agent` check on all 7 accounts with a script and keep the output (9 Dec 2026).
- **Evidence handling**: The evidence was hashed and stored locally in my workstation. Only I can access to the evidence. The malicious `.php` and `.html` were copied and executed in an isolated environment for research purposes.
- **Limitations** I have no access logs from the period of the compromise (the access logs I have start on `14 Nov 2026`, after the cleanup), so I cannot say how the attacker gained access to the compromised accounts.

## 3. Timeline

| When (UTC) | Source | Event | Confidence |
|---|---|---|---|
| Around Mar 2026 | unknown | Attacker gained access to the agency's WHM or reseller account (how is unknown) | *Hypothesis* |
| 8 Mar 2026 | cPanel File Manager | Earliest modification date of a kit file across the six accounts (Account 4) | *Confirmed* |
| 9 Mar 2026 | cPanel File Manager | Earliest modification date of a kit file in the client's e-commerce (Account 1) | *Confirmed* |
| 19 Mar 2026 | Dates stored in the backup zip (Account 7) | Kit files of Account 7 written between 08:40 and 08:42 (screenshot 19) | *Confirmed* |
| 11 Aug 2026 | File date of `public_html.zip` (08:54 UTC) | Backup of the old site of Account 7 made, containing the kit (screenshot 19) | *Confirmed* |
| Aug 2026 | My own recollection, not documented | Account 7 site rebuilt from scratch. The old `public_html` content was wiped, including the kit | *Likely* |
| 10 Nov 2026 | Browser (screenshot 01) | The styles of the `/nosotros` page were broken after the audit's update round | *Confirmed* |
| 10 Nov 2026 | `curl` (screenshot 02) | `/nosotros` returned the comment `Page generated by LiteSpeed Cache 4.6 on 2026-03-06`: an old version and date, although the plugin had been updated | *Confirmed* |
| 10 Nov 2026 | cPanel File Manager (screenshot 03) | `nosotros` folder with unknown files found in `public_html` (Account 1) | *Confirmed* |
| 10 Nov 2026 | cPanel File Manager | Evidence collection starts | *Confirmed* |
| 10 Nov 2026 | `public_html/nosotros/index.php` | Cloaking code found | *Confirmed* |
| 10 Nov 2026 | `mail/index.html` (screenshots 04 and 05) | SEO spam found in the file served to crawlers | *Confirmed* |
| 10 Nov 2026 | cPanel File Manager | Malicious files removed from Account 1, after the evidence was downloaded and hashed | *Confirmed* |
| 10 Nov 2026 | Email | Incident escalated to my manager | *Confirmed* |
| 12 Nov 2026 | Kali Linux VM (VirtualBox) | Dynamic analysis starts: a copy of `mail/index.html` opened in the VM | *Confirmed* |
| 13 Nov 2026 | Kali Linux VM, browser (screenshot 10) | Directory listing found on `web.serdangberdagaikab[.]com`, with 296 folders named after domains | *Confirmed* |
| 13 Nov 2026 | Kali Linux VM, browser (screenshot 10) | 7 of the 296 domains recognised as clients of the agency | *Confirmed* |
| 13 Nov 2026 | WHM, cPanel File Manager | Kit files found in 6 of the 7 accounts (Accounts 1 to 6); the kit was not identical in every account | *Confirmed* |
| 13 Nov 2026 | WHM, cPanel File Manager | Evidence from Accounts 2 to 6 downloaded and hashed (folders `v2` to `v6`) | *Confirmed* |
| 13 Nov 2026 | Email | Incident escalation updated | *Confirmed* |
| 21 Nov 2026 | Brave DevTools (screenshots 13 and 14) | Googlebot User-Agent test on Accounts 3 and 6: both sites returned gambling pages | *Confirmed* |
| 8 Dec 2026 | cPanel File Manager | Kit files in the root of Account 3 `public_html` downloaded and hashed (`v3`), before the cleaning | *Confirmed* |
| 8 Dec 2026 | Brave browser (screenshots 16, 17 and 18) | Account 4 before the cleaning: `/ofertas` returned a gambling page to a Googlebot `User-Agent`. With a normal browser, `/ofertas` and `/novedades` showed another organization's pages. | *Confirmed* |
| 8 Dec 2026 | cPanel File Manager | Malicious files removed from Accounts 2 to 6, after my manager's instruction. | *Confirmed* |
| 8 Dec 2026 | `curl` | Googlebot `User-Agent` check on Accounts 2 to 6 after the cleaning. Result: clean. | *Confirmed* |
| 8 Dec 2026 | WHM | WHM credentials rotated | *Confirmed* |
| 9 Dec 2026 | Backup `public_html.zip` of Account 7, `sha256sum` and `unzip -l` (screenshot 19) | Kit found in the backup of the old site of Account 7 | *Confirmed* |
| 9 Dec 2026 | Script `ua_check.sh` (Appendix B) | Googlebot `User-Agent` check repeated on 11 URLs of the 7 accounts, run at 15:38 UTC with the output kept: no spam keywords and the same response size for Googlebot and a normal browser | *Confirmed* |
| 9 Dec 2026 | Written message from my manager | Written permission to publish this report received | *Confirmed* |

## 4. Detection and triage

I was in charge of running a serious of AppSec audit to a serious of websites, that includes updating of the CMS core, themes and plugins. 
In the e-Commerce of this particular client, I noticed the styles of the about page (`/nosotros`) broken after the update of the LiteSpeed Cache plugin.

![01 - broken-about-page](./screenshots/01%20-%20broken-about-page.png)

A `curl` request to the page returned the comment `Page generated by LiteSpeed Cache 4.6 on 2026-03-06`, although the plugin installed in the WordPress admin was version `7.9.3`.

![02 - litespeed still appears outdated despite update](./screenshots/02%20-%20litespeed%20still%20appears%20outdated%20despite%20update.png)

![15 - litespeed plugin version](./screenshots/15%20-%20litespeed%20plugin%20version.png)

After checking the correct upate of the plugin that both the theme and the `/nosotros` page were working as expected, I deducted that something was overriding the `/nosotros` page, so I checked the `public_html` directory in the filesystem. 

There, I found a `/nosotros` directory containing unknown files, all of them last modified in March 2026 (cPanel File Manager):

![03 - files found in public_html nosotros](./screenshots/03%20-%20files%20found%20in%20public_html%20nosotros.png)

At this moment I recognized that this was a cybersecurity incident, so I stopped the audit, started collecting evidence and clean the malicious files.

A look to the files revealed that, when visiting the `/nosotros` page, some content was being served to regular users, but a completelly different content was being served to the bots. This technique is called `Cloaking`.

The content served to humans was a static copy of `/nosotros` taken around March 2026. That's why the showed version of the LiteSpeed Cache plugin was outdated. 

The content served to the bots was stored in the `/home/[CLIENT]/mail/` directory:

![04 - contents of home mail](./screenshots/04%20-%20contents%20of%20home%20mail.png)

A quick inspection of the `index.html` file showed that crawlers were getting a gambling spam page with hidden keyword links (details in section 5.2):

![05 - what crawlers get](./screenshots/05%20-%20what%20crawlers%20get.png)

After downloading all the evidence and hashing it, I removed the malicious files from the filesystem. Then I requested `/nosotros` with `curl` using a Googlebot `User-Agent` and counted the lines containing `slot gacor` in the response (the random parameter `?x=$RANDOM` in the URL is meant to avoid a cached answer):

![06 - clean google bot check](./screenshots/06%20-%20clean%20google%20bot%20check.png)

The count was `0`, so I proceeded with the rotation of credentials and the analysis of the evidence. This only checks one keyword in one page, so it does not prove that nothing else was left.

## 5. Technical analysis

### 5.1 How the intrusion artefacts work

This is the content of the `/nosotros/index.php` file:

```php
<?php
// Kullanici IP'si ve User-Agent'i kontrol et
$user_agent = $_SERVER['HTTP_USER_AGENT'];
$is_mobile = preg_match('/(iphone|ipod|android|blackberry|windows phone)/i', $user_agent); // Mobil cihaz kontrolü
// Google ile ilgili user-agent kontrolleri
if (stripos($user_agent, 'google') !== false || stripos($user_agent, 'bot') !== false) {
    include('/home/[CLIENT_DOMAIN]/mail/index.html');  // Google bot ise google.php göster
} elseif ($is_mobile) {
    include('index-old.php');  // Mobil cihaz ise kullanici.php göster
} else {
    include('index-old.php');  // Diger durumlar için default içerik
}
?>
```

First, the script checks the `User-agent` of the user visiting the website. This way, the server knows if the vivistor is using a desktop browser, a mobile phone or a search engine crawler.

Then, checks if the vivistor is a search engine crawler (like Googlebot) by looking at the words `google` or `bot` in the `User-agent`.

If the visitor is a search engine, the script loads a hidden spam file located at `/home/[CLIENT]/mail/index.html`.

If the visitor is a human, the script loads `index-old.php`, which is a static copy of the original `/nosotros` page.

### 5.2 The payload

#### Static analysis

Investigating the content of the `/mail/index.html` file, I found thousands of hidden anchor tags and keywords (`slot gacor auto maxwin`, `slot gacor jp besar`, `scatter hitam gacor`) targeting online gambling traffic. The hidden links point to the client's own `/nosotros` page.

```html
<div data-nosnippet="true" style="display:none">
  <a href="https://[CLIENT_DOMAIN]/nosotros/">jam terbaik main slot biar gacor</a>
  <a href="https://[CLIENT_DOMAIN]/nosotros/">slot gacor auto maxwin</a>
  <a href="https://[CLIENT_DOMAIN]/nosotros/">slot gacor jp besar</a>
  <a href="https://[CLIENT_DOMAIN]/nosotros/">slot gacor viral hari ini</a>
  <a href="https://[CLIENT_DOMAIN]/nosotros/">slot gacor anti rungkat</a>
```
*mail/index.html, SHA-256 ba95dbeb…, lines 945–950*

The anchors sit inside a `div` with `style="display:none"` and `data-nosnippet="true"`, so human visitors don't see them.

The `<title>`, meta description and OpenGraph (`og:`) tags promote `ASIA4D`, and `og:site_name` is `SLOT GACOR`. The `og:image` is hosted on `cwhonors.org`, not on the client's domain:

```html
<title>ASIA4D: Login Apk Games Asia Online Dengan Pelayanan Terbaik Setiap Hari</title>
<meta name="description" content="ASIA4D adalah apk resmi jasa games asia online dengan pelayanan 24jam nonstop dan sudah terbukti menggunakan web situs ini cuan setiap hari nya jika ingin bermain
<meta property="og:site_name" content="SLOT GACOR" />
<meta property="og:url" content="https://[CLIENT_DOMAIN]/nosotros/" />
<meta property="og:title" content="ASIA4D: Login Apk Games Asia Online Dengan Pelayanan Terbaik Setiap Hari" />
<meta property="og:type" content="product" />
<meta property="og:description" content="ASIA4D adalah apk resmi jasa games asia online dengan pelayanan 24jam nonstop dan sudah terbukti menggunakan web situs ini cuan setiap hari nya jika ingin 
<meta property="og:image" content="https://wonderfull88.cwhonors.org/lp/306.webp" />
<meta property="og:image:secure_url" content="https://wonderfull88.cwhonors.org/lp/306.webp" />
<meta property="og:image:width" content="4000" />
<meta property="og:image:height" content="4000" />
<meta property="og:price:amount" content="45.00" />
<meta property="og:price:currency" content="SGD" />
```
*Lines 16–28. Cutted to 200 characters.*

Line 32 loads scripts from other domains, including a storefront script and `jquery-latest.min.js` from `knpipolewali.org`:

```html
<script type="text/javascript" async="" src="//backinstock.useamp.com/widget/91512_1767160712.js?category=bis&amp;v=6&amp;shop=istudio-elush-production.myshopify.com"
<script type="text/javascript" async="" src="https://www.googletagmanager.com/gtag/js?id=G-Y9FCE8KKTW&amp;cx=c&amp;gtm=4e6341"
<script type="text/javascript" async="" src="https://www.knpipolewali.org/cdn/trekkie.storefront.79c9ee2a1f7d217701a15e49200b1e976848d6d6.min.js"
<script async="" src="https://www.googletagmanager.com/gtm.js?id=GTM-TWC6G86G"
<script src="https://www.knpipolewali.org/cdn/jquery-latest.min.js?v=174441762609953228921742784888"
```
*mail/index.html, line 32 (first 5 script tags)*

Counting every `<a href="…">` in `mail/index.html` by destination gives the table below. 8,120 links point to the client's own `/nosotros/` page, and 7 point to an external domain.

```sh
8120 <a href="https://[CLIENT_DOMAIN]/nosotros/"
   7 <a href="https://web.serdangberdagaikab.com/2026/6/[CLIENT_DOMAIN]/"
   2 <a href="/pages/limited-time-promotion"
   1 <a href="tel:+6596152174"
   1 <a href="tel:+6569049858"
   1 <a href="tel:+6568830087"
   1 <a href="tel:+6567600270"
   1 <a href="tel:+6567381282"
   1 <a href="tel:+6567196151"
   1 <a href="tel:+6567025018"
```
*mail/index.html, SHA-256 ba95dbeb…. Command: `grep -noE '<a href="[^"]*"' index.html | sed 's/^[0-9]*://' | sort | uniq -c | sort -rn | head`*

Counting every `http(s)://` host mentioned anywhere in `mail/index.html` gives the table below. The client's own domain comes first (the hidden links), followed by `knpipolewali.org` and `cwhonors.org`.

```sh
8194 https://[CLIENT_DOMAIN]
 283 https://www.knpipolewali.org
 100 https://wonderfull88.cwhonors.org
  59 http://www.w3.org
  23 https://maps.apple.com
   8 https://www.istudiosg.com
   8 https://web.serdangberdagaikab.com
   6 https://schema.org
   5 https://istudio.sellto.carousell.sg
   4 https://www.googletagmanager.com
   3 https://zonneschermshop.com
   3 https://www.pms.imtma.in
   3 https://solar2enjoy.com
   3 https://satudata.demakkab.go.id
   3 https://monorail-edge.shopifysvc.com
   2 https://www.facebook.com
   2 https://support.apple.com
   1 https://www.youtube.com
   1 https://www.shopify.com?utm_campaign=poweredby&amp;utm_medium=shopify&amp;utm_source=onlinestore
   1 https://www.instagram.com
   1 https://twitter.com
   1 https://googleads.g.doubleclick.net
   1 https://fonts.shopifycdn.com
   1 https://extensions.shopifycdn.com
   1 https://elush.sellto.carousell.sg
   1 https://cdn.shopify.com
   1 http://pinterest.com
```
*mail/index.html, SHA-256 ba95dbeb…. Command: `grep -oE 'https?://[^/"'"'"' <>)\\]+' index.html | sort | uniq -c | sort -rn`*

#### Dynamic analysis

I opened a copy of `mail/index.html` (SHA-256 `ba95dbeb…`) in a Kali Linux VirtualBox VM, with its network adapter set to NAT.
The file showed a page promoting online slot gambling (`ASIA4D`). Its links led to a sports-betting site (`ATLASBET88`) and to a live-chat page from the same brand.

![Navigating the spam sites](./screenshots/07%20-%20infected%2001.png)
![Navigating the spam sites](./screenshots/08%20-%20infected%2002.png)
![Navigating the spam sites](./screenshots/09%20-%20infected%2003.png)

I followed the links in the file to the spam sites. On one of them, `web.serdangberdagaikab.com`, I removed the last part of the URL (`/2026/6/[CLIENT_DOMAIN]`) and found that directory listing was enabled. It showed a list of **296** folders, each named after a domain. 

![List of potentially infected sites](./screenshots/10%20-%20potentially%20infected%20sites.png)

In that list, I recognized **7** domains as clients of our agency.

I checked those 7 accounts in WHM and found cloaking kit files in **6** of them. Section 6 lists them with the location of the files and the earliest file date for each.

The kit was not identical in every account. In Accounts 1, 3, 4 and 5, a folder named like a real page of the site held its own `index.php` and `index-old.php`:

![12 - same technique in other sites](./screenshots/12%20-%20same%20technique%20in%20other%20sites.png)

In Accounts 1 to 5, HTML and/or zip files were also present in `/home/[ACCOUNT]/mail`.

![11 - same technique in other sites](./screenshots/11%20-%20same%20technique%20in%20other%20sites.png)

Account 3, 6 and 7 had the kit files in the root of `public_html`. Account 6 only had `index.php` and `index.html`. Accounts 3 and 7 also had `index-old.php`. In Account 7 (A Joomla site), `index-old.php` appears to be the site's own original `index.php` renamed, and the kit's `index.php` includes `index.html` for crawlers (I only read its first 30 lines). Section 6 shows the details for each account.

The backup of Account 7 (SHA-256 `3fb621e6…`, file date 11 Aug 2026 08:54 UTC) contains the five kit files, all dated 19 Mar 2026 (dates stored in the zip):

![19 - account 7 kit in backup](./screenshots/19%20-%20account%207%20kit%20in%20backup.png)

I opened two of the compromised sites (Accounts 3 and 6) in Brave Browser with DevTools set to `Googlebot User-Agent` and both returned gambling pages (`SBOBET88` and `CUANWIN138`) instead of the site's normal content.
This shows the sites respond differently to the `Googlebot User-Agent` string. It doesn't prove what Google's own crawler received.

![](./screenshots/13%20-%20site%20open%20with%20user%20agent%20googlebot.png)

![](./screenshots/14%20-%20site%20open%20with%20user%20agent%20googlebot.png)

On 8 Dec 2026, before the cleaning, I ran the same test on Account 4. With a Googlebot `User-Agent`, `/ofertas` returned a gambling page (`ATLASBET88`). With a normal browser, `/ofertas` and `/novedades` showed pages of another organization instead of the client's own content.

![16 - account 4 ofertas normal visitor](./screenshots/16%20-%20account%204%20ofertas%20normal%20visitor.png)

![17 - account 4 ofertas googlebot user agent](./screenshots/17%20-%20account%204%20ofertas%20googlebot%20user%20agent.png)

![18 - account 4 novedades normal visitor](./screenshots/18%20-%20account%204%20novedades%20normal%20visitor.png)

### 5.3 Related public research

Public research (Sucuri, January 2026) calls this technique **directory shadowing**. In our case, `/nosotros/` was a WordPress page, and a physical folder with the same name existed in `public_html`. The web server served that folder instead of the page.

According to Sucuri's report, web servers such as Apache and Nginx look first for a real folder containing an `index.php`, and only hand the request to WordPress when there isn't one. The same happened on our host: the folder was served and the WordPress page never ran. We found nothing unusual in the CMS itself.

In our case, the oldest kit file I found is dated 8 March 2026 (File Manager modification date), and the kit was found on 10 November 2026 during the audit. Visitors got a static copy of the real page, so nothing looked wrong until that copy lost its styles after the audit's updates. I have no access logs from that period, so I can't say the kit was active the whole time.

Quttera (January 2026) describes a different campaign, which it calls the "Z campaign". It has a similar goal: show spam to search crawlers based on the `User-Agent`, and normal content to everyone else. It also mentions fake sitemaps and altered `robots.txt` files, and our kit also had a `sitemap.xml` and a `robots.txt` next to the cloaking `index.php`. 
The differences are that Quttera's loader sits inside an existing `index.php` with its payload in a hidden dot-directory, while in our case the kit was a separate folder named like a page, and visitors got a static copy of that page, not a redirect.

Sources:
- [Sucuri: Shadow Directories: A Unique Method to Hijack WordPress Permalinks](https://blog.sucuri.net/2026/01/shadow-directories-a-unique-method-to-hijack-wordpress-permalinks.html)
- [Quttera: the Z campaign (January 2026)](https://blog.quttera.com/post/inside-z-campaign-spam-seo-malware)

### 5.4 Indicators of compromise

Domains (defanged), seen in `mail/index.html` of Account 1 and during the dynamic analysis:
- `knpipolewali[.]org`: storefront scripts.
- `wonderfull88[.]cwhonors[.]org`: `og:image`
- `serdangberdagaikab[.]com`: `amphtml` link, 7 external links, open directory listing with 296 folders.

File hashes (unique, from the kit files in Accounts 1-7; "Accounts" = where each hash was found):

| File | SHA-256 | Files with this hash | Accounts |
|---|---|---|---|
| `google56ebde751572eee0.html` | `5307ad0d0952edbb6a51a57693a9974221e30fc6218bc6994a5cd5b92f008b44` | 1 | 3 |
| `google5d33d1e254c564e8.html` | `a1954e1a6d4456eb1831d4195ab728ed82679ff062037caa9aff1c3178faf9e5` | 2 | 4 |
| `google7bc0f0042565a535.html` | `ef8ffd6339257e71581c2d51857852ff04679ee056530b4d6d20374353e61d65` | 1 | 3 |
| `googlecd301594f3d47276.html` | `e96e84de3d7a760390a836fb7c97601e6f4a705b8557bbe13ef704cfdd50e345` | 4 | 1, 3, 5 |
| `home (2).zip` | `8d2f8faff2f195740b490ac260a65ac060468ea66c984afc4778b0d8628d8781` | 1 | 5 |
| `home.html` (empty file) | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` | 3 | 2, 4, 5 |
| `home.zip` | `9b92c1015ce904887ffedc58c8188522c24664902355f7b0547bcfe48833979c` | 1 | 5 |
| `index.html` | `72125a04ad1429d899227c230477615f2d985f8beba9e33133cdc8e68138cffa` | 1 | 3 |
| `index.html` | `c007205440db2e460c9cb10526eff660889f4b83abb6e7db8dff60579c935826` | 1 | 5 |
| `index.php` | `8678144cc620f020124fcc66e4bf27707f0cfd1862981825f06c48868524a304` | 1 | 3 |
| `index.php` | `df6cfd8d018a4cf69a996837af562ceb8d60da7e68ad8b83be31b365f5a794f8` | 1 | 5 |
| `index.zip` | `75690795b16b9fdb2e8403a508a5da54ae7c1490a343135ca451218d41c245c1` | 1 | 1 |
| `index.zip` | `2dfc6158074b725e08dfa37177eba3180c56ea865de3fa50b530057950f6f489` | 1 | 2 |
| `index-old.php` | `4f5ffe3881bdd6723507ac88b18e24bf8701fd17c0d38b8aaad7b5950f1af4dd` | 1 | 3 |
| `index-old.php` | `3df2d6299a76a87c487c374b5da420df229ae742e54c4eb94fe3b3c62a083d83` | 1 | 5 |
| `index-old.php` | `1dad8cc34559b95938fb71d5f6c771ff95d7a9da7740212ff18222ceff044acc` | 1 | 1 |
| `index-old.php` | `d87cf03a8a96af3f7fa6ea0b4a079e515061ec0b4fed813bda6861dabbf93cdf` | 2 | 3 |
| `index-old.php` | `3cbcbd83d4facad41d37a0f7be4531482f0afcb839b3105eb82c6fefafbd952e` | 1 | 4 |
| `index-old.php` | `ff02fdc1a9484471140f21c2aec9c78bbc3d3978c2d5adaab8e8b1a5380a44cd` | 1 | 4 |
| `index-old.php` | `cda5e27943e36f6c1314523b5ddb2f74298f32454abf118ac23a25f49d4e27c7` | 1 | 5 |
| `index.html` | `ba95dbeb5ba4ff17e068b0a3a951d1845a2df6eb5ad6c3d235d7cc9640070ec3` | 1 | 1 |
| `index.html` | `109cc3318534830eceed83a925f0252fee335e19b0e2686d884eb8ac11b5ec0b` | 1 | 3 |
| `index.html` | `9c0b60ada22ec6affda86eca9436cd0c53df04ce1bc06598657788c6c37c0303` | 1 | 4 |
| `index.html` | `00bd805b098abd7a86ec4ad2e09dce2692784f8b87b1528e1b35f733eda6a0de` | 1 | 6 |
| `index.php` | `0079114746bbdcfc78ed5ba5449018e0129d3bbffc1d37ba246fce602b070f5f` | 1 | 1 |
| `index.php` | `765b58074e526bb3863af417a6cdd999b7167e56da90b541bf7fbf2dbf1f2368` | 4 | 3, 4, 7 |
| `index.php` | `ed57a48a5f87de18d978ed54cbfb41760898435225ba3e539f9ea9b682e917c8` | 1 | 4 |
| `index.php` | `6f155f8c67f442ba4c2264106d1628876b20b68b659f503de3d7fb2efc0f21df` | 1 | 5 |
| `index.php` | `9d3986c95be80f25665eb864c505813eddc21c40b7220ec290a67e4260111099` | 1 | 6 |
| `index.zip` | `912a4add6352d76582e0ed1cad9bed6381dc9618beca0fe28de48ee8a3446a37` | 1 | 1 |
| `index.zip` | `a06978f058920d4de65e92c78e1135d9693945cb3e6c2a91e6945e749fa57d52` | 1 | 2 |
| `robots.txt` | `83d264c49ef8f9565e60fb620cfe6e170fc957b92281bc431ef32aa29b7df7e1` | 7 | 1, 3, 4, 5 |
| `sitemap.xml` | `9caa603cce2e8f521fcff4f1e0e6ce72650a35eb974221848a35ccdf2d581bb0` | 1 | 3 |
| `sitemap.xml` | `ab2820c017c82b1f17f3b619288def1182de1fa083ad3fc1ab1f440843d2a2c3` | 1 | 5 |
| `sitemap.xml` | `62ce289e2056f7a980809dafd07b3e66f3191a6d87706e37f2f3ddaa9c94d546` | 1 | 1 |
| `sitemap.xml` | `0c28bd9209ed4da3fc29f4bc8634768428c0ad457d283499be68c2abd8ba7b04` | 1 | 3 |
| `sitemap.xml` | `82029d74b03ac1322b2f081d756f149cd7b7f7ebdea9dc5bc812676f68b9f08d` | 1 | 4 |
| `sitemap.xml` | `95fc164b8f7eef952b329c749ccd5857ede429b3ef35915587230222f50d6c66` | 1 | 4 |
| `sitemap.xml` | `3a78e960402d5413edfa9bdb1499e67aaf12155b8ff8885b0d9fb314622ae4a9` | 1 | 5 |
| `google83cb3787dadbd8a3.html` | `d4d63ea21a31e40d9a5d19293134622f4189aaa2587b508a87fd450f1a5aa84c` | 1 | 7 |
| `index.html` | `8cba949767032695c340a8dd7f377a943b6b1d25675f74c44a5bfb0854c86efb` | 1 | 3 |
| `index.html` | `b91ac71561a281c01e45e35e518a846f0aa3367bca339306b43e09f0e131ddb6` | 1 | 7 |
| `sitemap.xml` | `02e68b03881329558d72ddfcc9af31879d7e4d0450319b09ef11143bf2adfe62` | 1 | 3 |
| `sitemap.xml` | `0c4ba5a3a05bb6c9bd86a7e4e0eeb99c8cee579d930118f1c9ec23ac650f0840` | 1 | 7 |

**Observation: shared Google verification file:** 

`googlecd301594f3d47276.html` has the same name and the same SHA-256 in Accounts 1, 3 and 5 (4 files in total, see Appendix A). 
According to [Google's Search Console documentation](https://support.google.com/webmasters/answer/9008080), the HTML verification file is unique to the user and associated with their Google account. 
The same file in three different clients' hosting therefore suggests that the same Google account was used to verify the three sites, or that someone copied the file from one to the other. 
**Likely**: I have no access to Search Console to confirm it.

**Observation: shared `index.php`:** 

`index.php` with SHA-256 `765b58074e526bb3863af417a6cdd999b7167e56da90b541bf7fbf2dbf1f2368` is byte-for-byte identical in Accounts 3, 4 and 7 (4 files, paths in Appendix A). Three different clients' accounts holding the same file means it was not written for any of them. It was copied from a common source (the same kit, or the same person). **Confirmed** for the identical hash. That a single operator is behind it is **Likely**.

**Observation: shared `robots.txt`:** 

The `robots.txt` with SHA-256 `83d264c49ef8f9565e60fb620cfe6e170fc957b92281bc431ef32aa29b7df7e1` appears in 7 files across Accounts 1, 3, 4 and 5. Its content is only `User-agent: *` and `Allow: /`, which is generic and common on many sites. I do not use it as evidence that the accounts are linked.

## 6. Scope of the incident

I recognized 7 domains as clients of our agency and checked all 7. The kit was live in 6 of them (Accounts 1 to 6). The Account 7 was clean when I checked, but a backup of the old website from 11 Aug 2026 contains the same kit, so all 7 were infected at some point.

| Account | Evidence folder | Where the kit was found | Earliest file date (File Manager) | Verified by |
|---|---|---|---|---|
| 1 (first client) | `v1` | `public_html/nosotros/` and `mail/` | 9 Mar 2026 (screenshot 03) | Googlebot-UA curl test: 1,145,954 bytes returned vs 225,509 for a normal UA; Kit files downloaded and hashed |
| 2 | `v2` | `mail/` | 16 Mar 2026 (screenshot 11) | Kit files downloaded and hashed (`v2`) |
| 3 | `v3` | `public_html/` root, `12_kingston/`, `13_james/` and `mail/` | 9 Mar 2026 (screenshot 22) | Kit files downloaded and hashed (`v3`); Googlebot-UA browser test (screenshot 13) |
| 4 | `v4` | `public_html/novedades/`, `public_html/ofertas/` and `mail/` | 8 Mar 2026 (screenshot 12) | Kit files downloaded and hashed (`v4`) |
| 5 | `v5` | `public_html/novedades/`, `public_html/tiendas/` and `mail/` | 18 Mar 2026 (screenshots 23 and 24) | Kit files downloaded and hashed (`v5`) |
| 6 | `v6` | `public_html/index.php` and `index.html` | not recorded | Kit files downloaded and hashed (`v6`); Googlebot-UA browser test (screenshot 14) |
| 7 | `v7` | `public_html/` root of the old Joomla site (backup of 11 Aug 2026) | 19 Mar 2026 (date of the files inside the backup zip) | Kit files extracted from the backup `public_html.zip` (SHA-256 `3fb621e6…`) and hashed (`v7`); no Googlebot-UA test, because the site was rebuilt in Aug 2026 |

*The dates are modification dates shown by cPanel File Manager. A modification date shows when a file was last written, not necessarily when the attack happened. One date comes from inside a zip file instead of a screenshot: Account 7 (the backup of 11 Aug 2026). The timezone of dates inside a zip is unknown so I only used the day.*

*Account 3 has three File Manager dates: the root of `public_html` 9 Mar 2026 (screenshot 22), `13_james/` 25 Mar 2026 (screenshot 21) and `12_kingston/` 27 Apr 2026 (screenshot 20). The table shows the earliest. In Account 5, `novedades/` (screenshot 24) and `tiendas/` (screenshot 23) are both 18 Mar 2026. For Account 6 I did not record the date. The earliest date across all seven accounts is 8 Mar 2026 (Account 4).*

## 7. Root cause analysis

| Hypothesis | Evidence for | Evidence against | How to test | Status |
|---|---|---|---|---|
| The agency's WHM or reseller account was compromised | The kit was found in all 7 agency accounts I checked (6 live, 1 in a backup), all under the same WHM. The attacker's directory listing had those 7 agency domains among its 296. Identical files appear in different clients' accounts (`index.php` in Accounts 3, 4 and 7, the Google verification file in Accounts 1, 3 and 5). | Nothing I found points directly against it, but without WHM logs I cannot exclude a separate break-in into each account. File dates differ between accounts (8 to 19 Mar 2026, taking the earliest date of each account where recorded), which fits one actor over several days, but also several separate break-ins. | Ask the host for the WHM and reseller login history and the access logs since Feb 2026. Check WHM for unknown users, API tokens or password changes. | *Likely* |
| The hosting provider's server was compromised | No evidence in favor. No access to hosting provider server | No evidence against. No access to hosting provider server | Ask hosting provider for confirmation | *Unknown* |
| The cPanel credentials of each account were stolen separately | No direct evidence. File dates differ between accounts (8 to 19 Mar 2026, taking the earliest date of each account where recorded), which would also fit separate break-ins. | Identical files in different clients' accounts (`index.php` in Accounts 3, 4 and 7, the Google verification file in Accounts 1, 3 and 5) point to one kit or one operator. Seven separate credential thefts under one WHM would be a less simple explanation, although not impossible (for example if the same password was reused). | Ask whether passwords were shared or reused across the accounts. Request the cPanel login history of each account. Check whether the account emails appear in public breach data. | *Hypothesis* |
| A vulnerability in cPanel or WHM was exploited | No evidence to support this | No evidence against this | Ask hosting provider for evidence | *Unknown* |

**Root cause analysis Summary:**

**Confirmed:** The same cloaking kit was present in all 7 agency account that I checked: live in 6 of them (Accounts 1 to 6) and in a backup of the old site of Account 7. Some files were identical across different clients accounts (`index.php` in Accounts 3, 4 and 7. The Google verification file in Accounts 1, 3 and 5).

**Likely:** A single point of access shared by the accounts, because all seven accounts sit under the same WHM and the attacker's list contained those 7 agency domains.

**Unknown:** How the attacker got in. When the intrusion started (I only have modification dates, not access dates). Whether other sites of the agency, outside the 7 I checked, were ever accessed.
The evidence that would settle this, is the hosting provider records (WHM login history, acces logs of each account since Feb 2026 and patch history of cPanel and WHM).

## 8. Impact

**Confirmed:**

- Account 1: A crawler `User-Agent` received a spam page of 1,145,954 bytes, versus 225,509 bytes for a normal browser (curl test, section 6). Visitors saw a static copy of the page instead of the live one, and the style were broken after the audit's update round.
- Accounts 3 and 6: A Googlebot `User-Agent` in the browser returned gambling pages (screenshots 13 and 14).
- Account 4: On 8 Dec 2026, before the cleaning, `/ofertas` returned a gambling page to a Googlebot `User-Agent` (Screenshot 17). With a normal browser, `/ofertas` and `/novedades` showed pages of another organization, not the client's own content (Screenshots 16 and 18).
- Hidden links: `mail/index.html` of Account 1 holds  8,120 hidden links to the client's own `/nosotros` page (section 5.2).

**Potential impact:**
- Ranking penalties or blacklisting of the affected domains and loss of organic traffic because the site were used to promote gambling pages.
- Loss of trust from clients and their customers.
- Measure with Google Search Console, Google Safe Browsing site status and the organic traffic in analytics before and after March 2026.

**Not assessed:**
- Did Google indexed the spam content? I can check it with a `site:` search for the spam keywords and the Search Console coverage report.
- Did the other accounts (2, 5 and 7) return the spam to crawlers? I found the kit files, but didn't run the `User-Agent` test before cleaning (In the case of Account 7, before the rebuild).
- Were there any other backdoor or malicious file outisde the kits I found?
- Did any customer data (orders, accounts) was accessed? I have no logs to answer it.

## 9. Response

- **Containment:** In Account 1, I rotated the credentials of the cPanel account and the CMS administrators. On 8 Dec 2026 I rotated the WHM credentials. The cPanel and CMS credentials of Accounts 2 to 7 have not been rotated.

- **Eradication:** In Account 1 (10 Nov 2026), I downloaded and hashed the evidence, then removed the malicious files from the filesystem. For Accounts 2 to 6 I downloaded and hashed the evidence on 13 Nov 2026, reported them to my manager, and removed the malicious files on 8 Dec 2026 after my manager's instruction. On 8 Dec 2026, before the cleaning, I also downloaded and hashed the kit files in the root of the `public_html` of Account 3. In Account 7, the kit disappeared when the site was rebuilt in Aug 2026.

- **Recovery:** In Account 1, I made a full backup and updated the plugins, themes and CMS core of the sites in the agency's scope.

- **Verification:** In Account 1, I requested `/nosotros` with `curl` using a Googlebot `User-Agent` and counted the lines containing `slot gacor`; the result was `0` after the cleanup (screenshot 06, section 4). On 8 Dec 2026 I ran a Googlebot `User-Agent` check on Accounts 2 to 6 after cleaning them, and all were clean; I did not keep the output. On 9 Dec 2026 I repeated the check on all 7 accounts with a script (Appendix B) and kept the output: No response contained any of the spam keywords, and the Googlebot and the normal responses had the same size. This only covers 11 URLs and 5 keywords, so it does not prove that nothing else was left.

- **Communication:** I escalated the incident to my manager by email on 10 Nov 2026 and updated the escalation on 13 Nov 2026 with the five additional accounts. My manager informed the hosting provider. I found the seventh account on 9 Dec 2026 in a backup of the old site and reported it to my manager on 9 Dec 2026. I'm not aware of any other communication. I obtained written permission to publish this report from my manager on 9 Dec 2026.

## 10. Findings and recommendations

| ID | Finding | Evidence | Severity | Recommendation | Owner | Effort |
|---|---|---|---|---|---|---|
| F1 | The post-cleaning check is narrow: it covers 11 URLs and 5 keywords and I kept no output of the first check on 8 Dec 2026 | Section 9 (Verification) and Appendix B | Medium | Run the Googlebot `User-Agent` check regularly on all the agency's sites and keep the output. Search the filesystems for other files from the kit, not only the pages I tested | Agency developers | Low |
| F2 | The initial access is unknown and there are no logs from the period of the compromise | Section 2 (Limitations), Section 7 | High | Request WHM login history and access logs since Feb 2026. Check WHM for unknown users, tokens or password changes | Agency manager with the hosting provider | Medium |
| F3 | Only the credentials of WHM and Account 1 were rotated; the cPanel and CMS credentials of Accounts 2 to 7 are unchanged | Section 9 (Containment) | High | Rotate the cPanel and CMS credentials of Accounts 2 to 7 | Developers in charge of each account | Low |
| F4 | MFA is not enabled on the WHM accounts | I checked the WHM account settings on 8 Dec 2026. The WHM or reseller account is the most likely shared access point (Section 7, *Likely*) | High | Enforce MFA on all WHM and reseller accounts | Agency manager | Low |
| F5 | Other agency sites may be infected: I only checked the 7 domains I recognised among the 296 in the attacker's list | The list had 296 domains, I recognised 7, and the kit was in all of them (6 live, 1 in backup) (Sections 5.2 and 6) | High | Look for the kit in all the agency's sites, using the indicators in Section 5.4 (folders named like site pages with `index.php` and `index-old.php`, files in `mail/` and a root `index.php` that includes `index.html`) and the Googlebot `User-Agent` test | Manager and the other developers | Low |

## 11. Detection improvements and lessons learned

- What would have caight this earlier?
A more comprehensive scan of the filesystem. In the next audits I will add a check for cloaking (folders in `public_html` named like pages of the site that contain an `index.php`). A comparison of the response to a normal `User-Agent` and to a Googlebot `User-Agent`.

- What I would repeat?
Collecting and hashing the evidence before cleaning. Keeping old backups: Account 7 only appeared because I still had the backup of 11 Aug 2026.

- What I would do differently:
At first I treated this as a minor event and I didn't expect it to extend to other accounts. Next time, I will collect the evidence in more detail from the first step, date it, take more screenshots (For example: I did not record the earliest file date in Account 6 and I did not run the `User-Agent` test on Account 2 and 5 before cleaning).

## 12. Open questions

1. How did the attacker get in?
The WHM login history, the cPanel login history of each account and the access logs since Feb 2026 would show it.

2. When did the intrusion really start?
My earliest date (8 Mar 2026) is a file modification date. The logs and the backups of the agency and the hosting provider would show when the kit first appeared. 

3. Why are some files 0 bytes?
The `index.html` in the `mail` folder of Account 2 (modified 28 Sep 2026, screenshot 11), the `index.html` in `novedades` of Account 4 (modified 29 Mar 2026, screenshot 12) and `home.html` in the `mail` folder of Account 5 are empty. Earlier backups of those accounts would show whether they were emptied or created empty.

4. What is the earliest file date of Account 6?
I didn't record it. The kit was removed on 8 Dec 2026. A backup of that account would show it.

5. Did Accounts 2, 5 and 7 serve the spam to crawlers?
I found the kit files in all three, but I did not run the `User-Agent` test on them before they were cleaned (Account 7: before the rebuild). The kit files suggest it, but only a test on the live site would answer this.

6. Why did Account 4 show another organization's page to visitors?
In `/novedades` and `/ofertas` of Account 4, visitors saw pages of another organization (screenshots 16 and 18). That organization's domain is also in the attacker's list of 296 domains. Whether it is also a victim and how its content ended up in the kit, is unknown.

7. Are there more infected sites in the agency?
Applying the indicators of section 5.4 to all the sites would show it.

---

## Appendices
- **A. Evidence inventory**
- **B. Commands used**
- **C. Screenshots**
- **D. MITRE ATT&CK mapping**
- **E. Publication notes**

### Appendix A: Evidence inventory (SHA-256)

Original hashes:

```sh
2f89f6a66ad45d1b5529c6818544a8c96b2da266e714b18550b70795b4f3b1fb  checks/check-2026-12-09.txt
312bfe11fb9ee41b324b72f61014a6386d3a5a0d877815e52b318456dfe31e78  checks/ua_check.sh
2dfc6158074b725e08dfa37177eba3180c56ea865de3fa50b530057950f6f489  original/new-evidence/v2/index (2).zip
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855  original/new-evidence/v2/index.html
a06978f058920d4de65e92c78e1135d9693945cb3e6c2a91e6945e749fa57d52  original/new-evidence/v2/index.zip
ef8ffd6339257e71581c2d51857852ff04679ee056530b4d6d20374353e61d65  original/new-evidence/v3-2/12_kingston/google7bc0f0042565a535.html
109cc3318534830eceed83a925f0252fee335e19b0e2686d884eb8ac11b5ec0b  original/new-evidence/v3-2/12_kingston/index.html
d87cf03a8a96af3f7fa6ea0b4a079e515061ec0b4fed813bda6861dabbf93cdf  original/new-evidence/v3-2/12_kingston/index-old.php
765b58074e526bb3863af417a6cdd999b7167e56da90b541bf7fbf2dbf1f2368  original/new-evidence/v3-2/12_kingston/index.php
83d264c49ef8f9565e60fb620cfe6e170fc957b92281bc431ef32aa29b7df7e1  original/new-evidence/v3-2/12_kingston/robots.txt
0c28bd9209ed4da3fc29f4bc8634768428c0ad457d283499be68c2abd8ba7b04  original/new-evidence/v3-2/12_kingston/sitemap.xml
5307ad0d0952edbb6a51a57693a9974221e30fc6218bc6994a5cd5b92f008b44  original/new-evidence/v3-2/13_james/google56ebde751572eee0.html
4f5ffe3881bdd6723507ac88b18e24bf8701fd17c0d38b8aaad7b5950f1af4dd  original/new-evidence/v3-2/13_james/index-old.php
8678144cc620f020124fcc66e4bf27707f0cfd1862981825f06c48868524a304  original/new-evidence/v3-2/13_james/index.php
83d264c49ef8f9565e60fb620cfe6e170fc957b92281bc431ef32aa29b7df7e1  original/new-evidence/v3-2/13_james/robots.txt
9caa603cce2e8f521fcff4f1e0e6ce72650a35eb974221848a35ccdf2d581bb0  original/new-evidence/v3-2/13_james/sitemap.xml
9c441659c5683c872871a7e41dfd7fa6565813eff34736886e6451630c072d2a  original/new-evidence/v3-2/.htaccess
72125a04ad1429d899227c230477615f2d985f8beba9e33133cdc8e68138cffa  original/new-evidence/v3-2/index.html
226e891e39d4bb0498aab3e7e66694eb976672e7d5e985fbab8c8a476de274fb  original/new-evidence/v3/google9a6324ba94a01bca.html
e96e84de3d7a760390a836fb7c97601e6f4a705b8557bbe13ef704cfdd50e345  original/new-evidence/v3/googlecd301594f3d47276.html
d10832f647c52b66b7ae8f78d9cd2ecf554c45f80b07386eeea8ab315a5dcd9a  original/new-evidence/v3/htaccess.txt
8cba949767032695c340a8dd7f377a943b6b1d25675f74c44a5bfb0854c86efb  original/new-evidence/v3/index.html
d87cf03a8a96af3f7fa6ea0b4a079e515061ec0b4fed813bda6861dabbf93cdf  original/new-evidence/v3/index-old.php
765b58074e526bb3863af417a6cdd999b7167e56da90b541bf7fbf2dbf1f2368  original/new-evidence/v3/index.php
02e68b03881329558d72ddfcc9af31879d7e4d0450319b09ef11143bf2adfe62  original/new-evidence/v3/sitemap.xml
3c57290e888de70b9c77e93119ab00eb641dd498f7552afe6463c6a78578b90d  original/v1/googlebot.html
75690795b16b9fdb2e8403a508a5da54ae7c1490a343135ca451218d41c245c1  original/v1/mail/index (2).zip
ba95dbeb5ba4ff17e068b0a3a951d1845a2df6eb5ad6c3d235d7cc9640070ec3  original/v1/mail/index.html
912a4add6352d76582e0ed1cad9bed6381dc9618beca0fe28de48ee8a3446a37  original/v1/mail/index.zip
143ae77941c1de1457406c7dc5a976dccdecbdb9bb19832508e1c44c6c1a331c  original/v1/public_html/nosotros/error_log
e96e84de3d7a760390a836fb7c97601e6f4a705b8557bbe13ef704cfdd50e345  original/v1/public_html/nosotros/googlecd301594f3d47276.html
1dad8cc34559b95938fb71d5f6c771ff95d7a9da7740212ff18222ceff044acc  original/v1/public_html/nosotros/index-old.php
0079114746bbdcfc78ed5ba5449018e0129d3bbffc1d37ba246fce602b070f5f  original/v1/public_html/nosotros/index.php
83d264c49ef8f9565e60fb620cfe6e170fc957b92281bc431ef32aa29b7df7e1  original/v1/public_html/nosotros/robots.txt
62ce289e2056f7a980809dafd07b3e66f3191a6d87706e37f2f3ddaa9c94d546  original/v1/public_html/nosotros/sitemap.xml
36270cffe44047aa03aa1c914fa2fd42d09db27149689d62c6663b1144c8dba3  original/v1/raw access/accesslog_[CLIENT_DOMAIN]_11_15_2026
291267bc417d8346cf50b29a42397b8b37263339861f56d2452238d9b2d4b8f2  original/v1/raw access/sslaccesslog_[CLIENT_DOMAIN]_11_15_2026
dd768e9c7628b80fa3399e9a3a03995c213412c7b5ec187ae41a3d70c8b48129  original/v1/visitor.html
2dfc6158074b725e08dfa37177eba3180c56ea865de3fa50b530057950f6f489  original/v2/mail/index (2).zip
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855  original/v2/mail/index.html
a06978f058920d4de65e92c78e1135d9693945cb3e6c2a91e6945e749fa57d52  original/v2/mail/index.zip
ef8ffd6339257e71581c2d51857852ff04679ee056530b4d6d20374353e61d65  original/v3/12_kingston/google7bc0f0042565a535.html
109cc3318534830eceed83a925f0252fee335e19b0e2686d884eb8ac11b5ec0b  original/v3/12_kingston/index.html
d87cf03a8a96af3f7fa6ea0b4a079e515061ec0b4fed813bda6861dabbf93cdf  original/v3/12_kingston/index-old.php
765b58074e526bb3863af417a6cdd999b7167e56da90b541bf7fbf2dbf1f2368  original/v3/12_kingston/index.php
83d264c49ef8f9565e60fb620cfe6e170fc957b92281bc431ef32aa29b7df7e1  original/v3/12_kingston/robots.txt
0c28bd9209ed4da3fc29f4bc8634768428c0ad457d283499be68c2abd8ba7b04  original/v3/12_kingston/sitemap.xml
5307ad0d0952edbb6a51a57693a9974221e30fc6218bc6994a5cd5b92f008b44  original/v3/13_james/google56ebde751572eee0.html
8678144cc620f020124fcc66e4bf27707f0cfd1862981825f06c48868524a304  original/v3/13_james/index (1).php
4f5ffe3881bdd6723507ac88b18e24bf8701fd17c0d38b8aaad7b5950f1af4dd  original/v3/13_james/index-old (1).php
83d264c49ef8f9565e60fb620cfe6e170fc957b92281bc431ef32aa29b7df7e1  original/v3/13_james/robots (1).txt
9caa603cce2e8f521fcff4f1e0e6ce72650a35eb974221848a35ccdf2d581bb0  original/v3/13_james/sitemap (1).xml
72125a04ad1429d899227c230477615f2d985f8beba9e33133cdc8e68138cffa  original/v3/mail/index (1).html
9c0b60ada22ec6affda86eca9436cd0c53df04ce1bc06598657788c6c37c0303  original/v4/mail/index.html
adf14da92f5fa9cdc1d9497adc64a19153325ddf6f808bed5dd108d2b33e3023  original/v4/public_html/novedades/error_log
a1954e1a6d4456eb1831d4195ab728ed82679ff062037caa9aff1c3178faf9e5  original/v4/public_html/novedades/google5d33d1e254c564e8.html
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855  original/v4/public_html/novedades/index.html
3cbcbd83d4facad41d37a0f7be4531482f0afcb839b3105eb82c6fefafbd952e  original/v4/public_html/novedades/index-old.php
765b58074e526bb3863af417a6cdd999b7167e56da90b541bf7fbf2dbf1f2368  original/v4/public_html/novedades/index.php
83d264c49ef8f9565e60fb620cfe6e170fc957b92281bc431ef32aa29b7df7e1  original/v4/public_html/novedades/robots.txt
95fc164b8f7eef952b329c749ccd5857ede429b3ef35915587230222f50d6c66  original/v4/public_html/novedades/sitemap.xml
9483245b9cba66e66f56b676e4dd7062c845173001858a751a3b20b2e5973cdd  original/v4/public_html/ofertas/error_log
a1954e1a6d4456eb1831d4195ab728ed82679ff062037caa9aff1c3178faf9e5  original/v4/public_html/ofertas/google5d33d1e254c564e8.html
ff02fdc1a9484471140f21c2aec9c78bbc3d3978c2d5adaab8e8b1a5380a44cd  original/v4/public_html/ofertas/index-old.php
ed57a48a5f87de18d978ed54cbfb41760898435225ba3e539f9ea9b682e917c8  original/v4/public_html/ofertas/index.php
83d264c49ef8f9565e60fb620cfe6e170fc957b92281bc431ef32aa29b7df7e1  original/v4/public_html/ofertas/robots.txt
82029d74b03ac1322b2f081d756f149cd7b7f7ebdea9dc5bc812676f68b9f08d  original/v4/public_html/ofertas/sitemap.xml
8d2f8faff2f195740b490ac260a65ac060468ea66c984afc4778b0d8628d8781  original/v5/mail/home (2).zip
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855  original/v5/mail/home.html
9b92c1015ce904887ffedc58c8188522c24664902355f7b0547bcfe48833979c  original/v5/mail/home.zip
c007205440db2e460c9cb10526eff660889f4b83abb6e7db8dff60579c935826  original/v5/mail/index (1).html
e96e84de3d7a760390a836fb7c97601e6f4a705b8557bbe13ef704cfdd50e345  original/v5/public_html/novedades/googlecd301594f3d47276.html
cda5e27943e36f6c1314523b5ddb2f74298f32454abf118ac23a25f49d4e27c7  original/v5/public_html/novedades/index-old.php
6f155f8c67f442ba4c2264106d1628876b20b68b659f503de3d7fb2efc0f21df  original/v5/public_html/novedades/index.php
83d264c49ef8f9565e60fb620cfe6e170fc957b92281bc431ef32aa29b7df7e1  original/v5/public_html/novedades/robots.txt
3a78e960402d5413edfa9bdb1499e67aaf12155b8ff8885b0d9fb314622ae4a9  original/v5/public_html/novedades/sitemap.xml
e96e84de3d7a760390a836fb7c97601e6f4a705b8557bbe13ef704cfdd50e345  original/v5/public_html/tiendas/googlecd301594f3d47276 (1).html
df6cfd8d018a4cf69a996837af562ceb8d60da7e68ad8b83be31b365f5a794f8  original/v5/public_html/tiendas/index (1).php
3df2d6299a76a87c487c374b5da420df229ae742e54c4eb94fe3b3c62a083d83  original/v5/public_html/tiendas/index-old (1).php
83d264c49ef8f9565e60fb620cfe6e170fc957b92281bc431ef32aa29b7df7e1  original/v5/public_html/tiendas/robots (1).txt
ab2820c017c82b1f17f3b619288def1182de1fa083ad3fc1ab1f440843d2a2c3  original/v5/public_html/tiendas/sitemap (1).xml
00bd805b098abd7a86ec4ad2e09dce2692784f8b87b1528e1b35f733eda6a0de  original/v6/public_html/index.html
9d3986c95be80f25665eb864c505813eddc21c40b7220ec290a67e4260111099  original/v6/public_html/index.php
d4d63ea21a31e40d9a5d19293134622f4189aaa2587b508a87fd450f1a5aa84c  original/v7/public_html/google83cb3787dadbd8a3.html
a0f4ab2928c378de82dc090ef42a38e3daa8cb6d13153a3f77a7fdb3c4bcc598  original/v7/public_html/.htaccess
b91ac71561a281c01e45e35e518a846f0aa3367bca339306b43e09f0e131ddb6  original/v7/public_html/index.html
8746e628b0d3613300c8e56e312aadf4de41dc497156da72407a5bcbd650de1e  original/v7/public_html/index-old.php
765b58074e526bb3863af417a6cdd999b7167e56da90b541bf7fbf2dbf1f2368  original/v7/public_html/index.php
003c762cd392e7c377ff5c39c42832f09d206a28a79aff436fa28395b498204d  original/v7/public_html/robots.txt
0c4ba5a3a05bb6c9bd86a7e4e0eeb99c8cee579d930118f1c9ec23ac650f0840  original/v7/public_html/sitemap.xml
3fb621e63a5fa3592b318ee5d0543c2afce8ff72b800b6b21c00f7d8c05b72c4  original/v7/public_html.zip
```
*Generated with the command below, from the `evidence` folder (91 files; 24 mailbox files and 34,619-file folder described below are not listed):*

```sh
find original checks -type f -not -path 'original/new-evidence/v4 public_html/*' -print0 | sort -z | xargs -0 sha256sum | grep -v -E '/mail/(dovecot|maildirsize|mailbox_format|\.|new/)' | sed -E 's/accesslog_[^_\/]*_11_15_2026/accesslog_[CLIENT_DOMAIN]_11_15_2026/'
```
**Notes on this inventory:**

- The 24 mailbox files of Account 1 (`dovecot*`, `maildirsize` and similar) are kept in my local inventory (115 files in total) and are not listed here. They hold no kit content, and their names include the hosting server's name.
- `new-evidence/v2` and `new-evidence/v3-2` are a second download of files that are already listed under `v2` and `v3`. The hashes are identical. Their `.htaccess` is not part of the kit.
- `new-evidence/v3` is the root of Account 3's `public_html`, downloaded on 8 Dec 2026 before the cleaning. `google9a6324ba94a01bca.html` and `htaccess.txt` are leftovers of the site's older Joomla installation and are not part of the kit.
- `v7` comes from the backup `public_html.zip` of 11 Aug 2026. In it, `index-old.php` appears to be Joomla's own `index.php` renamed, and `robots.txt` (dated 2014) and `.htaccess` (a cPanel handler and an error page line) are not part of the kit.
- `new-evidence/v4 public_html` (34,619 files, 2.7 GB, downloaded on 8 Dec 2026) is not listed file by file. The SHA-256 of the manifest with every file hash is `16ca327ea06403d0fff599e0fc3cd6de9b02daa478a0b461e808f8d689f438a0`. I have not analysed its contents yet.
- `checks/` holds the script and the output of the 9 Dec 2026 check (Appendix B).

### Appendix B: Commands used

| # | Date | Purpose | Command |
|---|---|---|---|
| 1 | 10 Nov 2026 | Show the LiteSpeed comment and the version strings in `/nosotros/` (screenshot 02, section 4) | `curl -s "https://[CLIENT_DOMAIN]/nosotros/" \| grep -oE 'Page generated by[^>]*\|ver=7\.[0-9.]+' \| sort -u \| head` |
| 2 | 10 Nov 2026 | Check that the cloaking no longer serves the spam after the cleanup (screenshot 06, section 4) | `curl -s -A "Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)" "https://[CLIENT_DOMAIN]/nosotros/?x=$RANDOM" \| grep -ci "slot gacor"` |
| 3 | not recorded | Count the links in `mail/index.html` by destination (section 5.2) | `grep -noE '<a href="[^"]*"' index.html \| sed 's/^[0-9]*://' \| sort \| uniq -c \| sort -rn \| head` |
| 4 | not recorded | Count the hosts mentioned in `mail/index.html` (section 5.2) | `grep -oE 'https?://[^/"'"'"' <>)\\]+' index.html \| sort \| uniq -c \| sort -rn` |
| 5 | 10 Dec 2026 (earlier runs not recorded) | Hash the collected evidence (Appendix A) | The command printed under the list in Appendix A |
| 6 | 9 Dec 2026 | Hash the Account 7 backup, show its file date and list the kit files inside it (screenshot 19, section 5.2) | `sha256sum public_html.zip`, `stat -c '%y  %s bytes  %n' public_html.zip` and `unzip -l public_html.zip \| grep -E ' public_html/(google83cb3787dadbd8a3\.html\|index\.html\|index-old\.php\|index\.php\|sitemap\.xml)$'` |
| 7 | 9 Dec 2026 | Extract the kit files and two other small files from the backup into the evidence folder (`v7`) | `unzip -o public_html.zip public_html/index.php public_html/index-old.php public_html/index.html public_html/sitemap.xml public_html/google83cb3787dadbd8a3.html public_html/robots.txt public_html/.htaccess` |
| 8 | 9 Dec 2026 | Hash the extracted files, read the kit's `index.php`, read the first 30 lines of `index-old.php` and count the lines of `index.html` that contain `slot gacor` (section 5.2) | `sha256sum index.php index-old.php index.html sitemap.xml robots.txt google83cb3787dadbd8a3.html`, `cat index.php`, `cat index-old.php \| head -n 30` and `grep -c -i "slot gacor" index.html` |
| 9 | 9 Dec 2026 (15:38 UTC) | Googlebot and normal-browser check of 11 URLs of the 7 accounts, after the cleaning (section 9) | `./ua_check.sh sites.txt \| tee check-2026-12-09.txt` (the script and its output are below; `sites.txt` holds the real URLs and is not published) |
| 10 | 10 Dec 2026 | Hash every file of `new-evidence/v4 public_html` into a manifest and hash the manifest (Appendix A, notes) | `find "v4 public_html" -type f -print0 \| sort -z \| xargs -0 sha256sum > manifests/new-evidence-v4-public_html.sha256`, `wc -l` and `sha256sum` of that manifest |
| 11 | 10 Nov 2026 | Save the response of `/nosotros/` for a Googlebot `User-Agent` and for a normal browser, compare their sizes (1,145,954 and 225,509 bytes) and read the start of the Googlebot response (screenshot 05, sections 4 and 6) | `curl -s -A "Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)" "https://[CLIENT_DOMAIN]/nosotros/" -o googlebot.html`, `curl -s -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/124.0 Safari/537.36" "https://[CLIENT_DOMAIN]/nosotros/" -o visitor.html`, `wc -c googlebot.html visitor.html` and `head -c 1500 googlebot.html` |

#### The check script (row 9)

`ua_check.sh`, SHA-256 `312bfe11fb9ee41b324b72f61014a6386d3a5a0d877815e52b318456dfe31e78`:

```bash
#!/usr/bin/env bash
GB='Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)'
VS='Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/124.0 Safari/537.36'
KW='gacor|sbobet|atlasbet|cuanwin|asia4d'
T=$(mktemp -d)
echo "Check run: $(date -u '+%Y-%m-%d %H:%M UTC')"
printf '%-8s %-14s %-12s %-14s %s\n' ACCOUNT PATH GBOT_BYTES VISITOR_BYTES SPAM_LINES_GBOT
while read -r acc url; do
  path="/${url#*://*/}"
  g=$(curl -s -L -A "$GB" "${url}?x=$RANDOM" -o "$T/g.html" -w '%{size_download}')
  v=$(curl -s -L -A "$VS" "${url}?x=$RANDOM" -o "$T/v.html" -w '%{size_download}')
  s=$(grep -ciE "$KW" "$T/g.html")
  printf '%-8s %-14s %-12s %-14s %s\n' "$acc" "$path" "$g" "$v" "$s"
done < "$1"
rm -rf "$T"
```

Output, `check-2026-12-09.txt`, SHA-256 `2f89f6a66ad45d1b5529c6818544a8c96b2da266e714b18550b70795b4f3b1fb`:

```
Check run: 2026-12-09 15:38 UTC
ACCOUNT  PATH           GBOT_BYTES   VISITOR_BYTES  SPAM_LINES_GBOT
1        /nosotros/     1712522      1712522        0
2        /              87369        87369          0
3        /              38294        38294          0
3        /12_kingston/  38294        38294          0
3        /13_james/     38294        38294          0
4        /ofertas/      97417        97418          0
4        /novedades/    97420        97420          0
5        /novedades/    37484        37484          0
5        /tiendas/      37481        37482          0
6        /              52480        52480          0
7        /              89945        89945          0
```

The script counts the lines of the Googlebot response that contain one of five keywords (`gacor`, `sbobet`, `atlasbet`, `cuanwin`, `asia4d`). It does not count occurrences, and it only covers the URLs listed in `sites.txt`.

### Appendix C: Screenshots

Each screenshot is named with its number and the account (when it belongs to one). All client domains, names and session details are covered with solid black boxes. I did not verify the timezone of the times shown in the File Manager screenshots, so I only use the dates.

| Figure | Account | What it shows |
|---|---|---|
| [01](figures/01-broken-about-page.png) | 1 | The `/nosotros/` page of the client's website broken, which started the investigation |
| [02](figures/02-litespeed-still-appears-outdated-despite-update.png) | 1 | Output of a curl command on `/nosotros/`: the page comment says it was generated by LiteSpeed Cache 4.6 on 6 Mar 2026 07:31:29, after I had updated the plugin to 7.9.3 |
| [03](figures/03-files-found-in-public_html-nosotros.png) | 1 | Files found in `public_html/nosotros/`, with the File Manager dates (9 Mar 2026) |
| [04](figures/04-contents-of-home-mail.png) | 1 | Contents of the `mail/` folder in the home directory: `index.html` (1.09 MB, 9 Mar 2026 15:48) and two zip files, `index.zip` and `index (2).zip` (9 Mar 2026 16:01 and 16:02) |
| [05](figures/05-what-crawlers-get.png) | 1 | Curl requests to `/nosotros/` with a Googlebot UA and with a normal browser UA: 1,145,954 bytes against 225,509. The Googlebot response starts with the title of a gambling page |
| [06](figures/06-clean-google-bot-check.png) | 1 | After cleaning: a Googlebot-UA request to `/nosotros/` with a random query string, and `grep -ci "slot gacor"` prints 0 |
| [07](figures/07-account-1-payload-opened-locally.png) | 1 | The payload `mail/index.html` opened locally on my analysis machine. It shows a gambling page (ASIA4D) with spam images |
| [08](figures/08-account-1-payload-link-landing-page.png) | 1 | The address from the `amphtml` link of the payload, opened in the browser: a gambling landing page (ATLASBET88). |
| [09](figures/09-account-1-payload-link-chat-page.png) | 1 | The chat page of the gambling operator, opened from the "LIVECHAT" button of the page in figure 08 |
| [10](figures/10-potentially-infected-sites.png) | 1 | The open directory listing of `/2026/6/` on the attacker's server: folders named after websites (names covered). The visible entries are dated between 4 Mar and 1 Aug 2026 |
| [11](figures/11-account-2-same-technique.png) | 2 | File Manager, `mail/` folder: `index.zip` and `index (2).zip` dated 16 Mar 2026, and an `index.html` of 0 bytes dated 28 Sep 2026 |
| [12](figures/12-account-4-novedades-dates.png) | 4 | File Manager, `public_html/novedades/`: kit files dated 8 Mar 2026 and an `index.html` of 0 bytes dated 29 Mar 2026 |
| [13](figures/13-account-3-googlebot-user-agent.png) | 3 | The home page of the site opened with the Googlebot UA set in the browser's developer tools: it shows a gambling page (SBOBET88) made to look like an online shop |
| [14](figures/14-account-6-googlebot-user-agent.png) | 6 | The home page of the site opened with the Googlebot UA set in the browser's developer tools: it shows a gambling pop-up (CUANWIN138) over the page |
| [15](figures/15-litespeed-plugin-version.png) | 1 | The LiteSpeed Cache entry in the WordPress plugin list: version 7.9.3 |
| [16](figures/16-account-4-ofertas-normal-visitor.png) | 4 | `/ofertas/` opened as a normal visitor: pages that belong to another organisation (names and contact details covered). See Section 5.2 |
| [17](figures/17-account-4-ofertas-googlebot-user-agent.png) | 4 | `/ofertas/` opened with the Googlebot UA set in the browser's developer tools: a gambling page (ATLASBET88). See Section 5.2 |
| [18](figures/18-account-4-novedades-normal-visitor.png) | 4 | `/novedades/` opened as a normal visitor: another page that belongs to the same organisation (names covered). See Section 5.2 |
| [19](figures/19-account-7-kit-in-backup.png) | 7 | Terminal: SHA-256 and file date of the backup `public_html.zip`, and the five kit files inside it, dated 19 Mar 2026 (08:40 to 08:42) |
| [20](figures/20-account-3-12_kingston-dates.png) | 3 | File Manager, `public_html/12_kingston/`: kit files dated 27 Apr 2026 |
| [21](figures/21-account-3-13_james-dates.png) | 3 | File Manager, `public_html/13_james/`: kit files dated 25 Mar 2026 |
| [22](figures/22-account-3-public_html-root-dates.png) | 3 | File Manager, root of `public_html`: kit files (highlighted) dated 9 Mar 2026, among the files of the old Joomla site dated 2019 |
| [23](figures/23-account-5-tiendas-dates.png) | 5 | File Manager, `public_html/tiendas/`: kit files dated 18 Mar 2026 |
| [24](figures/24-account-5-novedades-dates.png) | 5 | File Manager, `public_html/novedades/`: kit files dated 18 Mar 2026 |

### Appendix D: MITRE ATT&CK mapping

| Technique | What happened in this incident | Label | Section of the report |
|---|---|---|---|
| T1608.006 SEO Poisoning | The attacker deployed kits that served spam only to crawlers and not to normal visitors, in the accounts tested (1, 3, 4 and 6) | *Confirmed* | 5, 8 |
| T1078 Valid Accounts | The attacker may have used stolen cPanel or CMS credentials to place the files. The root cause was not proven | *Hypothesis* | 7 |
| T1036.005 Masquerading | Some kit files were named like Google site verification files and the kit was found in folders named like normal pages of the site. The purpose of the names was not proven | *Likely* | 5 |

### Appendix E: Publication notes

**Permission:**
The publication of this report was allowed in writing by my manager on 9 Dec 2026.

**Privacy:**
Client domains, hostnames, names of people, organizations, phone numers and session details were covered. I used black boxes, [CLIENT_DOMAIN] in the text and defanged indicators.

**Not published:**
The evidence files (kit files, backups, logs) are kept private. Only the hashes are published.

**Use of AI:**
I used an AI assistant as guide, to review the report and to learn some commands. The investigation, the evidence and the conclusions are mine.
