# Example usage of connect-auth with connect to authenticate a site using facebook

Connect-auth is *deliberately* un-opinionated about how you build authentication/authorization into your site, so it merely provides functional primitives 'out-of-the-box'.  This appears to be causing confusion :) 

To reduce the confusion, here is a basic (although quite thorough) example of a middleware implementation built atop connect-auth that supports both routes that *require* authentication (and re-direct to an un-authenticated page warning), pages that require authentication (and will attempt to perform that authentication) and pages that require no authentication.

In reality you would not specify all this code in the same module/file, but I have done for clarity.

        var  connect = require('connect')
           , auth= require('connect-auth')
           , url= require('url');

        var fbId= "abdddeeree4354fdsdfs4";
        var fbSecret= "f53a25cf96e19743fdcd189307bf47ac";
        var fbCallbackAddress= "http://yourtesthost/auth/facebook_callback"


        var specialPaths = {
            loginFailure: "/loginFailed"
          , accessDenied: "/accessDenied"
          , secret: "/secret"
          , login: "/login"
          , logout: "/logout"
          , justLoggedIn: "/justLoggedIn"
        };

        var authenticatedRoutes= {
              "/login": {authenticate: true }
            , "/justLoggedIn": {authenticate: true }
            , "/secret": {authenticate: false }
        };

        function redirect(req, res, location) {
          res.writeHead(303, { 'Location': location });
          res.end('');
        }

        // To demonstrate a middleware-type approach, provide an example one
        var example_auth_middleware= function() {
          return function(req, res, next) {
            var urlp= url.parse(req.url, true)
            var path= urlp.pathname;
            if( path ==   specialPaths.logout ) {
              req.logout();
              next();
            }
            else {
              if( authenticatedRoutes[path] ) {
                if( authenticatedRoutes[path].authenticate && authenticatedRoutes[path].authenticate === true ) {
                  req.authenticate(['facebook'], function(error, authenticated){
                    if( authenticated === true ) {
                      if( req.getAuthDetails().__performingAuthentication ) {
                        redirect( req, res, specialPaths.justLoggedIn );
                      } else {
                        next();
                      }
                      delete req.getAuthDetails().__performingAuthentication;
                    }
                    else if( authenticated === false ) {
                      delete req.getAuthDetails().__performingAuthentication;
                      redirect( req, res, specialPaths.loginFailure );
                    }
                    else {
                      req.getAuthDetails().__performingAuthentication= true;
                    }
                  })
                } else {
                  if( req.isAuthenticated() ) {
                    next();
                  } else {
                    redirect( req, res, specialPaths.accessDenied );
                  }
                }
              } else {
                next();
              }
            }
          }
        };

        // Define our pages
        // a 'Home page' 
        // a 'Failed login page'
        // a 'Logout page'
        // a 'Secrets page' (requires authentication (but won't attempt to authenticate) )
        function routes(app) {
          app.get(specialPaths.secret, function(req, res, params) {
            res.writeHead(200, {'Content-Type': 'text/html'})
            res.end("HERE BE UNICORNS... Special Secret unicorns.")
          });
          app.get(specialPaths.accessDenied, function(req, res, params) {
            res.writeHead(403, {'Content-Type': 'text/html'})
            res.end("Oh-No-You-Didn't! You are not authenticated, be-gone.")
          });
          app.get(specialPaths.login, function(req, res, params) {
            redirect( req, res, "/" );
          }); 
          app.get(specialPaths.loginFailure, function(req, res, params) {
            res.end("<html><body>Facebook no like you :( Please <a href='/login'>Try again!</a> </body></html>")
          }); 
          app.get(specialPaths.justLoggedIn, function(req, res, params) {
            console.log("Someone just logged in for the first time.. account management time? ")
            redirect( req, res, "/" );
          }); 

          app.get(/.*/, function(req, res, params) {
            res.writeHead(200, {'Content-Type': 'text/html'})
            if( req.isAuthenticated() ) {
              res.end("<html><body>Congratulations, you have logged on, like a good-un! <a href='/logout'>Logout</a><br /> <a href='/secret'>Shhh! Secrets</a></body></html>")
            }
            else {
              res.end("<html><body>Please <a href='/login'>Login</a> <br /> <a href='/secret'>Shhh! Secrets</a></body></html>")
            }
          })
        }

        var server= connect.createServer(connect.cookieParser()
                                       , connect.session({secret: 'FlurbleGurgleBurgle', store: new connect.session.MemoryStore({ reapInterval: -1 }) })
                                       , auth( auth.Facebook({appId : fbId, appSecret: fbSecret, scope: "email", callback: fbCallbackAddress}) )
                                       , example_auth_middleware()
                                       , connect.router(routes));
        server.listen(80);


Ps.  I recommend using expressjs.com for writing sites, as the integration of whether you apply your middleware or not, can be *much* neater. (ExpressJs sits on top of connect so the connect-auth 'middleware' is fully compatible)
Pps. The facebook 'failed authentication' use-case above will only work with connect-auth versions above 0.3 (or builds containing commit 72945619b1f6b5a047248f6d41315d996c053e02 ) 