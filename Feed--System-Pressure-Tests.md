# API Gateway Configure

- [Throttling Rate](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html?icmpid=docs_apigateway_console): 10000 requests per second with a burst of 5000 requests

- Enable API cache (Not set yet)

    - Cache capacity (GB)

    - Encrypt cache data (YES/NO)

    - Cache time-to-live (TTL)


# Lambda Configure  

- concurrency: Unreserved account concurrency 1000
- memory(MB): 512 
- timeout: 10s

# GetStream Rate Limit

- more than 250 Update Activities calls within a 1 minute period 

# Test Issues