# Description
Get first iterator
# Returns
First iterator if available, otherwise [LIST_IT_NULL](LIST_IT_NULL)
# Syntax
```PAWN
ListIt:LIST_iter_begin(List:list, &Pointer:value_ptr)
```
# Example
```PAWN
new List:list, ListIt:it, Pointer:ptr;
LIST_insert_val(list, 1);
LIST_insert_val(list, 2);
LIST_insert_val(list, 3);
it = LIST_iter_begin(list, ptr);
printf("The first value (0x%x) at iterator (0x%x) is: %d", _:ptr, _:it, MEM_get_val(ptr));
```
