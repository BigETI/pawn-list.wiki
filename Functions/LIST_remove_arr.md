# Description
List remove (value[])
# Syntax
```PAWN
LIST_remove_arr(&List:list, const value[], value_size = sizeof value)
```
# Example
```PAWN
new List:list, arr[10] = { 100, ... };
LIST_push_back_arr(list, arr);
LIST_push_back_arr(list, arr);
LIST_push_back_arr(list, arr);
LIST_remove_arr(list, arr);
```
