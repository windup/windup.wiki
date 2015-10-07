.DRAFT

The `TypeInterestFactory` first checks the presence of a type in a class.  
This creates `TypeLocationReference` vertices.  
When querying for certain types, the DB is queried for these vertices.  

`ReferenceResolvingVisitor` scans one class and finds the constructs.

`ASTProcessor` - ?