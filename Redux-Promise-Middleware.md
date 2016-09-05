> https://github.com/peter-mouland/react-lego/compare/redux...redux-promised

This was an important feature to add for me as without it the data-request solution we either to request all data before the server starts or forget data-driven pages on the server and only render them client side.

With the promise middleware we able to allow components to let the server know what data is required using the existing Redux actions.

I built this solution after reading this [excellent article from Smashing Magazine](https://www.smashingmagazine.com/2016/03/server-side-rendering-react-node-express/)
as well as this [blog post on Medium by Milo Mordaunt](https://medium.com/front-end-developers/handcrafting-an-isomorphic-redux-application-with-love-40ada4468af4#.zeh2drhox)
 
## Steps : 

  * Hook Express into Redux
  * Check if the component required needs data
  * fetch only the data that is needed,
  * wait for the promise to finish
  * render the hydrated page on the server
  * send the page and the initial data to the client

A 'timeout' limit has also been set, which means if the server takes too long, the app is rendered without the data and instead fetched on the client.

### Hook Express into Redux

When setting up the server, we need to get the data before executing `next()`.  This can easily be done within a promise or callback once the data has been fetched.  It's getting the correct data that is the interesting part.

### Check if the component required needs data

React-lego uses a [static property called `needs`](https://github.com/peter-mouland/react-lego/compare/redux...redux-promised#diff-3e024409e99c34490ada742371afd560R16) which is set to the redux-action which will fetch the data that the component _needs_.  Later, we can use this within our server code to check for this property and execute the action.

```js
// fetchComponentData.js

export default function fetchComponentData(dispatch, components, params) {
  const componentsWithNeeds = [];
  const needs = components.reduce((prev, current) => {
    const wrapper = current.WrappedComponent;
    if (current.needs) {
      componentsWithNeeds.push(wrapper ? wrapper.name : current.name);
    }
    return current ? (current.needs || []).concat(prev) : prev;
  }, []);
  return Promise.all(needs.map(need => dispatch(need(params))));
}
```
