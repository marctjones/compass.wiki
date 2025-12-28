# Privacy Features

Compass implements multiple layers of privacy protection.

## Tracker Blocking

Compass blocks known tracking domains from loading.

### How It Works

1. Maintain a blocklist of tracking domains
2. Intercept network requests via Rigging
3. Block requests to domains on the blocklist
4. Display count of blocked trackers

### Blocklist Sources

- EasyList
- EasyPrivacy
- Custom lists

## Fingerprint Resistance

Reduce browser fingerprinting to make users less identifiable.

### Techniques

| Feature | Protection |
|---------|------------|
| **Canvas** | Noise injection |
| **WebGL** | Parameter normalization |
| **Fonts** | Limit enumeration |
| **Screen** | Resolution spoofing |
| **Audio** | AudioContext protection |
| **Battery** | API blocking |
| **Sensors** | API blocking |

### Testing

Verify fingerprint resistance at:
- https://amiunique.org
- https://browserleaks.com
- https://coveryourtracks.eff.org

## Privacy Headers

Compass sends privacy-respecting HTTP headers:

| Header | Value | Purpose |
|--------|-------|---------|
| `DNT` | `1` | Do Not Track |
| `Sec-GPC` | `1` | Global Privacy Control |
| `User-Agent` | Normalized | Reduce fingerprint |

## Cookie Isolation

### First-Party Isolation

Cookies are isolated per first-party domain:
- `example.com` cookies can't be read by `tracker.com`
- Prevents cross-site tracking

### Third-Party Cookie Blocking

- Block third-party cookies by default
- Option to allow for specific sites

## HTTPS-Only Mode

- Upgrade HTTP requests to HTTPS automatically
- Warn on insecure connections
- Block mixed content

## See Also

- [[Tor-Integration]]
- [[Transport-Modes]]
