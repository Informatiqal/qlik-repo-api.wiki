# Custom properties

When updating custom properties the values should be provided in `name=value` format.

For example if in QMC there is a custom property named `Department` and the values for it are `Sales`, and `Development`. Then if we have to add these values to a Stream (for example) the code will be:

```javascript
const myStream = await repoApi.streams.get({ id: "stream-id" });

await myStream.update({
  customProperties: ["Department=Sales", "Department=Development"],
});
```

We can add multiple custom properties in the same request/update and they should follow the same pattern.

## Appending values

By default `qlik-repo-api` will overwrite the existing custom properties with the provided ones. The `update()` method accepts optional `options` object where we can control if the values should be overwritten (default) or added/appended to the existing ones.

If we use the example above and add another value to the `Department` custom property - `Procurement`. If we want to add this new value to the same stream but keep the existing values then we can use the following code:

```javascript
const myStream = await repoApi.streams.get({ id: "stream-id" });

await myStream.update(
  {
    customProperties: ["Department=Procurement"],
  },
  {
    appendCustomProps: true,
  }
);
```

Just to mention that appending will first check the existing custom properties values and will add/append only the new ones. So if we provide values that already exists `qlik-repo-api` will ignore them.
