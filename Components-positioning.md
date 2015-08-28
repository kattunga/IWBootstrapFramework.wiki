## Components positioning

The position and size of components in the screen is managed by bootstrap css and HTML flow, it doesn't use the top/left/height/width properties of the component.

Top and Left properties are used only to determine the rendering order of the components which will determine the HTML flow.

There are two global variables that helps you to configure the order rendering rendering:

    unit IWBSCommon;
    
    type
      TIWBSRenderingSortMethod = (bsrmSortYX, bsrmSortXY);
    
    var
      aIWBSRenderingSortMethod: TIWBSRenderingSortMethod = bsrmSortYX;
      aIWBSRenderingGridPresision: integer = 12;
    

* aIWBSRenderingSortMethod: determine de order in which components are sorted
** bsrmSortYX


