# Description
List push front (value)
# Returns
Associated iterator if successful, otherwise [LIST_IT_NULL](LIST_IT_NULL)
# Syntax
```PAWN
ListIt:LIST_push_front_val(&List:list, value)
```
# Example
```PAWN
new List:list;
LIST_push_front_val(list, 1);
```
