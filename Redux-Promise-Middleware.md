> https://github.com/peter-mouland/react-lego/compare/redux...redux-promised

This was an important feature to add, as without it, we would either fetch data on the server that may not be needed or we would have to forget about data-driven pages on the server and leave rendering to the client.

With the promise middleware, components can inform the server about what data is required using existing Redux actions.

This solution was built after reading this [excellent article from Smashing Magazine](https://www.smashingmagazine.com/2016/03/server-side-rendering-react-node-express/)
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

  // check if we have a component which needs data
  const needs = components.reduce((prev, current) => {
    const wrapper = current.WrappedComponent;
    if (current.needs) {
      componentsWithNeeds.push(wrapper ? wrapper.name : current.name);
    }
    return current ? (current.needs || []).concat(prev) : prev;
  }, []);

  // wait for the fetch-promise to finish
  return Promise.all(needs.map(need => dispatch(need(params))));
}
```

The above code is using `wrappedComponent` property as we expect `connect` from Redux to be used.

### Render the hydrated page on the server

The above code make clever use of the stores dispatch method.  This ensures that the store is updated with the new data once the all promises are complete.  This allows us to then `getState()` of our store on the server and set our `initialContent`.

```js
// set-router-context.js

const store = configureStore();
const setContext = () => {
   const InitialComponent = (
     <Provider store={store}>
       <RouterContext {...renderProps} />
     </Provider>
   );
   res.initialState = store.getState(); // eslint-disable-line
   res.routerContext = res.renderPageToString(InitialComponent); // eslint-disable-line
   next();
};

fetchComponentData(store.dispatch, renderProps.components, renderProps.params)
   .then(setContext)
```