Inheritance is actually composition and you can declare that the prototype is using the namespace of that prototype.
```
prot Entity {
   x : int32;
}

prot Camera {
   using entity: Entity;
}

cam : Camera;
// Both are correct
xValue : int32 = cam.entity.x;
xValue = cam.x;
```
Names conflict
```
prot Camera {
   using entity: Entity;
   x : uint32;
}

cam : Camera;
xValue : int32 = cam.entity.x;
xValueCam : uint32 = cam.x;
```