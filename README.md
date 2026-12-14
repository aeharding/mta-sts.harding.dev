# mta-sts.harding.dev

Static MTA-STS policy (RFC 8461) for `harding.dev`, hosted off-home on GitHub Pages so emergency email MX cutover works immediately during a home NAS or fiber outage.

- Policy file: `.well-known/mta-sts.txt` (`.nojekyll` is required so GitHub Pages serves dotfiles).
- To cut over in an outage: edit `.well-known/mta-sts.txt` (`mode: testing` or backup `mx:`), push to `main`, and bump the `id=` timestamp on the `_mta-sts.harding.dev` DNS TXT record.
