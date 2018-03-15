When you use http and try to deploy to firebase, the calls to http won't work.

Solution: go to the http location, copy the content, and make a new file in your project with that content. Then, link to that file instead of the http request.

Another possible solution is to make a proxy, but that's way more complicated.
