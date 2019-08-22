<h1> SSO DOCUMENTATION </h1> 

The students,professors and the secretaries will connect to the system with SSO (SAML Protocol) with their credentials from the universities. In the development period, I use Auth0 as the Identity Provider. In the production stage, the goal is to replace Auth0 with the identity providers of the universities that will use the system.

How to use it:

In the [ssoauth.js](https://github.com/eellak/gsoc2019-tms/blob/master/backend/ssoauth.js) configure the [passport](http://www.passportjs.org/packages/passport-saml-too/) SamlStrategy with <b>Config parameters</b> : 

- <b>callbackUrl</b>: full <code>callbackUrl</code> (overrides path/protocol if supplied) 
- <b>path</b>: path to callback; will be combined with protocol and server host information to construct callback url if 
 _callbackUrl_ is not specified (default: <code>/saml/consume</code>)
- <b>protocol</b>: protocol for <code>callback</code>; will be combined with path and server host information to construct callback url if <code>callbackUrl</code> is not specified (default: http://)
- <b>host</b>: host for callback; will be combined with path and protocol to construct callback url if <code>callbackUrl</code> is not specified (default: localhost)
- <b>entryPoint</b>: The identity provider entrypoint (is required to be spec-compliant when the request is signed)
- <b>issuer</b>: issuer string to supply to identity provider
- <b>cert</b>: the IDP's public signing certificate used to validate the signatures of the incoming SAML Responses
- <b>decryptionPvk</b>: optional private key that will be used to attempt to decrypt any encrypted assertions that are received
-<b>signatureAlgorithm</b>: optionally set the signature algorithm for signing requests, valid values are 'sha1' (default), 'sha256', or 'sha512'

To see all the config parameters click [here](https://github.com/bergie/passport-saml)

**Example:** 

```
 passport.use(new SamlStrategy(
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
```


<h3>Provide the authentication callback</h3>

You need to provide a route corresponding to the <b>path</b> configuration parameter given to the strategy:
The authentication callback must be invoked after the <b>body-parser</b> middlerware.

```
const bodyParser = require('body-parser');
app.post('/login/callback',
  bodyParser.urlencoded({ extended: false }),
  passport.authenticate('saml', { failureRedirect: '/', failureFlash: true }),
  function(req, res) {
    res.redirect('/');
  }
);
``` 

<h3>Authenticate requests</h3>

Use passport.authenticate(), specifying `saml` as the strategy:

```
app.get('/login',
  passport.authenticate('saml', { failureRedirect: '/', failureFlash: true }),
  function(req, res) {
    res.redirect('/');
  }
);
```
or, if you wish to add or override query string parameters:

```
app.get('/login',
  passport.authenticate('saml', { additionalParams: { 'username': 'user@domain.com' }}),
  function(req, res) {
    res.redirect('/');
  }
);
```

In the [SSO_login.js](../../blob/master/backend/routes/SSO_login.js) we handle the SAML response from the identity provider and authorize the user by creating a jwt token.

Example usage:

```
passport.use(new SamlStrategy({
    
    path: '/SSO/login/callback',
    entryPoint: 'https://dev-i5mfll-2.auth0.com/samlp/ISe3r0XrgUoKgchkvExvSPlqGecxhN67',
    issuer: 'urn:dev-i5mfll-2.auth0.com',
    logoutUrl: 'http://localhost:3000/SSO/logout/callback' , 
    acceptedClockSkewMs: 2000

    },
    function(profile, done) {
        if (!profile["http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress"]) {
            return done(new Error("No email found"), null);
        }
        process.nextTick(function() {
            // search user by email
            findByEmail(profile["http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress"], function(err, user) {
                 if (err) {
                    return done(err);
                }
                 if (!user) { // user sign in for first time , so create him in database
                    let name_lastname= profile["http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name"].split(" ");
                    let name = name_lastname[0];
                    let lastname=name_lastname[1];
                     const user = new User({
                        _id: new mongoose.Types.ObjectId(),
                        email: profile["http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress"],
                        role: profile["http://schemas.auth0.com/roles"],
                        name: name,
                        lastname:lastname ,
                        university : this.university
                     });
                    user
                    .save()
                 return done(null, user);
                }                
                return done(null, user);
            })
            
        });
    }
));
```

<h3> Integration with universities Identity Providers  </h3>

In order to replace Auth0 and integrate an indentity provider of a university you should configure the SamlStrategy in [ssoauth.js](https://github.com/eellak/gsoc2019-tms/blob/master/backend/ssoauth.js) by putting the proper path and configuring the options mentioned above. You should also get these field from the Saml response:

- email - Email of user
- name  - Name of user
- lastname - Lastname of user
- role -  Role of user : (student,professor,secretariat)
- university - University of user. 