# Methods usage

## List of all methods and parameters can be found at the [developer documentation](https://informatiqal.github.io/qlik-repo-api/modules.html) site

---

### Single object

When possible `qlik-repo-api` will allow calling methods on returned objects. For example:

```javascript
const singleApp = await repoApi.apps.get({ id: "some-app-id" });
```

The above code will return data for a single app. Then the variable `singleApp` will have the app methods exposed.

![Single app methods](images/image1.png)

All metadata is under the `details`

![Single app data](images/image2.png)

And (for example) if we want to delete the selected app then we have to simply call the `remove` method (without providing anything else)

```javascript
await singleApp.remove();
```

The other methods will require some specific, for the Qlik object parameters. But `qlik-repo-api` will let you know what params are allowed and if they are optional (ending with `?`) or not.

In the below example is the application `update` method. As we can see all params are optional (`customProperties` as well). Which means that we can provide any combination of them. If the method is called with an empty object (`{}`) then app will still be updated but with the already existing values (the last modify timestamp will be updated automatically by Qlik)

![Single app data](images/image3.png)

The response, after the update is performed, will be the actual response meta data from Qlik. But also the original app variable (`singleApp` in our case) will also be updated with the new values.

### Multiple objects

When working with multiple returned objects the the object specific methods will be exposed on each element.

For example if we want to operate on multiple apps first we have to get the list using `getFilter` method:

```javascript
const filterApp = await repoApi.apps.getFilter({
  filter: `name sw 'License'`,
});
```

Once we have the apps list we can call method on a single app like this:

![Single app data](images/image4.png)

And if we want to perform operation on all returned apps we can loop through the `filterApp` list:

```javascript
// delete all apps from filter
await Promise.all(filterApp.map((app) => app.remove()));
```
