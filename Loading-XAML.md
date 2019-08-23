In Ultimate UI you can load XAML as the user interface or replace the browser with XAML code. Replacing the browser allows you to use an HTML layout as the UI and then use XAML controls below the HTML layout. This will allow you to do things like use a UI builder for your main layout while still using controls such as the DataGrid below it.

In this tutorial we are going to focus on loading XAML as the UI. Replacing the browser with XAML is basically the same process but with fewer options.

### Loading Your First XAML

First, we need some XAML to load:

`<TextBlock Text="Hello World"/>`

And now we can paste that into the UI Load XAML command:

`plugin command("UltimateUI.dll", "UI Load XAML", "<TextBlock Text=\"Hello World\"/>", "False", "False", "False", "BaseLight", "Blue")`

Note that we do not need to paste in code for a Window or UserControl, in fact, you should not paste this in. Behind the scenes Ultimate UI is going to load a UserControl for you and in that UserControl is a Grid. So you can just paste a single line of XAML as we did above and it will still work.

You also should not subscribe to events inside of your XAML code. Instead, use the commands that Ultimate UI provides to subscribe to events.

