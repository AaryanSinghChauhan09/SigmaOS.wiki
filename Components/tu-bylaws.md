# SigmaOS-tu-bylaws

**Engine:** `governance_doc`  
**Category:** Documentation  
**Language:** rust

SigmaOS tu-bylaws component (Arch Linux inspired) (upstream: archlinux/tu-bylaws)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-tu-bylaws

## API surface

- enum `ProposalKind`
- enum `ProposalState`
- enum `Vote`
- struct `VoteTally`
- fn `cast()`
- fn `yes_exceeds_half()`
- fn `yes_two_thirds()`
- struct `SvpConfig`
- struct `Proposal`
- struct `SvpEngine`
- fn `new()`
- fn `propose()`
- fn `advance()`
- fn `vote()`
- fn `tally()`
- fn `get()`
- enum `BylawsError`
- struct `Section`
- struct `BylawsDocument`
- fn `find_section()`
- fn `titles()`
- fn `parse_document()`
- fn `load_document()`
