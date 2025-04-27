## Attributes
### [AutoRegistry]
Can be applied to assembly for automatic registration to class registry

Properties:
* `Domain` (Required in constructor): The domain you are registering stuff for

Registry name is as following: "domain:classname"

Currently the following classes will be automatically registered:
* Item
* CollectibleBehavior
* Block
* BlockBehavior
* BlockEntity
* BlockEntityBehavior
* TransitionHandler

## Examples
`[assembly: AutoRegistry("insanitylib")]`