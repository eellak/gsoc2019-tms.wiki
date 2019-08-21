<h1> SSO DOCUMENTATION </h1> 

The students,professors and the secretaries will connect to the system with SSO (SAML Protocol) with their credentials from the universities. In the development period, I use Auth0 as the Identity Provider. In the production stage, the goal is to replace Auth0 with the identity providers of the universities that will use the system.

How to use it:

In the [ssoauth.js](https://github.com/eellak/gsoc2019-tms/blob/master/backend/ssoauth.js) configure the [passport](http://www.passportjs.org/packages/passport-saml-too/) SamlStrategy with fields : 
 
- path: 
- entryPoint: The entry url of the saml identity provider
- issuer: 
- cert: 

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