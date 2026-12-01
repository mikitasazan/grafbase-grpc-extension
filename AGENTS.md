## Code Review Rules

- When changing gRPC header forwarding, check unary and streaming calls with the same input. Both must apply the header filter, including the exclusion of authorization.
- Check a forwarded binary value and a key already ending in -bin. The value must keep its bytes and the key must gain the suffix only once.
