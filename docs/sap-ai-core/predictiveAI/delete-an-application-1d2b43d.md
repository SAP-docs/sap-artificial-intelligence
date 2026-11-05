<!-- loio1d2b43d70b5141bab4c9ec018979f97d -->

# Delete an Application

You can delete an application when it is invalid, contains configuration errors, or is no longer required.

<a name="task_i3h_n13_tcc"/>

<!-- task\_i3h\_n13\_tcc -->

## Using the API



<a name="task_i3h_n13_tcc__steps_f53_v5x_ycc"/>

## Procedure

Send a DELETE request to the endpoint `$AI_API_URL/v2/admin/applications/$appName`.

Populate your request with the following:

-   Application name

```
curl --location --request DELETE "$AI_API_URL/v2/admin/applications/$appName" \
--header "Authorization: Bearer $TOKEN"
--header 'Content-Type: application/json'

```



## Results

Successful responses return code **200** and include a success message and ID.

> ### Output Code:  
> ```
> {
>   "id": "<yourRepositoryId>",
>   "message": "The application has been deleted"
> }
> ```

<a name="task_cxf_n13_tcc"/>

<!-- task\_cxf\_n13\_tcc -->

## Using a Third-Party API Platform



<a name="task_cxf_n13_tcc__steps_x55_jxx_ycc"/>

## Procedure

Send a DELETE request to the endpoint `{{apiurl}}/v2/admin/applications/{{appName}}`.

