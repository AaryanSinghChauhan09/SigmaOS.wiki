# SigmaOS-activitypub

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

This repository is currently a minimal no_std component identity scaffold. Its library exposes a Component named SigmaOS-activitypub.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-activitypub

## API surface

- struct `Actor`
- struct `PublicKey`
- struct `Attachment`
- struct `Object`
- struct `Tag`
- struct `Activity`
- struct `FederationServer`
- struct `ServerStatistics`
- struct `ActivityPubManager`
- struct `FederationStatistics`
- struct `FederationExport`
- enum `ObjectType`
- enum `ActivityType`
- fn `add_activity()`
- fn `add_actor()`
- fn `add_object()`
- fn `create_activity()`
- fn `create_article()`
- fn `create_follow_activity()`
- fn `create_image()`
- fn `create_like_activity()`
- fn `create_note()`
- fn `export_data()`
- fn `follow()`
- fn `get_activities_by_actor()`
- fn `get_activities_by_type()`
- fn `get_activity()`
- fn `get_actor()`
- fn `get_all_activities()`
- fn `get_all_actors()`
- fn `get_all_objects()`
- fn `get_followers()`
- fn `get_following()`
- fn `get_likes()`
- fn `get_object()`
- fn `get_objects_by_actor()`
- fn `get_objects_by_type()`
- fn `get_statistics()`
