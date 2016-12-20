# Instance object attribute values

Once you have [[retrieved the desired object(s) from the model|the-model-object-in-ifcopenshell]] you can start to inspect its contents, values and relations to other objects. 
## Accessing `ENTITY` attributes

### Access attributes by name
Most IFC `ENTITY` have a number attributes. They are the same as the attributes listed on the in the speicfification of the model, e.g. the [documentation of the `IfcProject` ENTITY definition](http://www.buildingsmart-tech.org/ifc/IFC4/final/html/schema/ifckernel/lexical/ifcproject.htm). Each attribute, __including the inherited attributes__ and can be accesses using a `.` after the instance variable, e.g.
```python
project = model.by_type("IfcProject")
print (project[0].Name)
```
which in our case prints out
```
Hello wall project
```
The `Name` actually is not an attribute specific to the `IfcProject` ENTITY, but since it is a superclass of `IfcRoot`, and thus inherits its attributes (see the schema at the end of [the documentation](http://www.buildingsmart-tech.org/ifc/IFC4/final/html/schema/ifckernel/lexical/ifcproject.htm) it can be accessed just the same.
 
Similarly, all other attributes defined in the schema can be accessed
```python
project = model.by_type("IfcProject")
print (project[0].Name)
print (project[0].GlobalId)
print (project[0].Description)
print (project[0].LongName)
```
yield the output
```
Hello wall project
0YvctVUKr0kugbFTf53O9L
Simple wall with door
None
```
Notice, that `print (project[0].LongName)` resulted in `None`. If we inspect the particular line in the SPFF file by `print (project[0])` we can see that 
```
#1=IfcProject('0YvctVUKr0kugbFTf53O9L',#2,'Hello wall project','Simple wall with door',$,$,$,(#20),#7)
```
The `$` sign signifying an OPTIONAL attribute that has not filled in. 

###Access attributes by index
Sometimes, you cannot lookup all attributes of an entity instance in the schema (or are too lazy to do so). A handy way to 
IfcOpenShell provides a way to access the attributes by their order (in the schema, reflected in the SPFF part 21 file)
If you want to list the names of all attributes that a particular object has you can use this:
```python
project = model.by_type("IfcProject")[0]
for att_idx in range(0,len(project)):
    print(project.attribute_name(att_idx))
```
which will print
```
GlobalId
OwnerHistory
Name
Description
ObjectType
LongName
Phase
RepresentationContexts
UnitsInContext
```
(Note that `len()` gives you the number of attributes of that particular entity without the inverse attributes, just like listed in the specification)




[Link to by_type](#the-by_type-function)  or [btf](#the-by_type-function)