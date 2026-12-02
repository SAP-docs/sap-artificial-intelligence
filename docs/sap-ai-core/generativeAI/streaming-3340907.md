<!-- loio33409072eac14f0d96b23e21a0d85bff -->

# Streaming

Streaming is optional. Where models support streaming, output is generated in chunks, and passed through the modules in the orchestration workflow. This is useful for applications such as chatbots, where interactions with the model happen in real time.

> ### Caution:  
> Streaming can increase the number of calls, increasing consumption and associated costs. For example, if a text of 500 characters generates 5 chunks of 100 characters each, the content filtering module receives 5 calls instead of one.
> 
> Streaming can decrease the accuracy of filtering and unmasking, because smaller chunks contain less context. Bench marking and testing with actual use case data is recommended to ensure output quality in relation to chunk size.
> 
> For more information, see [Metering and Pricing for Generative AI](https://help.sap.com/viewer/2d6c5984063c40a59eda62f4a9135bee/CLOUD/en-US/41e8d85586f64e7184f388f8d58624a8.html "The use of generative AI in SAP AI Core is measured using tokens, which are converted into capacity units based on input and output volume. Billing is calculated according to these capacity units and varies by model type and usage pattern.") :arrow_upper_right: and [SAP Note 3505347](https://me.sap.com/notes/3505347).



<a name="loio33409072eac14f0d96b23e21a0d85bff__section_pzr_3pn_xcc"/>

## Activate Streaming

Streaming is set to `false` by default, and is part of the `orchestration_config`. To activate streaming, set `stream` to `true`. For example:



### V1 Example code

> ### Sample Code:  
> ```
> {
>   "orchestration_config": {
> 	"stream": true,
> 	"module_configurations": {
>         ...
>      },
>      "input_params": {
>         ...
>      }
>   }
> }
> ```



### V2 Example code

> ### Sample Code:  
> ```
> {
>     "config": {
>         "stream": {
>             "enabled": true
>         },
>         "modules": {
>             ...
>         }
>     },
>     "placeholder_values": {
>         "input": "sample input param"
>     }
> }
> ```

You can configure streaming behavior in the following ways:

-   Chunk Size
-   Delimiters
-   Token Usage



## Configure Streaming Using Chunk Size

The `chunk_size` parameter defines the minimum number of characters contained in a single chunk, and takes an integer value.

This means that if a model produces chunks that are larger than the configured `chunk_size`, the Orchestration Service will emit these chunks as is, instead of splitting them into multiple chunks.

This minimizes latency and maximizes the context provided to subsequent tasks like content filtering.

The default value for `chunk_size` is 100.

You can configure the `chunk_size` using the `stream_options` parameter in the `orchestration_config`:

The following example shows a streaming configuration with chunk size of 200 characters.



### V1 Example code

> ### Sample Code:  
> ```
> {
>    "orchestration_config": {
>       "stream": true,
>       "stream_options": {
>          "chunk_size": 200
>       },
>       "module_configurations": {
>          ...
>          "filtering_module_config": {
>             "output": {
>                "filters": [
>                   ...
>                ],
>                "stream_options": {
>                   "overlap": 10
>                }
>             }
>          }
>          ...
>      },
>      "input_params": {
>         ...
>      }
>   }
> }
> ```



### V2 Example code

> ### Sample Code:  
> ```
> {
>     "config": {
>         "stream": {
>             "enabled": true,
>             "chunk_size": 200
>         },
>         "modules": {
>           ...
>             "filtering": {
>                 "output": {
>                     "filters": [
>                         ...
>                     ],
>                     "stream_options": {
>                         "overlap": 10
>                     }
>                 }
>             }
>         },
>           ...
>         },
>         "placeholder_values": {
>             "input": "sample input"
>         }
>     }
> }
> ```



## Configure Streaming Using Delimiters

Delimiters can be specified alternatively to, or in addition to chunk size. Streaming configured with the `delimiters` parameter respects the `chunk_size` parameter, but determines the end of a chunk based on the next delimiter in the list, instead of chunk size alone. This means that chunks can be determined in a more meaningful way, for example, to include whole sentences, which may improve output translation, filtering and unmasking results.

You can configure the delimiters using the `stream_options` parameter in the `orchestration_config`:

The following example shows a streaming configuration with delimiters set to common English language sentence endings.



### V1 Example code

> ### Sample Code:  
> ```
> {
>   "orchestration_config": {
>     "stream": true,
>     "stream_options": {
>       "delimiters": [".", "!", "?"]
>     },
>     "module_configurations": {
>       ...
>     },
>     "input_params": {
>       ...
>     }
>   }
> }
> ```



### V2 Example code

> ### Sample Code:  
> ```
> {
>    "config": {
>      "stream": {
>        "enabled": true,
>        "delimiters": [".", "!", "?"]
>      },
>      "modules": {
>        ...
>      }
>    },
>    "placeholder_values": {
>      "input": "sample input"
>    }
>  }
> ```



## Include Token Usage in the Streaming Response

By default, streaming responses include token usage information. The `usage` field, which contains the token counts for the request, is added to the streaming response.

You control this behavior with the `include_usage` parameter, which is set within the `stream_options` of the model parameters \(`model_params` in V1, and `model.params` in V2\).

The `include_usage` parameter takes a boolean value, and the default is `true`. To omit token usage information from the streaming response, set `include_usage` to `false`.



### V1 Example code

> ### Sample Code:  
> ```
> {
>    "orchestration_config": {
>      "stream": true,
>      "module_configurations": {
>        "llm_module_config": {
>          "model_name": "gpt-4o",
>          "model_params": {
>            "stream_options": {
>              "include_usage": false
>            }
>          }
>        },
>        ...
>      },
>      "input_params": {
>        ...
>      }
>    }
>  }
> ```



### V2 Example code

> ### Sample Code:  
> ```
> {
>    "config": {
>      "stream": {
>        "enabled": true
>      },
>      "modules": {
>        "prompt_templating": {
>          "model": {
>            "name": "gpt-4o",
>            "params": {
>              "stream_options": {
>                "include_usage": false
>              }
>            }
>          }
>        },
>        ...
>      }
>    },
>    "placeholder_values": {
>      "input": "sample input"
>    }
>  }
> ```



<a name="loio33409072eac14f0d96b23e21a0d85bff__section_azg_fkf_xcc"/>

## Module Specific Streaming Behavior

The following orchestration modules use content passed from streaming:

-   Data Masking \(unmasking pseudonymization only\)

-   Output filtering




### Data Masking

For the data masking module, the full `MASKED_ENTITY_DIGIT` tag is needed for unmasking. When a tag is split by chunking, the entire tag is moved to the following chunk, changing the chunk size.

For example, two chunks containing:

> ### Sample Code:  
> ```
> Yesterday, I spent time with MASKED_PER
> SON_1 discussing the changes
> ```

Would become:

> ### Sample Code:  
> ```
> Yesterday, I spent time with 
> MASKED_PERSON_1 discussing the changes
> ```

This may affect behavior of future modules that are executed after unmasking.



### Output filtering

The `overlap` parameter defines the number of characters at the end of a chunk, that are repeated at the beginning of the next chunk. It takes an integer value. The default value is 0.

Increasing the context window improves output filtering results, but increasing chunk size can affect streaming experience negatively. Overlap repeats a specified amount of text across two adjacent chunks, creating a larger context window, without increasing chunk size.

For example:

> ### Sample Code:  
> ```
> "This is the text from the 1st chunk."
> "This is the text from the 2nd chunk"
> ```

Would become:

> ### Sample Code:  
> ```
> "This is the text from the 1st chunk."
> "the 1st chunk. This is the text from the 2nd chunk"
> ```

You can configure the `overlap` parameter using the `output` `stream_options` `overlap parameter` in the`filtering_module_config`.

The following example shows a streaming configuration with an overlap of 10 characters.

> ### Sample Code:  
> ```
> {
>    "orchestration_config": {
>       "stream": true,
>       "stream_options": {
>          "chunk_size": 200
>       },
>       "module_configurations": {
>          ...
>          "filtering_module_config": {
>             "output": {
>                "filters": [
>                   ...
>                ],
>                "stream_options": {
>                   "overlap": 10
>                }
>             }
>          }
>          ...
>      },
>      "input_params": {
>         ...
>      }
>   }
> }
> ```

> ### Note:  
> If you enable Azure Content Safety Protected Material Code detection \(`protected_material_code`\) in a streaming request, both `chunk_size` and the output filtering `overlap` fields must be set to values of at least 111. Otherwise the request is rejected with a HTTP `400 Bad Request` response. This ensures the content sent for scanning always meets the service's minimum character requirement. For more information, see [Content Filtering](content-filtering-f804175.md).
> 
> Setting both values to at least 111 doesn't guarantee that every chunk clears the minimum. If you also configure `delimiters`, a chunk can be split at a delimiter and fall below 111 characters, which is rejected mid-stream with a `400`-coded error event.



<a name="loio33409072eac14f0d96b23e21a0d85bff__section_e5n_skf_xcc"/>

## Streaming Response Format

Streaming responses follow the conventions used by OpenAI models and are sent as Server-Sent Events \(SSEs\).

The first chunk always contains the module results of all modules executed before calling the LLM.

The LLM's output starts from the second chunk, and each chunk produced by orchestration sends a data event followed by a newline.

Successful responses are terminated with `[DONE]`. If an error occurs, orchestration sends a data event containing an error object as payload, and doesn't terminate with `[DONE]`.



### V1 Example for a Successful Response

The first data event contains the module result of modules that are run before the LLM access. This example shows the templating module result, and an empty orchestration result:

> ### Output Code:  
> ```
> data: {
>   "request_id": "...", 
>        "module_results": {
>          "templating": [
>            {
>              "role": "user", 
>              "content": "Create 3 paraphrases of I love you."}
>          ]
>        }, 
>        "orchestration_result": {
>          "id": "", 
>          "object": "", 
>          "created": 0, 
>          "model": "", 
>          "system_fingerprint": "", 
>          "choices": [
>            {
>              "index": 0, 
>              "delta": {
>                "role": "", 
>                "content": ""
>              }, 
>              "finish_reason": ""
>            }
>          ]
>        }
>       }
> ```

The second and following data events contain module results from the LLM and following modules. This example shows results for LLM access and orchestration. The orchestration result is given in two chunks.

First chunk:

> ### Output Code:  
> ```
> data: {
>   "request_id": "...", 
>   "module_results": {
>     "llm": 
>     {
>       ...
>     }
>   }, 
>   "orchestration_result": {
>     "id": "...", 
>     "object": "chat.completion.chunk", 
>     "created": 1728043660, 
>     "model": "<ModelName", 
>     "choices": [
>       {
>         "index": 0, 
>         "delta": {
>           "role": "assistant", 
>           "content": "1. My affection for you knows no bounds.\n2. You hold a special place in my heart.\n3. You mean the wo"
>         }, 
>         "finish_reason": ""
>       }
>     ]
>   }
> }
> ```

Second chunk:

> ### Output Code:  
> ```
> data: {
>   "request_id": "163ea321-8f4f-4d00-9b34-7603f1499c24", 
>   "module_results": {
>     "llm": {
>       ...
>     }
>   }, 
>   "orchestration_result": {
>     "id": "...", 
>     "object": "chat.completion.chunk", 
>     "created": 1728043660, 
>     "model": "<ModelName", 
>     "choices": [
>       {
>         "index": 0, 
>         "delta": {
>           "role": "assistant", 
>           "content": "rld to me."
>         }, "finish_reason": "stop"
>       }
>     ]
>   }
> }
> ```

The final data-event contains `[DONE]`:

> ### Output Code:  
> ```
> 
> data: [DONE]
> ```



### Example for a V1 Error Response

If an error occurs, orchestration sends a single data event containing the error object, and the stream ends without a `[DONE]` event. The error object contains the `request_id`, the error `code`, a `message`, the `location` where the error occurred, and the `module_results` produced before the error:

> ### Sample Code:  
> ```
> data: {
>   "request_id": "...", 
>   "code": 500, 
>   "message": "...", 
>   "location": "...", 
>   "module_results": {
>     ...
>   }
> }
> ```



### V2 Example for a Successful Response

The `intermediate_results` of first data event contains the module result of modules that are run before the LLM access. This example shows the templating module result, and an empty `final_result` which is orchestration result:

> ### Output Code:  
> ```
> data: {
>   "request_id": "...", 
>        "intermediate_results": {
>          "templating": [
>            {
>              "role": "user", 
>              "content": "Create 3 paraphrases of I love you."}
>          ]
>        }, 
>        "final_result": {
>          "id": "", 
>          "object": "", 
>          "created": 0, 
>          "model": "", 
>          "system_fingerprint": "", 
>          "choices": [
>            {
>              "index": 0, 
>              "delta": {
>                "role": "", 
>                "content": ""
>              }, 
>              "finish_reason": ""
>            }
>          ]
>        }
>       }
> ```

The `intermediate_results` of second and following data events contain module results from the LLM and following modules. This example shows results for LLM access and orchestration. The orchestration result is given in two chunks.

First chunk:

> ### Output Code:  
> ```
> data: {
>   "request_id": "...", 
>   "intermediate_results": {
>     "llm": 
>     {
>       ...
>     }
>   }, 
>   "final_result": {
>     "id": "...", 
>     "object": "chat.completion.chunk", 
>     "created": 1728043660, 
>     "model": "<ModelName", 
>     "choices": [
>       {
>         "index": 0, 
>         "delta": {
>           "role": "assistant", 
>           "content": "1. My affection for you knows no bounds.\n2. You hold a special place in my heart.\n3. You mean the wo"
>         }, 
>         "finish_reason": ""
>       }
>     ]
>   }
> }
> ```

Second chunk:

> ### Output Code:  
> ```
> data: {
>   "request_id": "163ea321-8f4f-4d00-9b34-7603f1499c24", 
>   "intermediate_results": {
>     "llm": {
>       ...
>     }
>   }, 
>   "final_result": {
>     "id": "...", 
>     "object": "chat.completion.chunk", 
>     "created": 1728043660, 
>     "model": "<ModelName>", 
>     "choices": [
>       {
>         "index": 0, 
>         "delta": {
>           "role": "assistant", 
>           "content": "rld to me."
>         }, "finish_reason": "stop"
>       }
>     ]
>   }
> }
> ```

The final data-event contains `[DONE]`:

> ### Output Code:  
> ```
> data: [DONE]
> ```



### V2 Example for an Error Response

If an error occurs, orchestration sends a single data event containing the error object wrapped in an `error` field, and the stream ends without a `[DONE]` event. The error object contains the `request_id`, the error `code`, a `message`, the `location` where the error occurred, and the `intermediate_results` produced before the error:

> ### Output Code:  
> ```
> data: {
>   "error": {
>     "request_id": "...", 
>     "code": 500, 
>     "message": "...", 
>     "location": "...", 
>     "intermediate_results": {
>       ...
>     }
>   }
> }
> ```

**Related Information**  


[Access the Streaming using the SAP AI SDK for Java](https://sap.github.io/ai-sdk/docs/java/orchestration/chat-completion#streaming)

[Access the Streaming using the SAP AI SDK for JavaScript](https://sap.github.io/ai-sdk/docs/js/orchestration/chat-completion#streaming)

[Access the Streaming using the SAP AI SDK for Python](https://sap.github.io/ai-sdk/docs/python/examples/orchestration-service2#streaming)

