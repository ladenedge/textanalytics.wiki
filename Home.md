<a name="TextAnalytics"></a>

## TextAnalytics
Module for the Text Analytics analysis that handles http communication with Text Analytics API

**Kind**: global class  

* [TextAnalytics](#TextAnalytics)
    * [new TextAnalytics(config)](#new_TextAnalytics_new)
    * _instance_
        * [.analyze(text, callback)](#TextAnalytics+analyze)
    * _inner_
        * [~callback](#TextAnalytics..callback) : <code>function</code>

<a name="new_TextAnalytics_new"></a>

### new TextAnalytics(config)
Constructs a TextAnalytics client


| Param | Type | Description |
| --- | --- | --- |
| config | <code>Object</code> | Configuration for the module |
| config.endpoint | <code>string</code> | Full endpoint for the Text Analytics API |
| config.apikey | <code>string</code> | Full api key for the Text Analytics API |

<a name="TextAnalytics+analyze"></a>

### textAnalytics.analyze(text, callback)
**Kind**: instance method of [<code>TextAnalytics</code>](#TextAnalytics)  

| Param | Type | Description |
| --- | --- | --- |
| text | <code>string</code> | Message that is sent to the Text Analytics API |
| callback | <code>function</code> | A response handler to be called when the function completes. |

<a name="TextAnalytics..callback"></a>

### TextAnalytics~callback : <code>function</code>
A callback to handle both successful and failed requests.

**Kind**: inner typedef of [<code>TextAnalytics</code>](#TextAnalytics)  

| Param | Type | Description |
| --- | --- | --- |
| error | <code>Error</code> | An Error object containing information about a failure, or null if the call succeeded. |
| resp | <code>Object</code> | An object created from the body of the successful response. |

