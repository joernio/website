---
id: server
title: Server
weight: 100
---

The interpreter can also be accessed via an HTTP API. Its primary jobs
are to (a) provide an interface to allow querying Code Property Graphs
from non-JVM-based programming languages, and (b) enabling clients
with limited computational resources to outsource CPG construction and
querying to a server machine.

{{< hint warning >}}
Every client that can send queries to the server can run arbitrary code
on the server machine, as the user running Joern. The server therefore
requires authentication by default. Treat the token like a password.
{{< /hint >}}

The server can be spawned as follows:

```shell
joern --server
```

If you don't configure any credentials, the server generates a random
token for the session and prints it at startup:

```
REPL server: no credentials configured, generated an authentication token for this session:

    5rPq...

Send it with each request as `Authorization: Bearer <token>`, or as the basic auth password (any username).
```

To choose the token yourself, e.g. for scripts, set the
`JOERN_SERVER_AUTH_TOKEN` environment variable or put the token into a
file. Avoid passing secrets as command line arguments: other users of
the machine can see those, e.g. via `ps`.

```shell
export JOERN_SERVER_AUTH_TOKEN=$(openssl rand -hex 32)
joern --server

# or
joern --server --server-auth-token-file /path/to/token
```

Alternatively, protect the HTTP endpoints with a basic authentication
username and password:

```shell
joern --server --server-auth-username username --server-auth-password password
```

The hostname and port can also be specified:

```shell
joern --server --server-host localhost --server-port 8081
```

Run queries on the remote joern instance using `curl` and `jq`. Send the
token and declare the body as JSON:

```shell
function joern-remote() {
  QUERY="{\"query\": \"$@\"}"
  curl --silent http://localhost:8080/query-sync -X POST \
    -H "Authorization: Bearer $JOERN_SERVER_AUTH_TOKEN" \
    -H 'Content-Type: application/json' \
    -d "$QUERY" | jq --raw-output .stdout
}

$ joern-remote 'val foo = 42'
> val foo: Int = 42

$ joern-remote 'println(\"remote execution vector - this prints on the server\")'
> 

$ joern-remote 'importCode(\"/path/on/server\")'
val res1: io.shiftleft.codepropertygraph.generated.Cpg = Cpg[Graph[45 nodes]]
```

The windows powershell equivalent of the above is this:
```shell
function Invoke-JoernRemote {
    param(
        [Parameter(Mandatory = $true)]
        [string]$Query
    )

    $Body = @{ query = $Query } | ConvertTo-Json
    $Headers = @{ Authorization = "Bearer $env:JOERN_SERVER_AUTH_TOKEN" }
    $Response = Invoke-RestMethod -Uri "http://localhost:8080/query-sync" -Method Post -Body $Body -ContentType "application/json" -Headers $Headers
    $Response.stdout
}

Invoke-JoernRemote 'val foo = 42'
Invoke-JoernRemote 'println("remote execution vector - this prints on the server")'
Invoke-JoernRemote 'importCode("c:/path/on/server")'
```


A sample client is available for Python at:

https://github.com/joernio/cpgqls-client-python#example-usage

```python
from cpgqls_client import CPGQLSClient

# reads the token from the JOERN_SERVER_AUTH_TOKEN environment variable,
# alternatively pass auth_token="<token>" or auth_credentials=("joern", "<token>")
client = CPGQLSClient("localhost:8080")
print(client.execute("val foo = 42")["stdout"])
```

## Security

Besides authentication, the server refuses requests that a website
opened in your browser could send to a server running on your machine:

| Check | Default | Protects against |
|-------|---------|------------------|
| Authentication: `Authorization: Bearer <token>`, or basic auth | always required | anyone who can reach the port |
| `Host` header | loopback names and `--server-host` | DNS rebinding |
| `Origin` / `Sec-Fetch-Site` headers | no browser origin allowed | websites sending queries or opening the websocket (CSRF) |
| `Content-Type: application/json` for `POST` | required | browser requests that skip the CORS preflight |

Non-browser clients (curl, scripts, the Python client) don't send an
`Origin` header, so only authentication and the `Content-Type` affect
them.

The server speaks plain HTTP, so tokens and credentials are sent
unencrypted. Keep the default `--server-host localhost` where possible.
For remote access, put a TLS-terminating reverse proxy in front of the
server and allow the host name that clients use with
`--server-allowed-host`. If you bind to all interfaces
(`--server-host 0.0.0.0`), the `Host` check is disabled unless you
configure `--server-allowed-host`; authentication is still required. For
example, in Docker:

```shell
export JOERN_SERVER_AUTH_TOKEN=$(openssl rand -hex 32)
docker run --rm -it -p 127.0.0.1:8080:8080 -e JOERN_SERVER_AUTH_TOKEN \
  -v /tmp:/tmp -v $(pwd):/app:rw -w /app -t ghcr.io/joernio/joern:master \
  joern --server --server-host 0.0.0.0 --server-allowed-host localhost
```

A browser-based frontend has to be served from the same origin as the
API, e.g. via a reverse proxy, and that origin has to be allowed with
`--server-allowed-origin`. The server doesn't send CORS headers.

| Option | Description |
|--------|-------------|
| `--server-auth-token-file <file>` | Read the auth token from a file. Alternatively, set `JOERN_SERVER_AUTH_TOKEN`. |
| `--server-auth-username <name>`, `--server-auth-password <password>` | Basic authentication credentials. |
| `--server-no-auth` | Disable authentication. Only use it in isolated environments: anyone who can connect to the server can run arbitrary code. |
| `--server-allowed-host <host>` | Additional host name accepted in the `Host` header, `*` accepts any. May be given multiple times. |
| `--server-allowed-origin <origin>` | Browser origin allowed to send requests, e.g. `http://localhost:3000`. May be given multiple times. |

{{< hint info >}}
Note that the server exclusively implements remote access to an
interpreter, it does not implement sandboxing. As such, it is not
to be considered a security boundary and sandboxing must be achieved
via other means in production environments.
{{< /hint >}}

## For Developers

If you are interested in querying Code Property Graphs from your
favorite programming language and that language is not JVM-based and
not Python, then the following information on the server's API may be
of interest to you.

The HTTP API allows posting queries and obtaining
responses. Additionally, a Websocket is offered that clients can
subscribe to in order to be notified by the server when query
responses are available.


This will spawn a web server on port 8080 with the following
functionality: 


| Route  | Description  | Method | POST Body         | Response Body     |
| ------ | ------------ | ------ | ------------      | -------------     |
| /query | Submit query | POST   | {"query": $query} | {"uuid": "$uuid"} |
| /query-sync | Submit query and wait for the response | POST | {"query": $query} | {"success": "{true, false}", "stdout": "$stdout", "uuid": "$uuid"} |
| /result/$uuid | Retrieve response | GET    |  -     | {"success": "{true, false}", "stdout": "$stdout", "stderr" : "$stderr"} |


where `$query` is the query to be executed, `$uuid` is an id assigned
to the query by the server upon receipt, and `$stdout` and `$stderr`
is the data written by the interpreter to standard output and standard
error respectively in response to the query.

Every request has to carry the token as `Authorization: Bearer $token`
(or basic authentication credentials), and `POST` requests have to
declare `Content-Type: application/json`. Refused requests are
answered with `401` (authentication failed), `403` (`Host` or `Origin`
not allowed), or `415` (wrong `Content-Type`) and a body of the form
`{"success": false, "err": "$reason"}`.

If a response for a query is not yet available, the response body is
of the form `{"success" : "false", ...} ` and the client is expected
to ask for the response at a later point in time. For interactive use
cases, this polling approach may be problematic. In this case, the
client can subscribe to a Websocket offered via

```
ws://$hostname:8080/connect
```

where `$hostname` is the name of the host on which the server is
running. Once subscribed, UUIDs of completed queries are reported on
the web socket. The websocket doesn't require authentication, because
it only reports UUIDs; fetching the results still does. The `Host` and
`Origin` checks apply to the websocket handshake as well.
