# Overview
If you need an easy way to create `Message`, `RootMessagFilter`, `TreeTable` or convert `Message` to `dict`, you can use special functions from **th2-common-utils**.

The table below describes how the structures you described will be converted to th2-grpc-common classes, using `dict_to_message()` function (see the examples below).

|Type of your Python object     |th2-grpc-common class              |
|-------------------------------|-----------------------------------|
|`str`, `int`, `float`          |`Value(simple_value=str(...))`     |
|`list`                         |`Value(list_value=ListValue(...)`  |
|nested `dict`                  |`Value(message_value=Message(...))`|
|`dict`                         |`Message(...)`                     |

The table below describes how the structures you described will be converted to th2-grpc-common classes, using `dict_to_root_message_filter()` function (see the examples below).

|Type of your Python object     |th2-grpc-common class                                    |
|-------------------------------|---------------------------------------------------------|
|`str`, `int`, `float`*         |`ValueFilter(simple_filter=str(...))`                    |
|`str`, `int`, `float`*         |`MetadataFilter.SimpleFilter(value=str(...))`            |
|`list[str, int, float]`*       |`ValueFilter(simple_list=SimpleList(...)`                |
|`list[dict]`*                  |`ValueFilter(list_filter=ListValueFilter(...)`           |
|`list[str, int, float]`*       |`MetadataFilter.SimpleFilter(simple_list=SimpleList(...)`|
|nested `dict`                  |`MessageFilter(...)` or `ValueFilter(...)`               |
|`dict`                         |`RootMessageFilter(...)`                                 |

\* The same types of your Python objects may be converted in a different ways, depends on whether you describing `MessageFilter` or `MetadataFilter`.

# Import

To use converters in your Python script import them directly from **th2-common-utils**:
```python
from th2-common-utils import message_to_dict, dict_to_message # ...
``` 


# 1. Convert Python dict into `Message`
 To convert your dict into a message you can call the `dict_to_message()` function with the following arguments:
   * `fields` - required - *dict* that describes the structure of your message. It can contains *list* or *dict* values.
   * `message_type` - optional - *str*
   * `session_alias` - optional - *str*

   For example:
   ``` python
   inner_message = {'InnerMessageField': [
                        {'Field1': '1',
                         'Field2': '2',},
                        {'Field1': '1',
                         'Field2': '2'}]}
   
   my_message_fields = {'Field1': '1',
                        'Field2': '2',
                        'Field3': '3',
                        'Field4': '4',
                        'InnerMessage': inner_message} # all inner dict values will be converted to Value.message_value type

   my_message = dict_to_message(message_type='SomeType',
                                session_alias='SomeSessionAlias',
                                fields=my_message_fields) # my_message is Message class instance now
   ```

# 2. Convert `Message` into Python dict
 To convert your message into Python dict you can call the `message_to_dict()` function with the message as an argument. 
> **Note**: you will lose all metadata of the Message.

   For example:
   ``` python
   some_message = Message(fields={'field1': Value(simple_value='A'),
                                  'field2': Value(simple_value='1')})

   some_message_dict = dict_to_message(some_message) 
   # some_message_dict = {'field1': 'A',
   #                      'field2': '1'}
   ```
 
# 3. Convert a dictionary into a `RootMessageFilter`
 To create your filter you just should call the `dict_to_root_message_filter()` function with the following arguments:
   * `message_type` - optional - *str*
   * `message_filter` - optional - *dict* or *MessageFilter*
   * `metadata_filter` - optional - *dict* or *MetadataFilter*
   * `ignore_fields` - optional - *list[str]*
   * `check_repeating_group_order` - optional - *bool*
   * `time_precision` - optional - *Duration*
   * `decimal_precision` - optional - *str*

   For example:
   ``` python
   my_message_filter = {
      'FILTER_1': {
         'operation': FilterOperation.LESS,
         'key': True,
         'value': [
            {
               'value': {
                  'inner_filter1': '1',
                  'inner_filter2': '2'
               }
            }
            {
               'operation': FilterOperation.NOT_EQUAL,      # when describing ValueFilter 'operation' and 'key' felds are optional
               'key': False,
               'value': {                                   # 'value' field is required and compliant with 'oneof' field of ValueFilter
                  'inner_filter3': '3',
                  'inner_filter4': '4'
               }
            }
            {
               'operation': FilterOperation.EQUAL,
               'key': False,
               'value': ['a', 'b', 'c']
            }
            {
               'value': None
            }
         ]

   my_metadata_filter = {
      'md_filter1': {
          'value': '1'
      },
      'md_filter2': {
          'value': '2'
      },
      'md_filter3': {
          'operation': FilterOperation.EQUAL,
          'key': True,
          'value': '3'
      },
      'md_filter4': {
          'operation': FilterOperation.NOT_EQUAL,
          'key': False,
          'value': '4'
      },
   }

   my_root_message_filter = dict_to_root_message_filter(message_type='SomeType',
                                                        message_filter=my_message_filter,
                                                        metadata_filter=my_metadata_filter) # my_root_message_filter is RootMessageFilter class instance now
   ```

# 4. Convert a dictionary (or `Message`) into a `TreeTable`
To create a tree table view of your dict (or message) you can call the `message_to_table()` function with your dict (or message) as an argument.
 
For example:
   ``` python
   some_message = Message(fields={'field1': Value(simple_value='A'),
                                  'field2': Value(simple_value='1')})

   table = message_to_table(some_message)

   # if you want your message looks like a beautiful table in GUI
   event.body = bytes(table)
   ```