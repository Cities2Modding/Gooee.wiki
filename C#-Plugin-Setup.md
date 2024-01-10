# Integration with `IGooeePluginWithControllers`

## Overview

This documentation outlines the process of integrating a custom plugin, `ExamplePlugin`, with the `IGooeePluginWithControllers` interface. This interface allows the plugin to interact with controllers, managing various aspects of application state and behavior.

## Defining the ExamplePlugin Class

The `ExamplePlugin` class is a C# class that implements the `IGooeePluginWithControllers` interface. Here's a breakdown of its structure and components:

### Namespace and Dependencies

Ensure that your class file includes the necessary namespaces. Specifically, you'll need access to the `IGooeePluginWithControllers` interface and any relevant controller types.


### Class Attributes

- `[ControllerTypes(typeof(ExampleController))]`: This attribute indicates the types of controllers that the plugin will interact with. Replace `ExampleController` with the actual controller types used by your plugin.

### Class Implementation

```csharp
public class ExamplePlugin : IGooeePluginWithControllers
{
    // Name of the plugin
    public string Name => "Example";

    // Location of the JavaScript resource for UI components
    public string ScriptResource => "Gooee.Example.Resources.ui.js";

    // Location of the CSS resource for styling (if any)
    public string StyleResource => null;

    // Array of controllers managed by this plugin
    public IController[] Controllers { get; set; }
}
```

## Key Components

- `Name`: A string property representing the name of the plugin. This should be unique within the context of your application.
- `ScriptResource`: The path to the JavaScript file that contains the UI components of your plugin. Ensure this file is correctly bundled and accessible at runtime.
- `StyleResource`: The path to a CSS file for styling your plugin's components. If no styling is required, this can be `null`.
- `Controllers`: An array of `IController` objects that the plugin will manage. These controllers handle application logic, state management, and interaction with other components and services.

## Integration Steps

1. **Define the Plugin Class**: Implement the `IGooeePluginWithControllers` interface in your `ExamplePlugin` class as shown above.

2. **Specify Controllers**: Use the `[ControllerTypes]` attribute to define the controllers that your plugin will interact with.

3. **Set Script and Style Resources**: Provide paths to your JavaScript and CSS files. Ensure these resources are properly included in your project and are accessible at runtime.

4. **Deploy the Plugin**: Include your plugin class in the application's plugin registration process, ensuring it is recognized and loaded by the framework.

## Testing and Validation

- **Test Functionality**: Thoroughly test the plugin to ensure that it correctly interacts with the defined controllers and that UI components behave as expected.
- **Validate Resources**: Check that all script and style resources are loading correctly and are not causing any conflicts.
- **Debug and Troubleshoot**: Use debugging tools to diagnose and fix any issues related to plugin integration, controller interactions, or resource loading.

## Best Practices

- **Modular Design**: Keep your plugin's responsibilities focused and modular. Avoid overly complex plugins that are difficult to maintain.
- **Clear Naming Conventions**: Use clear and descriptive names for your plugin and resources to improve maintainability and understandability.
- **Documentation**: Document your plugin's functionality, especially the roles and responsibilities of its controllers.