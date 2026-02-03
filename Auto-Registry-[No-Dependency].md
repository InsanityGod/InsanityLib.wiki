InsanityLib will automatically generate a method for registering stuff to the class registry (this method is called during `AutoSetup`).

Currently the following classes will be automatically registered:
* Item
* CollectibleBehavior
* Block
* BlockBehavior
* BlockEntity
* BlockEntityBehavior
* ITransitionHandler

___Note: Registry name is as following: "modID:ClassName"___