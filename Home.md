<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">

<link rel="stylesheet" type="text/css" href="stylesheet.css" title="EDoc">
</head>
<body bgcolor="white">
<h1>Module grpc_client</h1>
<ul class="index"><li><a href="#description">Description</a></li><li><a href="#types">Data Types</a></li><li><a href="#index">Function Index</a></li><li><a href="#functions">Function Details</a></li></ul>The interface for grpc_client.


<h2><a name="description">Description</a></h2><p>The interface for grpc_client.</p>
 
  <p>This module contains the functions use a gRPC service from Erlang.</p>
 
  See the Readme in the root folder of the repository for a reference to a
  more general (tutorial-style) introduction.
 
<h2><a name="types">Data Types</a></h2>

<h3 class="typedecl"><a name="type-client_stream">client_stream()</a></h3>
<p><tt>client_stream() = pid()</tt></p>


<h3 class="typedecl"><a name="type-compression_method">compression_method()</a></h3>
<p><tt>compression_method() = none | gzip</tt></p>


<h3 class="typedecl"><a name="type-connection">connection()</a></h3>
<p><tt>connection() = <a href="grpc_client_connection.html#type-connection">grpc_client_connection:connection()</a></tt></p>


<h3 class="typedecl"><a name="type-connection_option">connection_option()</a></h3>
<p><tt>connection_option() = <a href="#type-verify_server_opt">verify_server_opt()</a> | <a href="#type-server_host_override_opt">server_host_override_opt()</a> | <a href="#type-http2_client_opt">http2_client_opt()</a> | {http2_options, [<a href="#type-http2_option">http2_option()</a>]}</tt></p>


<h3 class="typedecl"><a name="type-error_response">error_response()</a></h3>
<p><tt>error_response(Type) = {error, #{error_type := <a href="#type-error_type">error_type()</a>, http_status =&gt; integer(), grpc_status =&gt; integer(), status_message =&gt; binary(), headers =&gt; <a href="#type-metadata">metadata()</a>, result =&gt; Type, trailers =&gt; <a href="grpc.html#type-metadata">grpc:metadata()</a>}}</tt></p>


<h3 class="typedecl"><a name="type-error_type">error_type()</a></h3>
<p><tt>error_type() = client | timeout | http | grpc</tt></p>


<h3 class="typedecl"><a name="type-get_response">get_response()</a></h3>
<p><tt>get_response() = <a href="#type-rcv_response">rcv_response()</a> | empty</tt></p>


<h3 class="typedecl"><a name="type-http2_client_opt">http2_client_opt()</a></h3>
<p><tt>http2_client_opt() = {http2_client, module()}</tt></p>
<p>  A module that implements an HTPP/2 client (with a specific API).
  By default 'http2_client' will be used. As an alternative
  'grpc_client_chatterbox_adapter' can be used, which provides an interface to the
  chatterbox http/2 client, or any other HTTP/2 client implementation with the right
  API.</p>

<h3 class="typedecl"><a name="type-http2_option">http2_option()</a></h3>
<p><tt>http2_option() = term()</tt></p>
<p>  Passed on to the HTTP/2 client. See the documentation of 'http2_client' for the options
  that can be specified for the default HTTP2/2 client.</p>

<h3 class="typedecl"><a name="type-metadata">metadata()</a></h3>
<p><tt>metadata() = #{<a href="#type-metadata_key">metadata_key()</a> =&gt; <a href="#type-metadata_value">metadata_value()</a>}</tt></p>


<h3 class="typedecl"><a name="type-metadata_key">metadata_key()</a></h3>
<p><tt>metadata_key() = binary()</tt></p>


<h3 class="typedecl"><a name="type-metadata_value">metadata_value()</a></h3>
<p><tt>metadata_value() = binary()</tt></p>


<h3 class="typedecl"><a name="type-ok_response">ok_response()</a></h3>
<p><tt>ok_response(Type) = {ok, #{result := Type, status_message := binary(), http_status := 200, grpc_status := 0, headers := <a href="#type-metadata">metadata()</a>, trailers := <a href="#type-metadata">metadata()</a>}}</tt></p>


<h3 class="typedecl"><a name="type-rcv_response">rcv_response()</a></h3>
<p><tt>rcv_response() = {data, #{}} | {headers, <a href="#type-metadata">metadata()</a>} | eof | {error, term()}</tt></p>


<h3 class="typedecl"><a name="type-server_host_override_opt">server_host_override_opt()</a></h3>
<p><tt>server_host_override_opt() = {server_host_override, string()}</tt></p>
<p>  If the 'verify_server_identity' option is set, check the subject of
  the server certificate against this name (rather than against the host name).</p>

<h3 class="typedecl"><a name="type-stream_option">stream_option()</a></h3>
<p><tt>stream_option() = {metadata, <a href="#type-metadata">metadata()</a>} | {compression, <a href="#type-compression_method">compression_method()</a>} | {http2_options, [term()]}</tt></p>


<h3 class="typedecl"><a name="type-unary_response">unary_response()</a></h3>
<p><tt>unary_response(Type) = <a href="#type-ok_response">ok_response</a>(Type) | <a href="#type-error_response">error_response</a>(Type)</tt></p>


<h3 class="typedecl"><a name="type-verify_server_opt">verify_server_opt()</a></h3>
<p><tt>verify_server_opt() = {verify_server_identity, boolean()}</tt></p>
<p>  If true (and if the transport is ssl), the client will verify
  that the subject of the server certificate matches with the domain
  of the server (use the 'server_host_override' to check against
  another name).</p>

<h2><a name="index">Function Index</a></h2>
<table width="100%" border="1" cellspacing="0" cellpadding="2" summary="function index"><tr><td valign="top"><a href="#compile-1">compile/1</a></td><td>Equivalent to <a href="#compile-2"><tt>compile(FileName, [])</tt></a>.
</td></tr>
<tr><td valign="top"><a href="#compile-2">compile/2</a></td><td>Compile a .proto file to generate client stubs and a module  
to encode and decode the protobuf messages.</td></tr>
<tr><td valign="top"><a href="#connect-3">connect/3</a></td><td>Equivalent to <a href="#connect-4"><tt>connect(Transport, Host, Port, [])</tt></a>.
</td></tr>
<tr><td valign="top"><a href="#connect-4">connect/4</a></td><td>Start a connection to a gRPC server.</td></tr>
<tr><td valign="top"><a href="#get-1">get/1</a></td><td>Get a message from the stream, if there is one in the queue.</td></tr>
<tr><td valign="top"><a href="#new_stream-4">new_stream/4</a></td><td>Equivalent to <a href="#new_stream-5"><tt>new_stream(Connection, Service, Rpc, DecoderModule, [])</tt></a>.
</td></tr>
<tr><td valign="top"><a href="#new_stream-5">new_stream/5</a></td><td>Create a new stream to start a new RPC.</td></tr>
<tr><td valign="top"><a href="#ping-2">ping/2</a></td><td>Send a PING request.</td></tr>
<tr><td valign="top"><a href="#rcv-1">rcv/1</a></td><td>Equivalent to <a href="#rcv-2"><tt>rcv(Stream, infinity)</tt></a>.
</td></tr>
<tr><td valign="top"><a href="#rcv-2">rcv/2</a></td><td>Receive a message from the server.</td></tr>
<tr><td valign="top"><a href="#send-2">send/2</a></td><td>Send a message from the client to the server.</td></tr>
<tr><td valign="top"><a href="#send_last-2">send_last/2</a></td><td>Send a message to server and mark it as the last message
  on the stream.</td></tr>
<tr><td valign="top"><a href="#stop_connection-1">stop_connection/1</a></td><td>Stop a connection and clean up.</td></tr>
<tr><td valign="top"><a href="#stop_stream-1">stop_stream/1</a></td><td>Equivalent to <a href="#stop_stream-2"><tt>stop_stream(Stream, 0)</tt></a>.
</td></tr>
<tr><td valign="top"><a href="#stop_stream-2">stop_stream/2</a></td><td>
  Stops a stream.</td></tr>
<tr><td valign="top"><a href="#unary-6">unary/6</a></td><td>Call a unary rpc in one go.</td></tr>
</table>

<h2><a name="functions">Function Details</a></h2>

<h3 class="function"><a name="compile-1">compile/1</a></h3>
<div class="spec">
<p><tt>compile(FileName::string()) -&gt; ok</tt><br></p>
</div><p>Equivalent to <a href="#compile-2"><tt>compile(FileName, [])</tt></a>.</p>


<h3 class="function"><a name="compile-2">compile/2</a></h3>
<div class="spec">
<p><tt>compile(FileName::string(), Options::<a href="gpb_compile.html#type-opts">gpb_compile:opts()</a>) -&gt; ok</tt><br></p>
</div><p><p>Compile a .proto file to generate client stubs and a module  
to encode and decode the protobuf messages.</p>
 
  Refer to gpb for the options. grpc_client will always use the option
  'maps' (so that the protobuf messages are translated to and
  from maps) and the option '{i, "."}' (so that .proto files in the
  current working directory will be found).</p>

<h3 class="function"><a name="connect-3">connect/3</a></h3>
<div class="spec">
<p><tt>connect(Transport::tcp | ssl, Host::string(), Port::integer()) -&gt; {ok, <a href="#type-connection">connection()</a>} | {error, term()}</tt><br></p>
</div><p>Equivalent to <a href="#connect-4"><tt>connect(Transport, Host, Port, [])</tt></a>.</p>


<h3 class="function"><a name="connect-4">connect/4</a></h3>
<div class="spec">
<p><tt>connect(Transport::tcp | ssl, Host::string(), Port::integer(), Options::[<a href="#type-connection_option">connection_option()</a>]) -&gt; {ok, <a href="#type-connection">connection()</a>}</tt><br></p>
</div><p><p>Start a connection to a gRPC server.</p>
 
  <p>If 'verify_server_identity' is true (and Transport == ssl), the client will  
check that the subject of the certificate received from the server is  
identical to Host.</p>
 
  <p>If it is known that the server returns a certificate with another subject  
than the host name, the 'server_host_override' option can be used to  
specify that other subject.</p>
 
  <p>The transport options will be passed to the selected Transport when  
establishing the connection.</p>
 
  The option {'http2_client', module()} enables the selection of
  an http2 client. The default is http2_client, as an alternative it
  is possible to select 'grpc_client_chatterbox_adapter', which
  implements an adapter for the chatterbox http/2 client.</p>

<h3 class="function"><a name="get-1">get/1</a></h3>
<div class="spec">
<p><tt>get(Stream::<a href="#type-client_stream">client_stream()</a>) -&gt; <a href="#type-get_response">get_response()</a></tt><br></p>
</div><p><p>Get a message from the stream, if there is one in the queue. If not return  
'empty'. This is a non-blocking call.</p>
 
  Returns 'eof' after the last message from the server has been read.</p>

<h3 class="function"><a name="new_stream-4">new_stream/4</a></h3>
<div class="spec">
<p><tt>new_stream(Connection::<a href="#type-connection">connection()</a>, Service::atom(), Rpc::atom(), DecoderModule::module()) -&gt; {ok, <a href="#type-client_stream">client_stream()</a>}</tt><br></p>
</div><p>Equivalent to <a href="#new_stream-5"><tt>new_stream(Connection, Service, Rpc, DecoderModule, [])</tt></a>.</p>


<h3 class="function"><a name="new_stream-5">new_stream/5</a></h3>
<div class="spec">
<p><tt>new_stream(Connection::<a href="#type-connection">connection()</a>, Service::atom(), Rpc::atom(), DecoderModule::module(), Options::[<a href="#type-stream_option">stream_option()</a>]) -&gt; {ok, <a href="#type-client_stream">client_stream()</a>}</tt><br></p>
</div><p>Create a new stream to start a new RPC.</p>

<h3 class="function"><a name="ping-2">ping/2</a></h3>
<div class="spec">
<p><tt>ping(Connection::<a href="#type-connection">connection()</a>, Timeout::timeout()) -&gt; {ok, RoundTripTime::integer()} | {error, term()}</tt><br></p>
</div><p>Send a PING request.</p>

<h3 class="function"><a name="rcv-1">rcv/1</a></h3>
<div class="spec">
<p><tt>rcv(Stream::<a href="#type-client_stream">client_stream()</a>) -&gt; <a href="#type-rcv_response">rcv_response()</a></tt><br></p>
</div><p>Equivalent to <a href="#rcv-2"><tt>rcv(Stream, infinity)</tt></a>.</p>


<h3 class="function"><a name="rcv-2">rcv/2</a></h3>
<div class="spec">
<p><tt>rcv(Stream::<a href="#type-client_stream">client_stream()</a>, Timeout::timeout()) -&gt; <a href="#type-rcv_response">rcv_response()</a></tt><br></p>
</div><p><p>Receive a message from the server. This is a blocking  
call, it returns when a message has been received or after Timeout.  
Timeout is in milliseconds.</p>
 
  Returns 'eof' after the last message from the server has been read.</p>

<h3 class="function"><a name="send-2">send/2</a></h3>
<div class="spec">
<p><tt>send(Stream::<a href="#type-client_stream">client_stream()</a>, Msg::#{}) -&gt; ok</tt><br></p>
</div><p>Send a message from the client to the server.</p>

<h3 class="function"><a name="send_last-2">send_last/2</a></h3>
<div class="spec">
<p><tt>send_last(Stream::<a href="#type-client_stream">client_stream()</a>, Msg::#{}) -&gt; ok</tt><br></p>
</div><p>Send a message to server and mark it as the last message
  on the stream. For simple RPC and client-streaming RPCs that
  will trigger the response from the server.</p>

<h3 class="function"><a name="stop_connection-1">stop_connection/1</a></h3>
<div class="spec">
<p><tt>stop_connection(Connection::<a href="#type-connection">connection()</a>) -&gt; ok</tt><br></p>
</div><p>Stop a connection and clean up.</p>

<h3 class="function"><a name="stop_stream-1">stop_stream/1</a></h3>
<div class="spec">
<p><tt>stop_stream(Stream::<a href="#type-client_stream">client_stream()</a>) -&gt; ok</tt><br></p>
</div><p>Equivalent to <a href="#stop_stream-2"><tt>stop_stream(Stream, 0)</tt></a>.</p>


<h3 class="function"><a name="stop_stream-2">stop_stream/2</a></h3>
<div class="spec">
<p><tt>stop_stream(Stream::<a href="#type-client_stream">client_stream()</a>, ErrorCode::integer()) -&gt; ok</tt><br></p>
</div><p>
  Stops a stream. Depending on the state of the connection a 'RST_STREAM'
  frame may be sent to the server with the provided Errorcode (it should be
  a HTTP/2 error code, see RFC7540).</p>

<h3 class="function"><a name="unary-6">unary/6</a></h3>
<div class="spec">
<p><tt>unary(Connection::<a href="#type-connection">connection()</a>, Message::#{}, Service::atom(), Rpc::atom(), Decoder::module(), Options::[<a href="#type-stream_option">stream_option()</a> | {timeout, timeout()}]) -&gt; <a href="#type-unary_response">unary_response</a>(#{})</tt><br></p>
</div><p><p>Call a unary rpc in one go.</p>
 
  Set up a stream, receive headers, message and trailers, stop
  the stream and assemble a response. This is a blocking function.</p>
<hr>

<div class="navbar"><a name="#navbar_bottom"></a><table width="100%" border="0" cellspacing="0" cellpadding="2" summary="navigation bar"><tr><td><a href="overview-summary.html" target="overviewFrame">Overview</a></td><td><a href="http://www.erlang.org/"><img src="erlang.png" align="right" border="0" alt="erlang logo"></a></td></tr></table></div>
<p><i>Generated by EDoc, Aug 21 2017, 16:32:59.</i></p>
</body>
</html>
