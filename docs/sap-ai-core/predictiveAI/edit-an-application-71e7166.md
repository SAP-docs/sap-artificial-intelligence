<!-- loio71e71663c2a6457b93112e26ac5e693a -->

# Edit an Application

You can edit an application when you need to update its source repository, path, or revision information.

<a name="task_i3h_n13_tcc"/>

<!-- task\_i3h\_n13\_tcc -->

## Using the API



<a name="task_i3h_n13_tcc__steps_hgs_yjx_ycc"/>

## Procedure

Send a PATCH request to the endpoint `$AI_API_URL/v2/admin/applications/$appName` and include your changes in the body.

```
curl --location --request PATCH "$AI_API_URL/v2/admin/applications/$appName
--header "Authorization: Bearer $TOKEN" \
--header "Content-Type: application/json" \
--data-raw '{
    "repositoryUrl": "https://github.com/john/examplerepo",
    "revision": "HEAD",
    "path": "workflows"
  }'

```



## Results

Successful responses return code **200** and include a success message and ID.

> ### Output Code:  
> ```
> {
>   "id": "<yourApplication>",
>   "message": "The application has been updated"
> }
> ```

<a name="task_cxf_n13_tcc"/>

<!-- task\_cxf\_n13\_tcc -->

## Using a Third-Party API Platform



<a name="task_cxf_n13_tcc__steps_nsp_zqx_ycc"/>

## Procedure

Send a PATCH request to the endpoint `{{apiurl}}/v2/admin/applications/{{appName}}` and include your changes in the body.

