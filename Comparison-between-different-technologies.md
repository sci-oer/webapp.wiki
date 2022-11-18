
Database 

MongoDB v/s MySql v/s Redis 

MySQL 
1.) MySQL is the most famous database 
2.) Has a structure and the data induced must also be structured 
3.) Asset of data linking 
4.) Scaled vertically 



Non-SQL
1.)high level of security 
2.) the ability to bypass hardware restrictions.
3.) Scaled horizontally ( we can add more servers )
4.) Can be used for large and changing database 

MongoDB
1.)JSON-like documents and a database schema
2.)Has a lot of data-types in which we can store data 
3.)Has indexing to enhance performance 
4.) Provides scalability by adding nodes via scripts 
5.)  The most popular 
6.) JS best supports MongoDB
7.) Has a NPM package called Mongoose that can help in dealing with database 
8.)Services like Mlab and Atlas provide you with a database in the cloud and take care of all the security and optimization configuration stuff

Redis
1.) key-value pair 
2.) restriction is that we can only store it in a specific data structure 
3.)This makes it very fast, but not the most reliable.
4.) Redis flushes all data to disk, but if the server crashes between adding new information and saving it to disk, the data will be lost
5.) Usually used for cache management 


Frontend

Angular v/s React v/s 

Angular
1.) It is open source 
2.) 2- way Data binding which allows them to listen for events and update values simultaneously between parent and child components
3.) Offers highly testable and reusable components
4.) Learning curve is long with knowledge about Typescript and decorators essential 
5.) File sizes are relatively larger and not beginner friendly . 
6.) Offers dependancy injection 



React
1.) Reusable components ( Debuging is easy ) . 
2.)It is lightweight, has better community support, and offers an easier learning curve.
3.)React library works harmoniously with state management, routing, or API integrations.
4.)The framework’s one-way data binding is a unidirectional flow of data that helps developers nest.
5.) Makes use of a virtual DOM, and hence, integration with any application is more straightforward.*
6.) Most Popular - That means easy to find resources and solutions 
7.) Developer tools extension for chrome and Firefox .
8.) But it only handles the view layer. 
9.) Can write components without classes . 


React is the one of the most popular JS frameworks . It’s easy to follow and learn and has a simple design . It is a Javascript based library . It is best to build a interactive web app while Angular is mostly used for complex apps . It is best for the web-apps with recurring variable data . 
*= Document Object Model is a graph that represents a user’s current browser view . 

ServeSide Frameworks 

ExpressJS v/s Django v/s Deno 

ExpressJS 
1.) Is the de-facto standard JS  server side framework .
2.) Part of the MEAN stack with mongo and angularJS . 
3.) Express also offers robust routing . 
4.)Express is the complete Application framework with, e.g., middleware, routing, template.
5.)A robust Application User Interface(API) means a more streamlined form of client-to-server requests and visible user interactions
6.)High performance- multiple operations are executed independently of each other using asynchronous programming
7.)Better content negotiation- this helps in better communication between the client and server by providing HTTP headers to URLs, which fetch the exact information for the users/client-side. 


Django 
1.)Works best with Python  . 
2.) Django includes all the tools required for large scale development , so there’s no need of 3rd party plug-ins but it makes a small project bloated 
3.)Express supplies a thin layer of primary web application characteristics and is easy to create a vigorous API with the assistance of different HTTP services and middleware accessible.
4.)minimal, flexible and well-suited for development on Node.js.


Deno 
1.) Works best with Typescript , WebAssembly and JS apps  . 
2.)This framework has the ability to get modules from third-party platforms, including GitHub, through its built-in functions.


Next.JS
1.) high level Web Framework on top of React and Node.js
2.)Next.js offers both Server-Rendered and Static Web sites for Web, Desktop, and Mobile devices.
3.) Best for server-side rendering 
4.) Next.js also offers automatic code splitting and filesystem-based routing
5.) It also supports easy-to-use data fetching and built-in CSS support

According to Github , Express is the most popular framework followed by Next , we can use with er of them . But if we want server side rendering then it is best to go with Next.js otherwise Express works best . 



CSS Styling 

Tailwind CSS v/s bootstrap v/s 

BootStrap
1.) Rapid Prototyping . 
2.)This framework is built in HTML, SASS, and JavaScript
3.)Bootstrap offers lots of examples and a pre-set layout to get you started with.
4.)With Bootstrap, the developers can easily stitch different components together and layouts to create a new and impressive page design
5.)Bootstrap even thou has a lot of features but it is heavy to implement . 
6.) It’s distinct look is overused by the developers . 
7.) It’s very specific design and look are hard to override in case of a different style . 

TailWind CSS
1.)
2.)It does come with pre-defined components . It operates on lower level and offers a set of CSS helper classes . 
3.)Comes with a menu of predesigned widgets to build your site with
4.) Doesn’t impose design decisions . 
5.) With Tailwind CSS, users can cut down on having to name too many classes. It comes with common utility patterns to deal with standard requirements: specifying and organizing classes, cascading classes, etc . 
6.) The custom components that we create can be reused throughout the projects . 
7.) It has a steep learning curve . 


Bulma
1.)It is Open-source  . 
2.) It comes with an impressive range of built-in features that facilitate faster turnaround and minimal CSS coding by hand
3.)Bulma has been highly adopted within the Laravel community
4.)This framework has a  built-in HTML, SASS CSS prospector, and CSS flexbox
5.) It’s simple
6.) Bulma doesn’t include JavaScript features , it’s CSS-only . 
7.)it’s not as complete when it comes to accessibility and other enterprise-grade features.


Authentication Methods 

Basic HTTP v/s Token based v/s Third party access (OAuth)

Basic HTTP Authentication 
1.) It is a simple authentication method for the client to provide a username and a password when making a request.
2.) It does require cookies and sessions  . 
3.) Working :- Username and password are concatenated into a single string: username:password
			This string is encoded with Base64
			The Basic keyword is put before this encoded value
4.) The username and password are sent with every request, potentially exposing them . 
5.) There is no way to log out the user using Basic auth
6.) This method is stateless, so the client must supply the credentials with each and every request


Token Based 
1.) One of the best authentication tools for single page applications 
2.) Mostly implemented by JWT (JSON web token )
3.) On receiving the credentials from client the server validates the credentials and generates a signed JWT which contains the user information
4.) It consists of 3 parts :- Header (containing type of token and hashing algorithm ),
					-Payload (contains the claims)
					- Signature (which is usually a SHA-256 combination ) 
5.) We need to make extra arrangement to mitigate  XSS attacks 
6.) Working :- The server recieves the credentials from the clients and generated a signed JWT which is stateless and contains user information . On subsequent request the token will be passed to server and gets verified(decoded) in the server. The token can be maintained at client side in local storage, session storage or even in cookies.

Third Party Access (OAuth / Open ID)
1.)  OAuth is a protocol that allows an application to authenticate against server as a user.
2.) It works by allowing a token to be issued by Identity provider to these third party applications, with the approval of user.The client can use the resources on behalf of it . 
3.) It is also used for SSO (single sign on ) 
4.) Easier and faster log in flows since there's no need to create and remember a username or password
5.) Improved Security . In case of a security breach, no third-party damage will occur, as the authentication is passwordless
6.) Working :- Whenever we want to login in any website , the option “login with Google “ is this and it redirects to the google login . Once verified we can go back to the original website. . 
7.) The application now depends on another app, outside of your control. If the OpenID system is down, users won't be able to log in



