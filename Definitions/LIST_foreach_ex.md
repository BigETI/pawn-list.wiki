# Description
Method to traverse through a list
# Syntax
```PAWN
LIST_foreach_ex(Pointer:value, ListIt:iterator : List:list)
```
# Example
```PAWN
new List:list;
LIST_push_back_val(list, 1);
LIST_push_back_val(list, 2);
LIST_push_back_val(list, 3);
LIST_foreach(v, it : list)
{
	printf("0x%x, 0x%x, %d, \"%d\"", _:v, _:it, MEM_get_size(v), MEM_get_val(v, _));
}
```
or
```PAWN
new List:list, arr1[10] = { 100, ... }, arr2[20] = { 200, ... }, arr3[30] = { 300, ... }, value[30], m_v_sz, v_sz;
LIST_push_back_arr(list, arr1);
LIST_push_back_arr(list, arr2);
LIST_push_back_arr(list, arr3);
LIST_foreach_ex(v, it : list)
{
	v_sz = MEM_get_size(v);
	m_v_sz = ((v_sz < sizeof value) ? v_sz : sizeof value);
	MEM_UM_zero(UnmanagedPointer:MEM_UM_get_addr(value[0]), sizeof value);
	MEM_get_arr(v, _, value, m_v_sz);
	printf("0x%x, 0x%x, %d", _:v, _:it, v_sz);
	print("\tValue:");
	for (new i = 0; i < m_v_sz; i++)
	{
		printf("\t\t0x%x", value[i]);
	}
}
```
or
```PAWN
new List:list, value[16], m_v_sz, v_sz;
LIST_push_back_str(list, "This is a test");
LIST_push_back_str(list, "foo");
LIST_push_back_str(list, "bar");
LIST_foreach_ex(v, it : list)
{
	v_sz = MEM_get_size(v);
	m_v_sz = ((v_sz < sizeof value) ? v_sz : sizeof value);
	MEM_UM_zero(UnmanagedPointer:MEM_UM_get_addr(value[0]), sizeof value);
	MEM_get_arr(v, _, value, m_v_sz);
	printf("0x%x, 0x%x, %d, \"%s\"", _:v, _:it, v_sz, value);
}
```
