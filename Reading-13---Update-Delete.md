Forms! Embed data in the HTTP request object that gets sent to servers.

GET - put the request right in the URL. Easy, often bookmarkable

POST - allows more data, plus that data is invisible to the user unless they're specifically looking for it.

format for both is key=value&key2=value2

Security with forms:

XSS - injecting scripts into the client side of the site to hit other users of the website

CSRF - injecting scripts into the client site to get admin or similar privelages on the server

Form elements:

- mostly familiar with this stuff except:
 enctype - dictates how the data's being encoded when sent to the server. enctype="multipart/form-data" is for a file
  