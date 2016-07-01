# Migrating configuration from 0.0.4 to 0.1.x

<table>
  <tr><th>config option in 0.0.4</th><th>config option in 0.1.x</th><th>Comment</th></tr>
  <tr>
    <td>REGISTRY_HOST</td><td rowspan="2">REGISTRY_URL</td><td rowspan="2">URL should start with protocol, e.g. https://registry-srv:5000/v2 </td>
  </tr>
  <tr>
    <td>REGISTRY_PORT</td>
  </tr>
  <tr> 
     <td>REGISTRY_NAME</td><td>REGISTRY_NAME</td><td>visible name of registry</td>
  </tr>
  <tr>
     <td>REGISTRY_AUTH</td><td>REGISTRY_BASIC_AUTH</td><td>Base64 encoded authentication string, e.g. YWRtaW46Y2hhbmdlbWU= </td>
  </tr>
 <tr>
     <td>READONLY</td><td>REGISTRY_READONLY</td><td>true|false</td>
  </tr>
 <tr>
     <td> TRUST_ANY_SSL</td><td>REGISTRY_TRUST_ANY_SSL</td><td>true|false</td>
  </tr>
 <tr>
     <td>CONTEXT_PATH</td><td>REGISTRY_CONTEXT_PATH</td><td>url prefix if you need to host web registry on non-root path</td>
  </tr>
</table>