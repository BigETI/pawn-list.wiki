# Description
List count
# Returns
Number of elements
# Syntax
```PAWN
LIST_count(List:list)
```
# Example
```PAWN
new List:list;
LIST_push_back_val(list, 1);
LIST_push_back_val(list, 2);
LIST_push_back_val(list, 3);
printf("Number of elements: %d", LIST_count(list));
```
