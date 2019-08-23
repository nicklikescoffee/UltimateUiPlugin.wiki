Ultimate UI comes with Metro built-in. Metro is a UI toolkit for WPF that will automatically style the default Controls as well as add extra Metro Controls to use. You can find more information as well as controls and guides here: [https://mahapps.com/](https://mahapps.com/)

### Enabling Metro

Enabling Metro is easy, in the UI Load XAML command just set the parameter Enable Metro Theme to be True and you are using Metro!

To see what Metro does first copy this code which does not use Metro:

	plugin command("UltimateUI.dll", "UI Load XAML", "<Grid Background=\"White\">
			<Grid>
				<Grid.RowDefinitions>
					<RowDefinition Height=\"30\"/>
					<RowDefinition Height=\"5\"/>
					<RowDefinition Height=\"30\"/>
					<RowDefinition Height=\"5\"/>
					<RowDefinition Height=\"30\"/>
					<RowDefinition Height=\"5\"/>
					<RowDefinition Height=\"30\"/>
					<RowDefinition Height=\"5\"/>
					<RowDefinition Height=\"30\"/>
				</Grid.RowDefinitions>

				<Grid.ColumnDefinitions>
					<ColumnDefinition Width=\"80\"/>
					<ColumnDefinition Width=\"5\"/>
					<ColumnDefinition Width=\"200\"/>
				</Grid.ColumnDefinitions>
				
				<TextBlock Text=\"First Name\" VerticalAlignment=\"Center\" Grid.Row=\"0\" Grid.Column=\"0\"/>
				<TextBox x:Name=\"firstNameTextBox\" VerticalContentAlignment=\"Center\" Grid.Row=\"0\" Grid.Column=\"2\"/>

				<TextBlock Text=\"Last Name\" VerticalAlignment=\"Center\" Grid.Row=\"2\" Grid.Column=\"0\"/>
				<TextBox x:Name=\"lastNameTextBox\" VerticalContentAlignment=\"Center\" Grid.Row=\"2\" Grid.Column=\"2\"/>

				<TextBlock Text=\"Favorite Food\" VerticalAlignment=\"Center\" Grid.Row=\"4\" Grid.Column=\"0\"/>
				<TextBox x:Name=\"favoriteFoodTextBox\" VerticalContentAlignment=\"Center\" Grid.Row=\"4\" Grid.Column=\"2\"/>

				<TextBlock Text=\"Favorite Movie\" VerticalAlignment=\"Center\" Grid.Row=\"6\" Grid.Column=\"0\"/>
				<TextBox x:Name=\"favoriteMovieTextBox\" VerticalContentAlignment=\"Center\" Grid.Row=\"6\" Grid.Column=\"2\"/>

				<Button Content=\"Submit\" Width=\"100\" HorizontalAlignment=\"Left\" Grid.Row=\"8\" Grid.Column=\"2\"/>
			</Grid>
		</Grid>", "True", "False", "False", "BaseLight", "Blue")

Now compare this to using the Metro theme, you can easily switch back and forth by setting the parameter Enable Metro Theme to True and False - and rerunning the program.

	plugin command("UltimateUI.dll", "UI Load XAML", "<Grid Background=\"White\">
			<Grid>
				<Grid.RowDefinitions>
					<RowDefinition Height=\"30\"/>
					<RowDefinition Height=\"5\"/>
					<RowDefinition Height=\"30\"/>
					<RowDefinition Height=\"5\"/>
					<RowDefinition Height=\"30\"/>
					<RowDefinition Height=\"5\"/>
					<RowDefinition Height=\"30\"/>
					<RowDefinition Height=\"5\"/>
					<RowDefinition Height=\"30\"/>
				</Grid.RowDefinitions>

				<Grid.ColumnDefinitions>
					<ColumnDefinition Width=\"80\"/>
					<ColumnDefinition Width=\"5\"/>
					<ColumnDefinition Width=\"200\"/>
				</Grid.ColumnDefinitions>
				
				<TextBlock Text=\"First Name\" VerticalAlignment=\"Center\" Grid.Row=\"0\" Grid.Column=\"0\"/>
				<TextBox x:Name=\"firstNameTextBox\" VerticalContentAlignment=\"Center\" Grid.Row=\"0\" Grid.Column=\"2\"/>

				<TextBlock Text=\"Last Name\" VerticalAlignment=\"Center\" Grid.Row=\"2\" Grid.Column=\"0\"/>
				<TextBox x:Name=\"lastNameTextBox\" VerticalContentAlignment=\"Center\" Grid.Row=\"2\" Grid.Column=\"2\"/>

				<TextBlock Text=\"Favorite Food\" VerticalAlignment=\"Center\" Grid.Row=\"4\" Grid.Column=\"0\"/>
				<TextBox x:Name=\"favoriteFoodTextBox\" VerticalContentAlignment=\"Center\" Grid.Row=\"4\" Grid.Column=\"2\"/>

				<TextBlock Text=\"Favorite Movie\" VerticalAlignment=\"Center\" Grid.Row=\"6\" Grid.Column=\"0\"/>
				<TextBox x:Name=\"favoriteMovieTextBox\" VerticalContentAlignment=\"Center\" Grid.Row=\"6\" Grid.Column=\"2\"/>

				<Button Content=\"Submit\" Width=\"100\" HorizontalAlignment=\"Left\" Grid.Row=\"8\" Grid.Column=\"2\"/>
			</Grid>
		</Grid>", "True", "False", "True", "BaseLight", "Blue")