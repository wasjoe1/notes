# MCP server
MCP(model context protocol server) - programs that expose specific capabilities to AI applications through standardized protocol interfaces

host - user interface/ user facing app (i.e. claude desktop, vs code etc.)
client - built-in SW module inside the host app. handles communications wih cloud-based AI models (via internet) & local MCP servers
server - server that talks directly to the external tool (i.e. github, local db, or slack etc.)
    => runs request on AI's behalf

* advanced models can run smaller open-sourced models locally (i.e. Ollama)
request flow:
[u prompt host] -> [client sends to cloud model] -> [model decides to use a tool] -> ...
[client intercepts this call & calls server] ->[server executes tool] -> [server gets raw data & sends it to client] -> ...
[client sends data to model] -> [final answer: model reads data & generates final response]
