The project consists of two parts:

- Visualization of the time series via OpenGL:
    Still work in progress and needs a lot of refactoring to allow for other chart types than sweep charts.
    There should be some kind of base plot abstraction and specializations that inherit from the base plot class 
    and implement the plot-specific functionality.
    I'm currently working on the sweep-chart. 

- Algorithmic analyzation of ecg signals:
   Should be an library used by this project. The library will be written inside this repository.
   For the beginning the goal is: Detect heart rhythm by R-Peak analysis and visualize the detected r-peak inside 
   the plots.
