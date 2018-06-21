If you understand what StandardFearue, SubFeature, PolyvalentFeature and MultiLinkableFeature are, you basically understand how MiniGameAPI works.

***
Here is an explanation of what they are : 

**StandardFeature**

A StandardFeature is a content that you instantiate then add as a feature in the MiniGameCore instance.

It can contains SubFeatures, their utility will be explained below

**SubFeature**

A SubFeature cannot be added as a feature in the core, obviously because it is not a StandardFeature. It only adds precise content in the define Feature. The method `link(MultiLinkableFeature optional)` **must** be called to add the SubFeature into the StandardFeature. 

In this case (A SubFeature added in a StandardFeature), the parameter in the `link` method will always be set to null.
