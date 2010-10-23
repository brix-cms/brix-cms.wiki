Linking from a Tile to another page
------------------------------------
There are two types of targets that a tile may want to link to:

- A Wicket Page subclass can be linked to just as it would be in a regular Wicket application.
- Another Brix page may be similarly linked to via a BrixNode? reference.
To link to another Brix page:
```java
BrixNode brixNode = (BrixNode) tileNode.getObject().getNode("/path/to/node");
BrixNodeModel brixNodeModel = new BrixNodeModel(brixNode);
add(new PageParametersCarryingLink("markupId", brixNodeModel));
```
The first line is shown for clarity, but it is a bad pattern. Your tile is now dependent on the layout of a specific workspace instead of being portable across workspaces.

Regardless of how one recovers a BrixNode? reference, it must be wrapped with a BrixNodeModel? before using it to create a PageParametersCarryingLink?.

When a URL needs to be rendered for a browser, PageParametersCarryingLink? traverses over the children of the provided BrixNode?, looking for nodes that implement PageParametersAware? and recovering appropriate parameters required to recreate the current page state. This allows a page with an arbitrary collection of user-specified Tiles to be recreated by a dynamically generated URL.

Redirect from a Form on a Tile
-------------------------------
```java
getRequestCycle().setRequestTarget(new RedirectRequestTarget("/path/to/page"));
```
Instead of RedirectRequestTarget?, you can use a ReferenceRequestTarget?. Need to document how to do that.

Page Parameters from Within Construcor
----------------------------------------
PageParametersAware.initializeFromPageParameters() clearly must be called after your constructor. But what if your constructor (which is responsible for creating the object hierarchy of the panel) needs to change visibility of components based on parameters to the page?
```java
        BrixPageParameters params = BrixPageParameters.getCurrent();
        String type = params.getQueryParam("type").toString("defaultVal);
```
This will give you the access you need.