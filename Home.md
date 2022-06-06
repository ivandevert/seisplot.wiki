Welcome to the seisplot wiki (in progress)!

# Basic Usage

After downloading this repo, execute **seisplot.py**. Click the 'Change Path' button to choose the location of seismogram files to plot. There are several example .efs files included in the **/efs sample files/** subdirectory. If there are no compatible seismogram files in the chosen directory, the 'Plot traces' button will be disabled.

After selecting the location of files, click the 'Plot traces' button. 

The rest of the section will refer to the following figure:

![seisplot layout](https://github.com/ivandevert/seisplot/blob/main/docs/GUI%20layout.png)

## GUI layout

The following sections describe the frames in the GUI.

### navbar_frame
Includes buttons to go back to the start page, plot several external figures (record section, PSD, spectrogram, and filter response), and save the main figure.

### file_nav_frame
Select the seismogram file here. The bottom shows the total number of files.

### canvas_frame
The main figure is plotted here.

### trace_nav_frame
The upper area allows for selection of a specific seismogram and lists the total number of traces in the file. The lower section allows for filtering out traces that don't meet certain station, distance, and signal-to-noise requirements.

### canvas_nav_frame
The 'Change time range' button allows for zooming in to specific parts of the plotted seismogram. While zoomed in, the scroll buttons allow for scrolling left or right while keeping the zoom level. The 'Reset zoom' button may be pressed to reset the zoom.

### pref_frame
Various detrend and filter options are displayed here.

# Custom Plugins

seisplot has the ability to incorporate 'plugins' into itself. A plugin is simply a .py file consisting of a set of functions that can act on objects in the main seisplot program. Plugins allow seisplot to be more adaptable for a variety of uses. For example, the following are possible:
* A plugin to calculate and plot expected arrival times of different phases based on travel time tables
* A plugin to stack traces and plot the result
* A plugin to plot station locations, hypocenter, etc.

There is an example plugin, **sample_plugin**, in the **plugins** folder for reference, and may be used as a template for new plugins. 

## Plugin Activation

Plugins can be easily turned on and off. To activate plugins, edit **config.ini** and add each plugin name (comma separated) to the space after `config_active_plugins = `.

Example: to use the three plugins **mystery_plugin**, **fun_plugin**, and **useless_plugin**, the **config.ini** file should read,
`config_active_plugins = mystery_plugin, fun_plugin, useless_plugin`

Plugins are currently loaded alphabetically, but this may change later.

## _self._ vs. _obs._ Prefixes

In the **TracePlotFrame** class in **seisplot.py**, functions and attributes of the **TracePlotFrame** are accessed using the **self** prefix. Example: the `refresh()` function is accessed using `self.refresh()`

Outside **seisplot.py**, like in plugins, functions and attributes of the **TracePlotFrame** are accessed using the **obj** prefix. Example: the `refresh()` function is accessed using `obj.refresh()`

## Required Functions and Attributes

There are several required functions for each plugin, however not all functions require code inside them. The **obj** object refers to the **TracePlotFrame** class instance; anything stored in this instance can be accessed with this object. Plugins currently require the following attributes and functions:

`on_grid(obj, frame)`: This method is called in the main program when the GUI is initialized. Any buttons, text, radio buttons, etc. (tk or ttk objects) should be initialized to the **frame** object and gridded or packed here.

`on_traceplotframe_init(obj)`: This method is called after `on_grid()` and just before seismogram files are loaded.

`plugins_on_refresh_st_beginning(obj)`: This method is called before filtering

`plugins_on_refresh_st_end(obj)`: This method is called after filtering

`plugins_on_refresh_beginning(obj)`: This method is called before plotting

`plugins_on_refresh_end(obj)`: This method is called after plotting

`frame_height`: Height of the plugin's row in the main window. 45 is a good amount for a single line

An empty **__init__.py** file must be in the plugin's folder

Functions in the **TracePlotFrame** class can be called from the plugin by calling `obj.function_name()`.

# Variable Explanations

The following subsections explain certain objects in **seisplot.py** whose contents may not be obvious.

## **obspy.Stream** objects
There are several **obspy.Stream** objects stored in the **TracePlotFrame** class instance:
1. `self.st` is the original, unfiltered, unprocessed Stream
2. `self.st_subset` is a copy of `self.st` with traces not matching distance and trace id filters removed.
3. `self.st_pref` is a copy of `self.st_subset` with filters and other preferences applied
4. `self.st_pref_subset` is a copy of `self.st_pref` with traces not meeting SNR requirements removed.