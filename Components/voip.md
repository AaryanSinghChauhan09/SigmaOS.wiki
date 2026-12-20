# SigmaOS-voip

**Engine:** `voip_stack`  
**Category:** Networking  
**Language:** rust

Parses SIP request and status messages (RFC 3261 subset): start line, Via/From/To/CSeq/Call-ID/Contact/Max-Forwards headers, Content-Length body split, and compact-header forms. Std-only.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-voip

## API surface

- enum `SipMethod`
- fn `parse()`
- fn `as_str()`
- enum `SipClass`
- fn `from_code()`
- enum `SipMessage`
- fn `header()`
- fn `headers()`
- fn `body()`
- fn `call_id()`
- fn `cseq()`
- enum `SipError`
