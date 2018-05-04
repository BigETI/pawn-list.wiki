# Description
List remove (value[] as string)
# Syntax
```PAWN
LIST_remove_str(&List:list, const value[])
```
# Example
```PAWN
new List:list;
LIST_push_back_str(list, "This is a test");
LIST_push_back_str(list, "This is a test");
LIST_push_back_str(list, "This is a test");
LIST_remove_str(list, "This is a test");
```
