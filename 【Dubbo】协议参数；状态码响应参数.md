`Dubbo2` RPC协议

https://cn.dubbo.apache.org/zh-cn/docs/concepts/rpc-protocol/ 

![image](https://github.com/user-attachments/assets/04609bd3-a1ef-4306-9346-c41f0e0ce68f)

## `Status (8 bits)` 

Only useful when Req/Res is 0 (Response), identifies the status of response

20 - OK  <br>
30 - CLIENT_TIMEOUT  <br>
31 - SERVER_TIMEOUT  <br>
40 - BAD_REQUEST  <br>
50 - BAD_RESPONSE  <br>
60 - SERVICE_NOT_FOUND  <br>
70 - SERVICE_ERROR <br>
80 - SERVER_ERROR <br>
90 - CLIENT_ERROR <br>
100 - SERVER_THREADPOOL_EXHAUSTED_ERROR <br>
