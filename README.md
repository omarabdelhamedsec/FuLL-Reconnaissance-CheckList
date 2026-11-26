# Web Application Full Reconnaissance Checklist

Practical, structured reconnaissance workflow and command reference for mapping attack surface before manual testing in Burp Suite.

## 1. Scope & Subdomain Enumeration
* Verify in-scope and out-of-scope targets, wildcards (`*.target.com`), and rules of engagement.
* Passive subdomain discovery and deduplication:
  $ subfinder -d target.com -all -silent -o subs_passive.txt
  $ assetfinder --subs-only target.com >> subs_passive.txt
  $ sort -u subs_passive.txt -o subs_all.txt
* Probe live HTTP/HTTPS hosts, status codes, titles, and tech stack:
  $ httpx -l subs_all.txt -sc -title -td -silent -o live_hosts.txt

## 2. Port & Service Scanning
* Scan top ports and service versions on live hosts or IPs to catch non-standard web ports (`8080`, `8443`, `8000`, `9000`):
  $ naabu -list subs_all.txt -top-ports 1000 -silent -o open_ports.txt
  $ nmap -iL open_ports.txt -sV -sC -oN nmap_services.txt

## 3. Crawling & JavaScript Analysis
* Collect historical URLs and perform active crawling for hidden endpoints:
  $ katana -list live_hosts.txt -d 3 -jc -silent -o endpoints.txt
  $ gau target.com --subs >> endpoints.txt
  $ sort -u endpoints.txt -o all_urls.txt
* Isolate `.js` files to inspect API routes, endpoints, and hardcoded tokens/secrets:
  $ grep -iE "\.js(\?|$)" all_urls.txt | sort -u > js_files.txt

## 4. Content & Directory Discovery
* Fuzz directories, admin panels, debug pages, backups, and exposed config/git files:
  $ ffuf -u https://target.com/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt -mc 200,204,301,302,307,401,403 -o ffuf_dirs.json

## 5. Parameter Discovery & Attack Mapping
* Extract parameterized URLs and group inputs by vulnerability class prior to manual exploitation:
  * **XSS / SSTI:** `q=`, `search=`, `query=`, `name=`, `msg=`, `redirect=`
  * **SQLi / IDOR:** `id=`, `user_id=`, `account=`, `order=`, `item=`, `cat=`
  * **SSRF / LFI / Open Redirect:** `url=`, `next=`, `dest=`, `file=`, `path=`, `page=`
* Check `robots.txt`, `sitemap.xml`, HTTP response headers, and HTML comments for hidden paths or sensitive notes.
*
