# urban-rotary-phone
#!/usr/bin/env python3
import requests
import sys
import subprocess
import json
import re
from urllib.parse import urljoin

GITHUB_API = "https://api.github.com"
HEADERS = {'User-Agent': 'Mozilla/5.0 (compatible; PentestBot/1.0)'}

def query_api(endpoint):
    resp = requests.get(urljoin(GITHUB_API, endpoint), headers=HEADERS)
    if resp.status_code == 404:
        print(f"[-] Not found: {endpoint}")
        return None
    return resp.json() if resp.ok else None

def main(owner, repo):
    print(f"[+] Recon on github.com/{owner}/{repo}\n")
    
    # 1. Repo metadata
    repo_info = query_api(f"/repos/{owner}/{repo}")
    if repo_info:
        print("[+] Repo found:", json.dumps({k: v for k, v in repo_info.items() 
                                             if k in ['private', 'fork', 'language', 'stargazers_count', 'vulnerability_alerts']}, indent=2))
    else:
        print("[-] Repo not public/accessible")
    
    # 2. User/org info
    user_info = query_api(f"/users/{owner}")
    print("\n[+] Owner info:", json.dumps({k: v for k, v in user_info.items() 
                                          if k in ['public_repos', 'email', 'blog', 'location']}, indent=2) if user_info else "[-] User not found")
    
    # 3. Repos enum
    repos = query_api(f"/users/{owner}/repos?per_page=100")
    if repos:
        print(f"\n[+] Owner repos ({len(repos)}):")
        for r in repos:
            print(f"  - {r['name']} ({r['private']}, stars: {r['stargazers_count']}, lang: {r.get('language', 'N/A')})")
    
    # 4. Contents enum (main branch)
    contents = query_api(f"/repos/{owner}/{repo}/contents/?ref=main")
    if contents:
        print("\n[+] Root files/dirs:")
        for item in contents:
            print(f"  {item['name']} ({item['type']}, size: {item['size']})")
    
    # 5. Git clone + secret scan
    git_url = f"https://github.com/{owner}/{repo}.git"
    try:
        subprocess.run(["git", "clone", "--depth=1", git_url, "temp_scan"], 
                       capture_output=True, check=True)
        print(f"\n[+] Cloned {git_url}, scanning secrets...")
        result = subprocess.run(["trufflehog", "git", "temp_scan"], 
                                capture_output=True, text=True, check=False)
        if "No secrets detected" not in result.stdout:
            print("[!] POTENTIAL SECRETS:\n" + result.stdout)
        else:
            print("[+] No secrets found")
        subprocess.run(["rm", "-rf", "temp_scan"], check=True)
    except subprocess.CalledProcessError:
        print(f"[-] Failed to clone/scan {git_url} (private or empty)")
    
    # 6. Search code/issues for secrets (dork-style)
    search_q = f"repo:{owner}/{repo} password OR key OR token OR secret"
    search = query_api(f"/search/code?q={search_q}")
    if search and search.get('total_count', 0) > 0:
        print(f"\n[+] Code search hits ({search['total_count']}):")
        for item in search.get('items', [])[:5]:
            print(f"  - {item['name']}#{item['path']}: {item['html_url']}")
    
    print("\n[+] Recon complete. Next: Fork for deeper git log analysis or use ghidra for binaries.")

if __name__ == "__main__":
    if len(sys.argv) != 3:
        print("Usage: python3 github_recon.py <owner> <repo>")
        sys.exit(1)
    main(sys.argv[1], sys.argv[2])
