# SigmaOS-greeter

**Engine:** `greeter`  
**Category:** Desktop/UI  
**Language:** shell

Slick login greeter with user list & a11y

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-greeter

## API surface

- enum `GreeterError`
- enum `SessionType`
- struct `UserEntry`
- fn `new()`
- struct `AccessibilityConfig`
- enum `AuthState`
- struct `GreeterSession`
- fn `active_session()`
- fn `register_user()`
- fn `select_user()`
- fn `authenticate()`
- fn `state()`
- fn `selected_user()`
- fn `users()`
- fn `user_count()`
- fn `remove_user()`
- fn `save_to()`
- fn `load_from()`
