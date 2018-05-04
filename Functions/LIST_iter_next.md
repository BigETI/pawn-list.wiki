# Description
Get next iterator
# Returns
Next iterator if available, otherwise [LIST_IT_NULL](LIST_IT_NULL)
# Syntax
```PAWN
ListIt:LIST_iter_next(ListIt:list_iterator, &Pointer:value_ptr)
```
# Example
```PAWN
new List:list, ListIt:it, Pointer:ptr;
LIST_insert_val(list, 1);
LIST_insert_val(list, 2);
LIST_insert_val(list, 3);
for (new Pointer:ptr, Listit:it = LIST_iter_begin(list, ptr); it != LIST_IT_NULL; it = LIST_iter_next(it, ptr))
{
	//
}
```
