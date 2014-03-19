ts-lua - Embed the Power of Lua into TrafficServer.

## Table of Contents
* [Status](#status)
* [Version](#version)
* [Synopsis](#synopsis)
* [Description](#description)
* [TS API for Lua](#ts-api-for-lua)
    * [Introduction](#introduction)
    * [ts.now](#tsnow)
    * [ts.debug](#tsdebug)
    * [ts.ctx](#tsctx)
    * [Remap status constants](#remap status constants)
    * [ts.http.config_int_set](#tshttpconfig_int_set)
    * [ts.http.config_int_get](#tshttpconfig_int_get)
    * [ts.http.config_float_set](#tshttpconfig_float_set)
    * [ts.http.config_float_set](#tshttpconfig_float_get)
    * [ts.http.config_string_set](#tshttpconfig_string_set)
    * [ts.http.config_string_set](#tshttpconfig_string_get)
    * [ts.http.cntl_set](#tshttpcntl_set)
    * [ts.http.cntl_get](#tshttpcntl_get)
    * [ts.mgmt.get_int](#tsmgmtget_int)
    * [ts.mgmt.get_counter](#tsmgmtget_counter)
    * [ts.mgmt.get_float](#tsmgmtget_float)
    * [ts.mgmt.get_string](#tsmgmtget_string)
    * [ts.re.match](#tsrematch)
    * [ts.md5](#tsmd5)
    * [ts.md5_bin](#tsmd5_bin)
    * [ts.sha1](#tssha1)
    * [ts.sha1_bin](#tssha1_bin)
    * [ts.intercept](#tsintercept)
    * [ts.server_intercept](#tsserver_intercept)
    * [Introduction](#introduction)
* [Todo](#todo)
* [See Also](#see-also)

## Status
This module is under active development and is production ready.

## Version
This document describes ts-lua [v0.1.0](https://github.com/portl4t/ts-lua/tags) released on 16 March 2014.

## Synopsis
**hdr.lua**

    function send_response()
        ts.client_response.header['Rhost'] = ts.ctx['rhost']
        return 0
    end

    function do_remap()
        local req_host = ts.client_request.header.Host
        ts.ctx['rhost'] = string.reverse(req_host)
        ts.hook(TS_LUA_HOOK_SEND_RESPONSE_HDR, send_response)
        return 0
    end

**test_ransform.lua**

    function upper_transform(data, eos)
        if eos == 1 then
            return string.upper(data)..'S.H.E.\n', eos
        else
            return string.upper(data), eos
        end
    end

    function do_remap()
        ts.hook(TS_LUA_RESPONSE_TRANSFORM, upper_transform)
        ts.http.resp_cache_transformed(0)
        ts.http.resp_cache_untransformed(1)
        return 0
    end

**test_cache_lookup.lua**

    function send_response()
        ts.client_response.header['CStatus'] = ts.ctx['cstatus']
    end

    function cache_lookup()
        local cache_status = ts.http.get_cache_lookup_status()
        ts.ctx['cstatus'] = cache_status
    end

    function do_remap()
        ts.hook(TS_LUA_HOOK_SEND_RESPONSE_HDR, send_response)
        ts.hook(TS_LUA_HOOK_CACHE_LOOKUP_COMPLETE, cache_lookup)
        return 0
    end

**test_intercept.lua**

    require 'os'

    function send_data()
        local nt = os.time()..' Zheng.\n'
        local resp =  'HTTP/1.0 200 OK\r\n' ..
                'Server: ATS/3.2.0\r\n' ..
                'Content-Type: text/plain\r\n' ..
                'Content-Length: ' .. string.format('%d', string.len(nt)) .. '\r\n' ..
                'Last-Modified: ' .. os.date("%a, %d %b %Y %H:%M:%S GMT", os.time()) .. '\r\n' ..
                'Connection: keep-alive\r\n' ..
                'Cache-Control: max-age=7200\r\n' ..
                'Accept-Ranges: bytes\r\n\r\n' ..
                nt

        ts.say(resp)
    end

    function do_remap()
        ts.http.intercept(send_data)
        return 0
    end

## Description
This module embeds Lua, via the standard Lua 5.1 interpreter, into Apache Traffic Server. This module acts as remap plugin of Traffic Server, so we should realize **'do_remap'** function in each lua script. We can write this in remap.config:

> map http://a.tbcdn.cn/ http://inner.tbcdn.cn/ @plugin=/XXX/libtslua.so @pparam=/XXX/test_hdr.lua

Sometimes we want to receive parameters and process them in the script, we should realize **'\__init__'** function in the lua script([sethost.lua](https://github.com/portl4t/ts-lua/blob/master/business/sethost.lua) is a reference), and we can write this in remap.config:

> map http://a.x.cn/ http://b.x.cn/ @plugin=/X/libtslua.so @pparam=/X/sethost.lua @pparam=a.st.cn

## TS API for Lua
### Introduction
The API is exposed to Lua in the form of one standard packages `ts`. This package is in the default global scope and is always available within lua script. This package can be introduced into Lua like this:

    ts.say('Hello World')
    ts.sleep(10)

[TOP](#table-of-contents)

## ts.now
**syntax:** *val = ts.now()*

**context:** global

**description:** This function returns the time since the Epoch (00:00:00 UTC, January 1, 1970), measured in seconds.

Here is an example:

    local nt = ts.now()  -- 1395221053

[TOP](#table-of-contents)
