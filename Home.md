# Road Map

**v0.1** Current (published and tested)

**v0.1.1** Debug proper operating with OpenedProfile (both service and client sides)

**v0.2** Sustainable link by efficient connection restore (read a tail of message queue after the moment connection was lost)

**v0.3** Clean internal APIs

**v0.4** Action routing (both direction)

**v0.5** Access control extension points

**v0.6** Component of Comet-Service for direct load from SQL databases

# TODO

* Unify comet channel interface
* Write ReadMe's install section
* Replace Joints.defineClass with generic prototype-based classes
* Define base JS class with "constructor: function(options) { if (options) { _.extend(this, options); this.init(); } }"