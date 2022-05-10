# Deploy App
## Build
Node backend and React frontend are served in the same domain, so when we deploy, Node API will handle all the request including the React App. To do that we include the following code in the Index.js file:

`app.use(express.static(path.resolve(__dirname, '../client/build')));`

`app.get('*', (req, res) => {
    res.sendFile(path.resolve(__dirname, '../client/build', 'index.html'));
});`
