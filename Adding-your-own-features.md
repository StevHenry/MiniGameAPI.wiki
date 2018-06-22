## Create new Features of any type

**As soon as there is a mechanism that is not present in the API, you are up with two options :**

1. Completing your code by adding your own system of classes
2. Completing your code by adding new features according to the API system

This quick tutorial is going to explain how to use the second option.

***
Basically, the four "types" of content present in this API (StandardFeature, SubFeature, PolyvalentFeature and MultiLinkable) are represented in the code by four interfaces with the same names. According with this information, 
the following code

```java
public class OurNewFeature implements StandardFeature {

}```

obviously creates a new StandardFeature, the interface `StandardFeature` being empty.