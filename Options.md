# Options

Some methods (mostly `update` ones) accepts second parameter - `options`. This object parameter values are usually specific for the method. With one exclusion - `custom properties` and `tags`.

When updating custom props and tags we can provide the values in the main object parameter. The default behavior is to completely replace the existing cp/tags values with the ones provided in the main object parameter.

This behavior can be changed/controlled via `customPropertyOperations` and `tagOperations` options. Both options can be set to:

- `add` - append the provided values to the existing ones
- `remove` - remove the provided value from the existing ones. No errors will be thrown if the the provided value do not exists in the entity data
- `set` - replaces the existing values with the ones provided

Examples:

- `add`

  ```javascript
  const updateUserTagSetAdd = await newUser.update(
    {
      tags: ["tag-1", "tag-2"],
    },
    {
      tagOperations: "add",
    }
  );
  ```

- `remove`

  ```javascript
  const updateUserTagSetRemove = await newUser.update(
    {
      tags: ["some-tag-to-remove"],
    },
    {
      tagOperations: "remove",
    }
  );
  ```

- `set`

  ```javascript
  const updateUserTagSet = await newUser.update(
    {
      tags: ["some-tag", "some-tag-1"],
    },
    {
      tagOperations: "set",
    }
  );
  ```
