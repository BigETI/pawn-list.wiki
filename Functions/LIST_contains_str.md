# Description
List contains (value[] as string)
# Returns
Number of occurence
# Syntax
```PAWN
LIST_contains_str(List:list, const value[])
```
# Example
```PAWN
new List:list;
LIST_push_back_str(list, "This is a test");
LIST_push_back_str(list, "This is a test");
LIST_push_back_str(list, "This is a test");
LIST_push_back_str(list, "Foo");
LIST_push_back_str(list, "Bar");
printf("\"This is a test\" is contained %d times", LIST_contains_str(list, "This is a test"));
```
