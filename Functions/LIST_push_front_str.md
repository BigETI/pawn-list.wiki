# Description
List push front (value[] as string)
# Returns
Associated iterator if successful, otherwise [LIST_IT_NULL](LIST_IT_NULL)
# Syntax
```PAWN
ListIt:LIST_push_front_str(&List:list, const value[])
```
#### Example
```PAWN
new List:list;
LIST_push_front_str(list, "This is a test");
```
