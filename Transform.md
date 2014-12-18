
Transform is usually used to filter the HTTP reponse body to the client. 


## How to set `Content-Length` in transform stage

The HTTP response header will be influnced if we want to transform the response body.

If we want to set `Content-Length` in response header, we have to determine the total output bytes before the transform handler returns any data, we can return nil if we can not decide the total output bytes. If we have to return data from transform handler more than once, we should use `ts.http.resp_transform.set_downstream_bytes` to inform ats the total output bytes previously.

Sometimes we want to compute the output bytes based on the input bytes which can be retrieved by `ts.http.resp_transform.get_upstream_bytes`, however, this is not always true because we may get `TS_LUA_INT64_MAX` which indicates that we do not know how many bytes will be received from upstream at the beginning.


