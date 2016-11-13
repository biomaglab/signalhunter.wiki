This is a simple and superficial tutorial on how to create new functions/interfaces inside Signal Hunter.
Some other dependencies may appear while programming. Any further questions, contact us by e-mail.

1 - Creating Menu entry:  
All new functions may be created inside the menu File and submenu Open. The submenu entries are created in *gui/figure_processing.m* file around line 69. For your new function, just add another entry bellow all others:

``uimenu(hsubopen, 'Label', 'New Function', 'Callback', @callback_open);``

**Optional**  
Create the callback for the submenu selection in Tools panel (around line 108) with the corresponding index (here just for example is 4):

``hsubtools(4) = uimenu(hmenutools, 'Label', 'New function', 'Callback', @callback_new_function);``

2 - Creating open callback  
All open callbacks are executed in the **callback_open** function (*gui/figure_processing.m*) within a switch-case procedure. Add your code following the layout of other cases.  
Create the open callback for the new function as a new case. The string must be the same as that used in the submenu but all lowercase letters.

    case 'new function'
        handles = callback_new_function(handles.fig);  % see item 3
        [reader, open_id] = reader_new_function(handles.config_dir);  % see item 4
        set(handles.hsubdata, 'Enable', 'on');  % see item 5 
        processed = process_new_function(reader);  % see item 6
        handles.reader = reader;  
        handles.processed = processed;
        handles = panel_new_function(handles);  % see item 7
        handles = graphs_new_function(handles);  % see item 8
    

3 -  In case the **optional** was created in item 1: copy any other callback function (e.g. callback_multi) and change the index of hsubtools to the one created in item 1.

    if strcmp(get(handles.hsubtools(4), 'Checked'),'on')
        set(handles.hsubtools(4), 'Checked', 'off');
    else
        set(handles.hsubtools(:), 'Checked', 'off');
        set(handles.hsubtools(4), 'Checked', 'on');
    end

4 - Create a new file inside folder **reader** and named *reader_new_function.m*. Here, follow the convention of other reader files and write the code to read the data you need. Remember that there will be another file for processing, so avoid to pre-process data in reader function.

5 - Turn on data (load, save and export) menu so they can be clicked.

6 - Create a new file inside folder **data** and named *process_new_function.m*. This is the function to calculate and process all data before visualization. If you consider that some processing functions may be useful for others, try to create them in a sepparate file. See *data/find_latency.m* for example.

7 - Create a new file inside folder **gui** and named *panel_new_function.m*. This function may contain all buttons and callbacks specifics for your application. Graphical componentes are created in **panel_creation** function and callbacks may be created inside the same file.

8 - Create a new file inside folder **gui** and named *graphs_new_function.m*. This function creates the axes inside a panel to allow signal plot.  Properties of the panel that may contain the axes are set in the function **graph_creation**. Then, axes are created inside the funciton **graph_model**. After this, plots will be executed in the **graph_creation** function, just after the call for **graph_model**.  
The **axes_ButtonDownFcn** executes the code if the user clicks the axes. There, create a call to the dialog that will pop up:

``handles = dialog_detect_multi(handles); % see item 10``

9 - To plot signals, create the file **plot_new_function.m** inside the folder **data**. If your application will allow the user to interact with axes, in order to change any mark, it is interesting to let plot functions as general as possible to be assessed by other functions, not only inside **graph_creation**.

10 - Create a new file inside folder **gui** and named *dialog_detect_new_function.m*.