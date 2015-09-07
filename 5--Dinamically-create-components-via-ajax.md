## Dinamically create components via ajax

TIWBSRegion implements a new method to refresh the content of the region via ajax.<br>
This let you create any kind of component at runtime.

For example you can design a complete TIWFrame and you can add to current form at runtime with following code:

    procedure TIWForm2.IWBSButton26AsyncClick(Sender: TObject; EventParams: TStringList);
    var
      cmp: TIWFrame1;
    begin
      cmp := TIWFrame1.Create(Self);
      cmp.Name := IWBSGetUniqueComponentName(Self,'frame');
      cmp.Parent := IWBSRegion17;
      IWBSRegion17.AsyncRenderContent(true);
    end;

It can also be created with out refreshing parent container, in this case it will be rendered after other elements in the container.

    procedure TIWForm2.IWBSButton26AsyncClick(Sender: TObject; EventParams: TStringList);
    var
      cmp: TIWFrame1;
    begin
      cmp := TIWFrame1.Create(Self);
      cmp.Name := IWBSGetUniqueComponentName(Self,'frame');
      cmp.Parent := IWBSRegion17;
      cmp.IWBSModal1.AsyncRenderComponent(true); // this is first region inside the TIWFrame 
    end;

and also it can remove it self from dom if property

    IWBSRegion.AsyncDestroy = True; 

This property is true by default in IWBSModal regions.

### Limitations
* OnClick (submit) event doesn't work on dynamically created components.<br> To fix this we need to hack intraweb to write the javascript onclick event in the body, inside element tag instead on head.
