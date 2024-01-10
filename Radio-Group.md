# Radio Group

## Overview

The `RadioGroup` component is a React component designed for rendering a group of radio buttons, allowing users to select a single option from a set. It manages the state of the selected option and provides callback functionality for when the selection changes. This component is ideal for forms and surveys where a single choice is required from multiple options.

## Installation

To use the `RadioGroup` component, you'll need to import it into your React project:

```jsx
const { RadioGroup } = window.$_gooee.framework;
```

## Usage

The `RadioGroup` component is used to display a set of radio buttons defined by the `options` prop. It manages the selection state and provides a callback function for when the selected option changes.

## Props

The `RadioGroup` component accepts the following props:

- `style`: CSS styles to apply to the group.
- `onSelectionChanged`: Callback function to be called when the selection changes. It receives the value of the selected option.
- `selected`: The value of the currently selected option.
- `options`: An array of objects representing each radio button option. Each object should have a `value` and `label`.

## Functionalities

- **State Management**: Manages the selected state of the radio buttons internally.
- **Custom Styling**: Allows custom styling via the `style` prop.
- **Dynamic Rendering**: Renders radio buttons based on the `options` prop.
- **Callback Function**: Calls the `onSelectionChanged` function with the value of the selected option.

## Example

```jsx
const options = [
    { value: 'option1', label: 'Option 1' },
    { value: 'option2', label: 'Option 2' },
    // Add more options here
];

<RadioGroup
    options={options}
    selected='option1'
    onSelectionChanged={(value) => console.log(value)}
/>
```

## Styling

The component uses the following CSS classes:
- `form-radio-group`: The container for the group of radio buttons.
- `form-radio`: Applied to each radio button within the group.
- `form-radio-label`: Applied to the label of each radio button.

You can apply custom styles and classes to adjust the appearance as needed.

## Contributing

Contributions to improve the `RadioGroup` component are welcomed. Follow the project's contribution guidelines for submitting bug fixes, feature requests, or enhancements.