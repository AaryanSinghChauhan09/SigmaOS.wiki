# SigmaOS-activitypub

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

Provides ActivityPub protocol implementation for federated social networking, including actors, activities, objects, and federation with other servers.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-activitypub

## API surface

- enum `ObjectType`
- enum `ActivityType`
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
- fn `new()`
- fn `with_actor()`
- fn `add_actor()`
- fn `remove_actor()`
- fn `get_actor()`
- fn `get_all_actors()`
- fn `add_object()`
- fn `remove_object()`
- fn `get_object()`
- fn `get_all_objects()`
- fn `get_objects_by_type()`
- fn `get_objects_by_actor()`
- fn `add_activity()`
- fn `remove_activity()`
- fn `get_activity()`
- fn `get_all_activities()`
- fn `get_activities_by_type()`
- fn `get_activities_by_actor()`
- fn `follow()`
- fn `unfollow()`
- fn `get_followers()`
- fn `get_following()`
- fn `like()`
- fn `unlike()`
- fn `get_likes()`
- fn `create_note()`
- fn `create_article()`
- fn `create_image()`
