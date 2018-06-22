## Create new Features of any type

**As soon as there is a mechanism that is not present in the API, you are up with two options :**

1. Completing your code by adding your own system of classes
2. Completing your code by adding new features according to the API system

This quick tutorial is going to explain how to use the second option.

***
Basically, the four "types" of content present in this API (StandardFeature, SubFeature, PolyvalentFeature and MultiLinkable) are represented in the code by four interfaces with the same names. Let's get started with a simple example. We want to create a StandardFeature which manages the chat. This Feature doesn't work alone, we want to add SubFeatures that add particularities in the manager, as one that can manage banned words.

```java
public class ChatManager implements StandardFeature {

    public Class<? extends StandardFeature> getFeature() {
        return getClass();
    }

    public void addAsFeature() {

    }

}
```
obviously creates our new StandardFeature, the interface `StandardFeature` containing the two overrided methods.

```java
public class OurNewSubFeature implements SubFeature {

    @Override
    public <T extends SubFeature> T link(MultiLinkable optionalAction) {

    }

    public Class <? extends StandardFeature> getLinkedTo() {
        return OurNewStandardFeature.class;
    }

```

Well, we have basically done all we had to. Let's now complete a bit the methods, we firstly want to complete the `addAsFeature()` method.

```java
public class OurNewStandardFeature implements StandardFeature {

    private MiniGameCore source;

    public OurNewStandardFeature(MiniGameCore source) {
        this.source = source;
    }

    public Class<? extends StandardFeature> getFeature() {
        return getClass();
    }

    public void addAsFeature() {
        core.getFeatures().add(this);
    }

}
```
Now, we would like to complete the `link` method. Let's list what we would like to do : 

* We want to set the parent of the subfeature