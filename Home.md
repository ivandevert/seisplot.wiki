Welcome to the seisplot wiki!

# Custom plugins
There is an example custom plugin called `sample_plugin` in the `plugins` folder for reference, and may be used as a template for new plugins. 

## Plugin Activation
To activate plugins, edit config.ini and add each plugin name (comma separated) to the space after "config_active_plugins = ".

Example: `config_active_plugins = plugin_name_1, plugin_name_2, plugin_name_3`

Plugins currently require the following attributes and methods:

`frame_height`: Height of the plugin's row in the main window. 45 is a good amount for a single line

For the methods, `obj` is a tk.Frame object.

`on_grid(obj, frame)`: This method is called in the main program when the GUI is initialized. Any buttons, text, radio buttons, etc. (tk or ttk objects) should be initialized and gridded/packed here.

`on_traceplotframe_init(obj)`: This method is called after on_grid() and just before seismogram files are loaded.

`plugins_on_refresh_st_beginning(obj)`: This method is called before filtering

`plugins_on_refresh_st_end(obj)`: This method is called after filtering

`plugins_on_refresh_beginning(obj)`: This method is called before plotting

`plugins_on_refresh_end(obj)`: This method is called after plotting

Functions in the TracePlotFrame class can be called from the plugin by calling `obj.function_name()`.

# Variable explanations
The following are accessed using the `self.` prefix (ex: the demean preference is stored as `self.pref_demean`).

There are several obspy Stream objects stored in the TracePlotFrame class instance:
1. `self.st` is the original, unfiltered, unprocessed Stream
2. `self.st_subset` is a copy of `self.st` with traces not matching distance and trace id filters removed.
3. `self.st_pref` is a copy of `self.st_subset` with filters and other preferences applied
4. `self.st_pref_subset` is a copy of `self.st_pref` with traces not meeting SNR requirements removed.