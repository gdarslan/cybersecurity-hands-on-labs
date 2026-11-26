# Wireless and authentication security exercises

The foundational Wi-Fi exercise explored WPA2-Personal authentication on laboratory equipment. A four-way handshake was observed and recorded. The result demonstrated observable authentication behavior and provided context for why shared-password strength matters; successful recovery of the wireless password was not established in the reported result.

A separate intentionally vulnerable DVWA authentication exercise used Burp Suite to compare responses to repeated test login attempts. The documented result was successful login with a weak test password. This illustrates how weak credentials and insufficient online authentication controls can affect security even when the service is otherwise functioning.

## Defensive measures

- Choose high-entropy passwords where password authentication is required.
- Prefer individually managed enterprise identities for appropriate organizational wireless networks.
- Use rate limiting, appropriate multi-factor authentication and login monitoring on web applications.
- Store passwords with suitable deliberately expensive password hashing and unique salts.
- Review wireless client trust and management-frame protection independently of password policy.

This is a summary of completed educational observations. It does not publish captures, identities, test credentials, wordlists or attack instructions. See the separate [WPA2-Enterprise research](https://github.com/gdarslan/wpa2-enterprise-security-research) for the deeper individual assessment.
