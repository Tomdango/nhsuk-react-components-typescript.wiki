There are some key changes between the 0.x.x releases and the 1.0.0 release.

# Styles

Styles are **no longer coupled in this repository**. Including the styles added much more complexity and increased the risk of diverging from the original framework kit.

Because of this, there is no longer a direct dependency on the `nhsuk-frontend` package, and it is now a peer dependency.

## Sass Imports

If you have used sass imports for each component, you can easily switch the imports to use the `nhsuk-frontend` package.

```scss
# 0.x Versions
@import "~nhsuk-react-components/styles/action-link";



# 1.x Versions
# Make sure you've imported the all.scss stylesheet - you only need to do this once.
# @import "~nhsuk-frontend/packages/core/all.scss";

@import "~nhsuk-frontend/packages/components/action-link/action-link";
```