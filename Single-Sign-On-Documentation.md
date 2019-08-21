<h1> SSO DOCUMENTATION </h1> 

The students,professors and the secretaries will connect to the system with SSO (SAML Protocol) with their credentials from the universities. In the development period, I use Auth0 as the Identity Provider. In the production stage, the goal is to replace Auth0 with the identity providers of the universities that will use the system.

How to use it:

In the [ssoauth.js](https://github.com/eellak/gsoc2019-tms/blob/master/backend/ssoauth.js) configure the [passport](http://www.passportjs.org/packages/passport-saml-too/) SamlStrategy with Config parameters : 

- <b>callbackUrl</b>: full <b>callbackUrl</b> (overrides path/protocol if supplied) 
- <b>path</b>: path to _callback; will be combined with protocol and server host information to construct callback url if 
 _callbackUrl_ is not specified (default: /saml/consume)
- <b>protocol</b>: protocol for _callback_; will be combined with path and server host information to construct callback url if _callbackUrl_ is not specified (default: http://)
- <b>host</b>: host for callback; will be combined with path and protocol to construct callback url if callbackUrl is not specified (default: localhost)
- <b>entryPoint</b>: The identity provider entrypoint (is required to be spec-compliant when the request is signed)
- <b>issuer</b>: issuer string to supply to identity provider
- <b>cert</b>: the IDP's public signing certificate used to validate the signatures of the incoming SAML Responses
- <b>decryptionPvk</b>: optional private key that will be used to attempt to decrypt any encrypted assertions that are received
-<b>signatureAlgorithm</b>: optionally set the signature algorithm for signing requests, valid values are 'sha1' (default), 'sha256', or 'sha512'



**Example:**  
 `passport.use(new SamlStrategy(
  {
    path: '/login/callback',
    entryPoint: 'https://openidp.feide.no/simplesaml/saml2/idp/SSOService.php',
    issuer: 'passport-saml'
  },
  function(profile, done) {
    findByEmail(profile.email, function(err, user) {
      if (err) {
        return done(err);
      }
      return done(null, user);
    });
  })
));`

In the [SSO_login.js](../../blob/master/backend/routes/SSO_login.js) we handle the SAML response from the identity provider and authorize the user by creating a jwt token.