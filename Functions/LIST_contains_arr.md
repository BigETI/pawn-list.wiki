# Description
List contains (value[])
# Returns
Number of occurence
# Syntax
```PAWN
LIST_contains_arr(List:list, const value[], value_size = sizeof value)
```
# Example
```PAWN
new List:list, arr1[10] = { 100, ... }, arr2[20] = { 200, ... }, arr3[30] = { 300, ... };
LIST_push_back_arr(list, arr1);
LIST_push_back_arr(list, arr1);
LIST_push_back_arr(list, arr1);
LIST_push_back_arr(list, arr2);
LIST_push_back_arr(list, arr3);
printf("\"arr1\" is contained %d times", LIST_contains_arr(list, arr1));
```
