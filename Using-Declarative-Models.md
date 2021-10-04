# Dippy.core Declarative Models
To help make everything work in a consistent manner and avoid simple bugs Dippy.core relies on a declarative model system.
To create a model all that’s necessary is to create a class that inherits from `dippy.core.model.Model` and provides a series of annotated class attributes. The model class will read those attributes and create a series of fields that will read from a state dictionary. The attributes can have additional field settings applied by assigning an instance of `dippy.core.model.Field`.
**Example**
```python
from dippy.core.model import Model, Field

class ExampleModel(Model):
	id: int
	name: str = Field(assignable=True)
```
## Model Usage
Models must inherit from `dippy.core.model.Model`. They must also have a series of annotated attributes, they should either be unassigned (`id: int` not `id: int = 0`) or should be assigned to an instance of `dippy.core.model.Field` (`id: int = Field(index=True)`).

Model subclasses can define a cache type that they should belong two by passing a keyword arg to the class bases.
```python
class Channel(Model, cache_type="channel"):
```
Cacheable models also need to have at least one attribute assigned a field with index set to `True`. The index fields will be used as the cache index when fetching from, storing in, and updating the cache.
```python
class Channel(Model, cache_type="channel"):
	id: Snowflake = Field(index=True)
```
It won’t be necessary for the most part to set a cache type. This will be reserved for special cases. Setting an index field is probably a good idea in general just for future convenience.
## Field Usage
The `dippy.core.model.Field` class provides various options for managing how a model’s fields behave.
- `index: bool` default `False`
The index is used to flag the field as a caching index.
- `default: Any` defaults to `NOTSET`
Gives the field a default value. If the field isn’t set in the model’s state the default value will be used in its place.
- `key_name: str` default is the attribute name
This is the name that should be used to lookup the value from the state object. This needs to match the name for the field in the Discord API docs.
- `assignable: bool` default `False`
Determines if the field will be settable. If this is set to `False` it will not be possible to update the value in the model’s state dictionary.
- `converters: list[(Any) -> Any]` defaults to an empty list
This is a list of functions that take the field’s value and return a converted value to be used instead. If a converter function finds the value to be invalid it should return the value that was passed in.
- `validators: list[(Any) -> bool]` defaults to an empty list
This is a list of functions that take the field’s value and returns `True` if it’s a valid value and `False` if it is not. The value will be passed through all converters before being passed to the validator.
By default, each field will add a converter and validator based on the field’s annotations.
## Creating A Model Instance
Each model uses a state dictionary so when instantiating a model it is necessary to pass in a dictionary of field values.
```python
channel = Channel({"id": 0, "name": "Example", ...})
```
This will not have access to a cache so some features of models will be broken.
## Example
*From `dippy.core.api.models.channels`*
```python
from __future__ import annotations
from dippy.core.datetime_helpers import datetime
from dippy.core.enums.channels import ChannelType, PrivacyLevel, VideoQualityMode
from dippy.core.model.models import Model
from dippy.core.model.fields import Field
from dippy.core.snowflake import Snowflake
from typing import Optional
import dippy.core.api.models.applications as _applications
import dippy.core.api.models.guilds as _guilds
import dippy.core.api.models.messages as _messages
import dippy.core.api.models.permissions as _permissions
import dippy.core.api.models.users as _users


class ThreadMetadata(Model):
    archived: bool
    auto_archive_duration: int
    archive_timestamp: datetime
    locked: bool
    invitable: Optional[bool]


class ThreadMember(Model):
    thread: Optional[Channel] = Field(key_name="id", index=True)  # Thread ID
    user: Optional[_users.User] = Field(key_name="user_id")
    join_timestamp: datetime
    flags: int


class Channel(Model, cache_type="channel"):
    id: Snowflake = Field(index=True)
    type: ChannelType
    guild: Optional[_guilds.Guild] = Field(key_name="guild_id")
    position: Optional[int]
    permission_overwrites: Optional[list[_permissions.PermissionOverwrite]]
    name: Optional[str]
    topic: Optional[str]
    nsfw: bool
    last_message: Optional[_messages.Message] = Field(key_name="last_message_id")
    bitrate: Optional[int]
    user_limit: Optional[int]
    rate_limit_per_user: Optional[int]
    recipients: Optional[list[_users.User]]
    icon: Optional[str]
    owner: Optional[_users.User] = Field(key_name="owner_id")
    application: Optional[_applications.Application] = Field(key_name="application_id")
    parent: Optional[Channel] = Field(key_name="parent_id")
    last_pin_timestamp: Optional[datetime]
    rtc_region: Optional[str]
    video_quality_mode: Optional[VideoQualityMode]
    message_count: Optional[int]
    member_count: Optional[int]
    thread_metadata: Optional[ThreadMetadata]
    member: Optional[ThreadMember]
    default_auto_archive_duration: Optional[int]
    permissions: Optional[str]


class Stage(Model, cach_type="channel"):
    id: Snowflake = Field(index=True)
    guild: _guilds.Guild = Field(key_name="guild_id")
    channel: Channel = Field(key_name="channel_id")
    topic: str
    privacy_level: PrivacyLevel
    discoverable_disabled: bool
```