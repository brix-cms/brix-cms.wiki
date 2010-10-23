Page
----
- is some*thing that can be rendered as HTML
- usually contains HTML markup
- may contain one or more Tiles
- can extend (be decorated by) a Template

Resource
--------
- may be uploaded to/downloaded from the repository
- may be added/removed/changed via WebDAV
- is associated with a MIME type
- Typically, images, PDFs, CSS files, etcetera, would be stored as resources in Brix.

Template
-----------
- is just a special type of Page
- decorates (creates a border around) a Page
- can exted (be decorated by) another Template
- is typically used to create a consistent skin and look-and-feel for a Site

Prototype
--------------
- is a type of Workspace
- is taken from a source Workspace
- can be taken from a subset of nodes of the source Workspace

Site
-----
- is a type of Workspace
- represents an instance of a Site
- may be versioned by taking a Snapshot
- may be restored from a Snapshot
- may be copied into by one or more Prototypes

Snapshot
-------------
- is a type of Workspace
- is taken from a source Workspace
- may be restored to a target Workspace
- encapsulates the entire state of a Workspace at a given point in time
- is immutable (can not be edited)
- is typically used to backup a Workspace

Tile
----
Variables
--------------

Workspace
----------------
- can be one of three types
- Prototype Workspace
- Site Workspace
- Snapshot Workspace