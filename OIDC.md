OIDC；

用户需要提供什么/做什么配置/用户如何添加新的用户/用户权限设置/

Security Verify:

— add the custom application template to integrate new SAML or Open ID Connect applications. 
- Add API clients 
- Alice can select from a variety of API clients she might want to integrate into her applications. 

客户端应用需要访问资源服务,但是没有认证,此时客户端去授权服务获取认证令牌,拿到令牌后交给资源服务器,资源服务器拿到令牌后也去授权服务比较一次,如果是对的,就认证通过.


Author

https://www.cnblogs.com/Wddpct/p/8976480.html


https://www.jianshu.com/p/7d253afb617f
https://www.jianshu.com/p/be7cc032a4e9. OpenID Connect 协议入门指南

https://caniuse.com/#search=webauthn Can I use WebAuthn?
https://oauth.net/webauthn/

IBM Security Identity and Access Management
https://community.ibm.com/community/user/security/blogs/david-moore1/2019/10/18/introducing-fido2-support-in-ibm-security-cloud-id


access token: 有效期

SSO: SAML2.0 & OAuth 2.0

Authentication VS Authorisation
* Authentication: 身份鉴别，以下简称 认证；
* Authorisation: 资源访问 授权。
* 
* refresh token: 负责 身份认证；
* access token: 负责 请求资源。 
- [ ] OneLogin https://github.com/onelogin/onelogin-oidc-node
- [ ] SCIM API   https://developers.onelogin.com/scim/implement-scim-api

- [ ] Security Verify  https://lulutest.verify.ibm.com/developer/explorer/#/
https://lulutest.verify.ibm.com/oidc/endpoint/default/.well-known/openid-configuration
- [ ] https://lulutest.verify.ibm.com/developer/explorer/#!/FIDO/assertionResult
- [ ] IAM 的类型 和属性 security verify instance的类型
- [ ] Work的内容和工作 OIDC的process


https://github.com/envoyproxy/envoy/pull/11268/files