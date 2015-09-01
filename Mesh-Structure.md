* **MeshFile** - contains 1 or more **Mesh**es
  * **Mesh** - contains a list of vertices for the whole mesh and 1 or more **ObjectGroup**s
    * **ObjectGroup** - contains a list of indices that make up the object/group/element and 1 or more **MaterialGroup**s.
       * **MaterialGroup** - contains offset and count into the owning **ObjectGroup** indices and the material to use.