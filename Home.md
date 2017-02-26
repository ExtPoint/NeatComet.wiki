# External resources

Diagrams are here: https://drive.google.com/file/d/0B4bQydeUYy1_YmVYVXdBWWo0OWM/view?usp=sharing

# Road Map

**v0.1** First publication of NeatComet (tested and working)

**v0.1.1** _Done._ Debug in another production project (clinic automation)

**v0.1.2** _Partially in develop branch._ Need unit-tests

**v0.2** _Done._ Debug proper operating with OpenedProfile (both router and client sides)

**v0.2.1** _Done._ Clean internal APIs

**v0.2.2** _Done._ Allow to filter model's attributes in binding.

**v0.2.3** _Done._ Debug longer relations.

**v0.2.5** _Done._ Implement pagination support

**v0.3** Need extremely simple boilerplate to use NeatComet first time.

**v0.4** Access control extension points

**v0.5** Sustainable link by efficient connection restore (read a tail of message queue after the moment connection was lost)

**v1.0** Split packages for nodejs, PHP, client minified, browserify and adapters

**v1.1** Action routing (both direction)

**v1.2** Component of Comet-Router for direct load from SQL databases

# TODO important

* _Complete?_ **Subscribe on channel before data load, update subscription during load of master keys**
* _Complete?_ **Need an ability to list several sources in match rule, as match: { x: {'param', 'a.xId', 'b.xId'} }, and also merge matchConst with those arrays**
* _Complete @ v0.2.5_ Need an ability to close opened profiles

# TODO quite suggested

* Write ReadMe's install section
*  _Complete (attributes binding parameter does)_ Add support for dynamic attributes in server-side model adapters

# TODO prettify

* Unify comet channel interface
* _Done._ Replace Joints.defineClass with generic prototype-based classes
* _Done._ Define base JS class with "constructor: function(options) { if (options) { _.extend(this, options); this.init(); } }"
