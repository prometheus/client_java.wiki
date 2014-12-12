## Which client?

There are currently two Java clients for Prometheus in this repository, the original client and the simple client. The intention is that all users will migrate to the simple client.

Here's a summary of the differences:

| Feature | Original | Simple  |
|---|:-:|:-:|
| Summary quantiles  | x  |  | 
| Minimal dependencies   |   | x  |
| Fixed label counts  |   | x |
| Multiple registries  |   | x |
| Init to 0 with no labels  |   | x |
| Convenience methods for no labels  |   | x |
| Convenience methods for unittesting  |   | x |
| Protobuf export   | x |   |
| JSON export (deprecated)  | x |  |
| Text export |  | x |
| Push Gateway export  |  | x | 

Unless you need percentiles or the efficiency of the protobuf export (this hasn't been benchmarked on the server side, the simpleclient is significantly faster on the client side), you should use the simple client. New users should use the simple client.
