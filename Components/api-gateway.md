# SigmaOS-api-gateway

**Engine:** `web_server`  
**Category:** Web Services  
**Language:** rust

Simple API gateway with route-based request routing and middleware

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-api-gateway

## API surface

- struct `Request`
- fn `new()`
- fn `with_header()`
- fn `with_body()`
- struct `Response`
- fn `ok()`
- fn `not_found()`
- fn `internal_error()`
- enum `GatewayError`
- struct `ApiGateway`
- fn `add_middleware()`
- fn `add_route()`
- fn `handle()`
