# Calico
  Calico主要由Felix、etcd、BGP client、BGP Route Reflector组成
	：BGP client 小规模部署直接使用，负责将Felix配置的路由信息分发到其他节点
	: BGP Route Reflector 大规模部署
***
网关和静态路由 抓包 vxlan MacVLan(bridge)  calico  CNNI  kube dns
IPset VPN tcpdump  https://wizardforcel.gitbooks.io/network-basic/content/0.html

# VXLan

***
# SSO

kubectl get secret -n kube-system platform-oidc-credentials -o json | jq .data.OAUTH2_CLIENT_REGISTRATION_SECRET | xargs | base64 -d

====> 93b95ccdd2cf74536bc24d1e1c79ca55

curl -i -k -X POST -u oauthadmin:$OAUTH2_CLIENT_REGISTRATION_SECRET -H "Content-Type: application/json" --data @platform-oidc-registration.json https://9.47.152.179:8443/idauth/oidc/endpoint/OP/registration

```
{
    "token_endpoint_auth_method": "client_secret_basic",
    "client_id": "test3",
    "client_secret": "test3",
    "scope": "openid profile email",
    "grant_types": ["authorization_code", "client_credentials", "implicit",    
            "refresh_token", "urn:ietf:params:oauth:grant-type:jwt-bearer"],
    "response_types": ["code", "token", "id_token token"],
    "application_type": "web",
    "subject_type": "public",
    "post_logout_redirect_uris": ["http://localhost:3000/logout"],
    "preauthorized_scope": "openid profile email general",
    "introspect_tokens": true,
    "trusted_uri_prefixes": ["http://localhost:3000","https://9.47.152.179:8443"],
    "redirect_uris": ["http://localhost:8080/auth/callback"]
}
```