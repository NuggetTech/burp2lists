# burp2lists

Turn messy URL exports (Burp “Copy URLs”, proxy logs, random notes) into **clean, deduped lists** you can feed into Kali tooling.

This is intentionally a boring “input hygiene” tool.
- It does **not** scan.
- It does **not** do scope logic.

## Install (Kali)

```bash
git clone https://github.com/NuggetTech/burp2lists
cd burp2lists
sudo install -m 0755 burp2lists /usr/local/bin/burp2lists
```

## Usage

```bash
burp2lists -i urls.txt -o out
```

If you have relative paths and want to join them:

```bash
burp2lists -i paths.txt -o out --base-url https://target.tld
```

## Output

`out/`
- `urls.txt` — normalized unique URLs
- `hosts.txt` — hostnames
- `hosts_with_port.txt` — host:port entries when present
- `paths.txt` — paths (no query)
- `params.txt` — parameter names

## Example workflows

- `httpx -l out/hosts.txt -sc -title -server -tech-detect`
- `ffuf -u https://FUZZ.target.tld -w subdomains.txt`
- `paramdiff --urls out/urls.txt --params out/params.txt`

## License

MIT
