# Overview
If you need an easy way to create `Message`, `RootMessagFilter`, `TypedMessage`, `TreeTable` or `dict`, you can use special functions from **th2-common-utils**.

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
|`list`*                        |`ValueFilter(list_filter=ListValueFilter(...)`           |
|`list`*                        |`MetadataFilter.SimpleFilter(simple_list=SimpleList(...)`|
|nested `dict`                  |`ValueFilter(message_filter=MessageFilter(...))`         |
|`dict`                         |`RootMessageFilter(...)`                                 |

\* The same types of your Python objects may be converted in a different ways, see the examples below, to find it out.

# Requirements
Converters are available in **th2-common-utils** package. To install the package run:
```
pip install th2-common-utils
``` 
To use converters in your python script import them like this:
```python
from th2-common-utils import message_to_dict, dict_to_message # ...
``` 


# 1. Convert a dictionary into a `Message`
 To convert your dict into a message you just should call the `dict_to_message()` function with the following arguments:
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
                                session_alias='SomeAlias',
                                fields=my_message_fields) # my_message is Message class instance now
   ```

# 2. Convert a `Message` into adictionary
 To convert your message into a dict you just should call the `message_to_dict()` function with the message as an argument. 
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
   * `ignore_fields` - optional - *list* with *str* inside
   * `check_repeating_group_order` - optional - *bool*
   * `time_precision` - optional - *Duration*
   * `decimal_precision` - optional - *str*

   For example:
   ``` python
   my_message_filter = {'FILTERS': [{'msg_filter1': '1',
                                     'msg_filter2': '2',
                                     'msg_filter3': '3',
                                     'msg_filter4': '4'},

                                    {'msg_filter5': '5',
                                     'msg_filter6': '6',
                                     'msg_filter7': '7',
                                     'msg_filter8': '8'}]}

   my_metadata_filter = {'md_filter1': '1',
                         'md_filter2': '2',
                         'md_filter3': '3',
                         'md_filter4': '4'}

   my_root_message_filter = dict_to_root_message_filter(message_type='SomeType',
                                                        message_filter=my_message_filter,
                                                        metadata_filter=my_metadata_filter) # my_root_message_filter is RootMessageFilter class instance now
   ```

# 4. Convert a `Message` into a `TypedMessage`
 To convert your message into a typed message you just should call the `message_to_typed_message()` function with the following arguments:
   * `message` - required - *Message*
   * `message_type` - required - *Class object*, described in your gRPC API.
> **Note**: you will lose all metadata of the Message.
   For example:
   ``` python
   from th2_grpc_act_template.act_template_typed_pb2 import ExecutionReport
   
   non_typed_execution_report = Message(fields={"AccountType": Value(simple_value="1"),
                                                "ClOrdID": Value(simple_value="6426393",
                                                "CumQty": Value(simple_value="0")})

   typed_execution_report = message_to_typed_message(message=non_typed_execution_report,
                                                     message_type=ExecutionReport) # typed_execution_report is ExecutionReport class instance now
   ```

# 5. Convert a dictionary (or `Message`) into a `TreeTable`
To create a tree table view of your dict (or message) you just should call the `message_to_table()` function with your dict (or message) as an argument.
 
For example:
   ``` python
   some_message = Message(fields={'field1': Value(simple_value='A'),
                                  'field2': Value(simple_value='1')})

   table = message_to_table(some_message)

   # if you want to pass the table in Event.body:
   event.body = bytes(table) 
   # now your message in the GUI will look like a beautiful table
   ```