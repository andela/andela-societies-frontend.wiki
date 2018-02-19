# PR format
PRs should adhere to the following format.
```
Resolves #<issue number>
Description (what problem you're fixing)
Fix (what you did to fix it)
How to manually test (describe how to test your PR)
```

## Example
```
Resolves #3550

Description:
Remove these two Meteor packages, to help remove Blaze dependency
juliancwirko:s-alert
juliancwirko:s-alert-stackslide

Fix:
Pulled in the npm package for juliancwirko:s-alert. https://www.npmjs.com/package/react-s-alert

How to test
Make sure alerts are the same as before.
```