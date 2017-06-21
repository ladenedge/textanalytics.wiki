## Classes

<dl>
<dt><a href="#TextAnalytics">TextAnalytics</a></dt>
<dd><p>Module for the Text Analytics analysis that handles http communication with Text Analytics API</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#multiRequest">multiRequest(endpoint, options, callback)</a></dt>
<dd><p>Helper function to handle asynchronous http requests</p>
</dd>
</dl>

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
| config.apikey | <code>string</code> | Full api key for the Text Analytics API |

<a name="TextAnalytics+analyze"></a>

### textAnalytics.analyze(text, callback)
Communicates with the Text Analytics API and calls the callback function with the results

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
| err | <code>Error</code> | An Error object containing information about a failure, or null if the call succeeded. |
| rsp | <code>Object</code> | An object created from the body of the successful response. |

<a name="multiRequest"></a>

## multiRequest(endpoint, options, callback)
Helper function to handle asynchronous http requests

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| endpoint | <code>string</code> | base url endpoint |
| options | <code>object</code> | specifications for http request |
| callback | <code>function</code> | A response handler to be called when the function completes. |

