# Description
List push front (value[])
# Returns
Associated iterator if successful, otherwise  [LIST_IT_NULL](LIST_IT_NULL)
# Syntax
```PAWN
ListIt:LIST_push_front_arr(&List:list, const value[], value_size = sizeof value)
```
# Example
```PAWN
new List:list, arr[10] = { 100, ... };
LIST_push_front_arr(list, arr);
```
