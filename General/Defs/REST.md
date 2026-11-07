#def #web

Representational State Transfer: software architectural style for the WWW, means the server responds with a representation of a resource.
## Constraints / principles
1. **Client-server**
2. **Stateless**: each request has all the info = server stores no session
3. **Cacheable**: response labelled yes/no
4. **Uniform interface**: standardized resources access (URI, json/xml/…, PUT/GET/…, etc.)
5. **Layered system**: [[Client|client]] doesn't know if talking to server or intermediary (proxy or load balancer)
6. **Code on demand** (optional)

Related: [[API]], [[Server]], [[URL]]
