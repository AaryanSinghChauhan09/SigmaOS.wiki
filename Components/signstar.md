# SigmaOS-signstar

**Engine:** `unknown`  
**Category:** Unclassified  
**Language:** rust

SigmaOS signstar component (Arch Linux inspired) (upstream: archlinux/signstar)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-signstar

## API surface

- struct `GpgSigner`
- fn `new()`
- fn `with_gpg()`
- enum `RequestError`
- enum `HostError`
- enum `BackendType`
- trait `Signer`
- struct `LocalFileSigner`
- fn `with_backend_type()`
- struct `Host`
- fn `handle_json()`
- fn `handle_request()`
- fn `finalize_request()`
- fn `signer()`
- fn `armored_certificate()`
- fn `write_all()`
- enum `HashType`
- enum `SignatureType`
- struct `SignatureRequestInput`
- struct `SignatureRequestOutput`
- fn `new_openpgp_v4()`
- fn `is_openpgp_v4()`
- struct `Required`
- struct `Request`
- fn `from_reader()`
- fn `to_writer()`
- fn `to_json()`
- fn `from_json()`
- fn `validate()`
- fn `for_file()`
- struct `Response`
- fn `v1()`
- fn `signature_to_writer()`
- fn `signature()`
- enum `CertificateType`
- fn `with_framing()`
- struct `CertificateData`
- struct `Certificate`
- struct `Certificates`
- enum `ConfigError`
