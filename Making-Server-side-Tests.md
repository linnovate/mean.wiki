# Server Side Tests
## Routes and Controllers
To test routes and controllers together it's necessary to issue requests and read the responses.

Currently using [SuperTest](https://github.com/visionmedia/supertest), some examples will follow soon.

## Mocking Modules
Using [Proxyquire](https://github.com/thlorenz/proxyquire) allows you to mock just part of a module. Anything unmocked will behave as normal.  However, it only works if you're directly **require** the file you want to mock for.

Testing with a request through SuperTest, it may not be possible to mock because it's communicating with a different instance of the code.