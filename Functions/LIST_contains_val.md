# Description
List contains (value)
# Returns
Number of occurence
# Syntax
```PAWN
LIST_contains_val(List:list, value)
```
# Example
```PAWN
new List:list;
LIST_push_back_val(list, 1);
LIST_push_back_val(list, 1);
LIST_push_back_val(list, 1);
LIST_push_back_val(list, 2);
LIST_push_back_val(list, 3);
printf("Value 1 is contained %d times", LIST_contains_val(list, 1));
```
