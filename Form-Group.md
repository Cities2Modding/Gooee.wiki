# Form Group

## Overview

The `FormGroup` component is a React component designed to group together elements within a form, such as input fields, labels, and other form controls. It helps in organizing form fields for better visual structure and accessibility. This component is particularly useful for creating structured and visually coherent forms.

## Installation

To incorporate the `FormGroup` component into your React project, import it as follows:

```jsx
const { FormGroup } = window.$_gooee.framework;
```

## Usage

The `FormGroup` component is used to wrap one or more form controls along with their labels, providing a structured layout. It is typically used in forms to group related items together, enhancing both usability and aesthetics.

## Props

The `FormGroup` component accepts the following props:

- `children`: The form elements to be included in the group, such as input fields, buttons, etc.
- `className`: Additional CSS class names to apply to the form group container.
- `style`: CSS styles to apply to the form group container.
- `label`: An optional label for the form group. If provided, it will be displayed above the children elements.

## Functionalities

- **Grouping Form Elements**: Provides a container for grouping related form elements.
- **Custom Styling**: Can be styled using the `className` and `style` props.
- **Optional Label**: Supports an optional label to describe the grouped form elements.

## Styling

The component uses the `form-group` class as its base, which can be extended or overridden with additional classes passed through the `className` prop. Inline styles can also be applied using the `style` prop.

## Example

### Basic FormGroup Usage

```jsx
<FormGroup label="Email">
    <TextBox type="email" />
</FormGroup>
```

### FormGroup with Multiple Elements

```jsx
<FormGroup className="custom-form-group" style={{ margin: '10px' }} label="Credentials">
    <TextBox />
    <TextBox type="password" />
</FormGroup>
```

## Contributing

Contributions to improve the `FormGroup` component are welcomed. Follow the project's contribution guidelines for submitting bug fixes, feature requests, or enhancements.