# External resources

Diagrams are here: https://drive.google.com/file/d/0B4bQydeUYy1_YmVYVXdBWWo0OWM/view?usp=sharing

# Road Map

**v0.1** Current (published and tested)

**v0.1.1** Done in develop branch. Debug in another production project (clinic automation)

**v0.1.2** Partially in develop branch. Need unit-tests

**v0.1.x** Done, yet not published, in develop branch. Debug proper operating with OpenedProfile (both router and client sides)

**v0.2** Sustainable link by efficient connection restore (read a tail of message queue after the moment connection was lost)

**v0.3** Clean internal APIs

**v0.4** Action routing (both direction)

**v0.5** Access control extension points

**v0.6** Component of Comet-Router for direct load from SQL databases

# TODO important

* **Subscribe on channel before data load, update subscription during load of master keys**
* **Need an ability to list several sources in match rule, as match: { x: {'param', 'a.xId', 'b.xId'} }, and also merge matchConst with those arrays**

# TODO quite suggested

* Write ReadMe's install section
* Add support for dynamic attributes in server-side model adapters

# TODO prettify

* Unify comet channel interface
* Replace Joints.defineClass with generic prototype-based classes
* Define base JS class with "constructor: function(options) { if (options) { _.extend(this, options); this.init(); } }"