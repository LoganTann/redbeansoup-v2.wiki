## 2022-07-03

### Sessions - the basics

A session system is just a key-value array stored in the server side.

Therefore, it's the perfect place to store sensitive data, such as storing the current user's permissions one it is connected.

Other peoples are using a JSON Web Token instead of sessions, but unless sessions, JWT are not made to store data that the user is not supposed to see, only to prove the authenticity of a data and prevent unauthorized edit.

But how to know which array is the one of the current user ? It's simple, the user should just store in its side a unique identifier.

Using an auto-increment number (1, 2, 3...) is not safe. If I have the session id "4", I immediately know there is a user with id "3" and I can potentially connect as if i'm that user. A solution is to create a unique id generator, in which the result can't be predictable, such as "oZg4VRbyqq".

For this, I used Nanoid (https://deno.land/x/nanoid@v3.0.0) which is a lighter solution than uuid.

To let the user store its unique id, I send it a cookie with my backend framework (deno aqua).

I had a problem with aqua framework not able to read cookies. I created an issue ticket, and it got fixed in less than an hour : https://github.com/l2ig/aqua/issues/96 

It's rare to see maintainers that are that reactive :D
