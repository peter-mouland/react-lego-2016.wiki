This was an important feature to add for me as without it the data-request solution we either to request all data before the server starts or forget data-driven pages on the server and only render them client side.

With the promise middleware we able to allow components to let the server know what data is required using the existing Redux actions.
 
## Steps : 

  * hook express into Redux
  * Check if the component required needs data
  * fetch only the data that is needed,
  * wait for the promise to finish
  * render the hydrated page on the server
  * send the page and the initial data to the client

A 'timeout' limit has also been set, which means if the server takes too long, the app is rendered without the data and instead fetched on the client.

I built this sollution after reading this [excellent article from Smashing Magazine](https://www.smashingmagazine.com/2016/03/server-side-rendering-react-node-express/)
as well as this [blog post on Medium by Milo Mordaunt](https://medium.com/front-end-developers/handcrafting-an-isomorphic-redux-application-with-love-40ada4468af4#.zeh2drhox)