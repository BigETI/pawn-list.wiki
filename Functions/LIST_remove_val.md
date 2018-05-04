# Description
List remove (value)
# Syntax
```PAWN
LIST_remove_val(&List:list, value)
```
# Example
```PAWN
new List:list;
LIST_push_back_val(list, 1);
LIST_push_back_val(list, 1);
LIST_push_back_val(list, 1);
LIST_remove_val(list, 1);
```
