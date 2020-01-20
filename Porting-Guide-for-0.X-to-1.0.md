**NOTE:** There are some key changes between the 0.x.x releases and the 1.0.0 release. This document is designed to show all of the changes, but it may not be comprehensive. It will be a working document, and any issues encountered will be added to this document.

If you are having issues implementing or porting a certain component and need help, feel free to message me on the [NHS Service Manual Slack](https://join.slack.com/t/nhs-service-manual/shared_invite/enQtNTIyOTEyNjU3NDkyLTk4NDQ3YzkwYzk1Njk5YjAxYTI5YTVkZmUxMGQ0ZjA3NjMyM2ZkNjBlMWMxODVjZjYzNzg1ZmU4MWY1NmE2YzE), or email me directly at thomas.judd-cooper1@nhs.net.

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

## Components

### ActionLink

The `openInNewWindow` prop has been removed in favour of the standard `target="_blank"` property supplied to anchor elements.

### Breadcrumb

The `ariaLabel` prop has been removed in favour of supplying the `aria-label` prop directly to the `Breadcrumb` element. The `aria-label` property also now has a default value of `"Breadcrumb"`.

#### Breadcrumb.Back

The Breadcrumb element now has a `Back` sub-component, implementing the mobile-only backlink used for smaller viewports in the Breadcrumb element.

### CareCard

The CareCard element has been split into two more components, offering greater control over the individual components within the CareCard. These are `CareCard.Heading` and `CareCard.Content`.

#### CareCard.Heading and CareCard.Content

```jsx
import { CareCard } from "nhsuk-react-components";

const OldCareCard = () => (
    <CareCard type="non-urgent" heading="CareCard Heading">
        <p>CareCard Content</p>
    </CareCard>
);

const NewCareCard = () => (
    <CareCard type="non-urgent">
        <CareCard.Heading>CareCard Heading</CareCard.Heading>
        <CareCard.Content>
            <p>CareCard Content</p>
        </CareCard.Content>
    </CareCard>
);
```

### Checkboxes

The checkboxes are no longer coupled with the Form component, and can now operate completely independently. As such, direct imports will need to be updated.

```jsx
// Old
import { Checkboxes } from "nhsuk-react-components/lib/form";

// New
import { Checkboxes } from "nhsuk-react-components/lib/checkboxes";
```

The `label` and `hint` props have been removed from the `Checkboxes` element. It is recommended to use the `Hint` and `Label` components directly around or inside the component instead, as it grants more control over each element. The previous implementation of the `label` and `hint` worked by doing this behind the scenes.

```jsx
import { Checkboxes, Hint, Label } from "nhsuk-react-components";

// Old
const OldCheckboxes = () => (
    <Checkboxes label="Checkboxes Label" hint="Checkboxes Hint">
        <Checkboxes.Box>1</Checkboxes.Box>
        <Checkboxes.Box>2</Checkboxes.Box>
        <Checkboxes.Box>3</Checkboxes.Box>
    </Checkboxes>
);

// New
const NewCheckboxes = () => ( 
    <>
    <Label>Checkboxes Label</Label>
    <Hint>Checkboxes Hint</Hint>
    <Checkboxes>
        <Checkboxes.Box>1</Checkboxes.Box>
        <Checkboxes.Box>2</Checkboxes.Box>
        <Checkboxes.Box>3</Checkboxes.Box>
    </Checkboxes>
    </>
);

