# Data types and commands

- [Placeholder](#placeholder)
- [Condition](#condition) / IF command
- [List](#list) / EACH command
- [Map](#map)
- [Size](#size)

## Placeholder

Use a placeholder to replace it with a String value.

Java data type: String

template72 data type: IDataValue, DataValue

### How to create with classes Template or DataMap

put(name, stringValue)

This method returns this, so you can use a fluent style. 

### Syntax in template

`"{{" + name + "}}"`

name := 'a' to 'z', 'A' to 'Z', '0' to '9', '_'

A MissingContentException is thrown if there's no String value for a placeholder.

## Condition

Used for controlling what to output and what not.

Java data type: boolean

template72 data type: IDataCondition, DataCondition

### How to create with classes Template or DataMap

put(name, booleanValue)

This method returns this, so you can use a fluent style.
A MissingContentException is thrown if there's no boolean value for a placeholder.

### Syntax in template

`"{{if" + SPACE + name + "}}"`

SPACE := 1 ' '

The syntax is very strict. There must be one and only one space. All commands are case-sensitive.

`"{{else" + SPACE + "if" + SPACE + name + "}}"`

ELSE-IF can occur many times.

`"{{else}}"`

ELSE must be used according to Java.

`"{{/if}}"`

END-IF must end the total IF block.

### Use with list

`"{{if" + SPACE + listvar + "}}"`

is true if _listvar_ is not empty. _Since v1.1.0._

### Use with String

`"{{if" + SPACE + field + "}}"`

is true if _field_ is not empty. _Since v1.1.0._

## List

Use a list to output many items.

Java data type: Collection

template72 data type: IDataList, DataList

### How to create with classes Template or DataMap

list(name)

This methods returns a new DataList. Use DataList.add() to add items to the list.

### Syntax in template

`"{{each" + SPACE + mapvar + SPACE + "in" + SPACE + listvar + "}}"`

mapvar := the loop var of type IDataMap

listvar := the list var of type IDataList

`"{{/each}}"`

END-EACH must end the EACH block.

## Map

A map contains name/IDataItem pairs. A map represents a Java Object or a Java Map.

IDataItem := IDataValue | IDataCondition | IDataList | IDataMap

Java data type: Object, Map

template72 data type: IDataMap, DataMap

### How to create with classes Template or DataMap

map(name) or createObject(name)

These methods return a new DataMap.

putAll(Map<String, String>)

This method returns this, so you can use a fluent style. 

### Syntax in template

`"{{" + objectname + "." + fieldname + "}}"`

Use this syntax to output a field value with the given _fieldname_ of map _objectname_.

### Advanced topic: Provide data just in time

Usually you add your data to a DataMap. But overriding the DataMap class it could also deliver data just in time, e.g. for resource bundles. Create a prefix for those variables and then add a special handling. See test case test_lazy().

## Size

`"{{size" + SPACE + fieldname + "}}"`

Use this syntax to output the size of a collection or map. This is since v1.1.0 a shortcut for:

```
DataMap model = ...
DataList list2 = model.list("list2");
model.put("n", "" + list2.size()); // or better: model.putSize("n", list2);
// in template: {{n}}
```

Now it's like this:

```
DataMap model = ...
DataList list2 = model.list("list2");
// in template: {{size list2}}
```