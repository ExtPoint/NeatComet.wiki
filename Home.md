# Road Map

**v0.1** Current (published and tested)

**v0.1.1** Debug in another production project (clinic automation)

**v0.1.2** Need unit-tests

**v0.1.x** Debug proper operating with OpenedProfile (both router and client sides)

**v0.2** Sustainable link by efficient connection restore (read a tail of message queue after the moment connection was lost)

**v0.3** Clean internal APIs

**v0.4** Action routing (both direction)

**v0.5** Access control extension points

**v0.6** Component of Comet-Router for direct load from SQL databases

# TODO

* Unify comet channel interface
* Subscribe on channel before data load, update subscription during load of master keys
* Write ReadMe's install section
* Replace Joints.defineClass with generic prototype-based classes
* Define base JS class with "constructor: function(options) { if (options) { _.extend(this, options); this.init(); } }"