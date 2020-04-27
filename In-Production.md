## CORS

The HTTP server allows requests from all origins by default. It's recommended to limit GraphQL Server access to known origins, protecting against unexpected load. 

ENV `ALLOWED_ORIGINS` maps to the [Express](https://expressjs.com/en/resources/middleware/cors.html#configuring-cors) `CorsOptions.origin` which sets the Access-Control-Allow-Origin CORS header. The following type is compatible:  
```
boolean | string | RegExp | (string | RegExp)[]
```

### Examples
#### Single client
```
ALLOWED_ORIGINS=https://my-app.com
```
## Protective measures
The API currently implements two protective measures to reduce the attack surface. More sophisticated query cost associations can be added as an optimisation at a later date if required.


1. Query result sets have a `limit` and require pagination using `offset` arguments. A default limit is applied to each query in Hasura metadata.

2. A configurable node depth limit. `process.env.QUERY_DEPTH_LIMIT=3`

``` graphql
{
  blocks { # No limit provided, so default applies
    previousBlock {
      previousBlock {
        previousBlock { ## Now invalid
           previousBlock {
             id
           }
        }
      }
    }
  }
}
```