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
      IWBSRegion17.AsyncRenderComponent;
    end;

It can also be created with out refreshing parent container, in this case it will be rendered after other elements in the container.

    procedure TIWForm2.IWBSButton26AsyncClick(Sender: TObject; EventParams: TStringList);
    var
      cmp: TIWFrame1;
    begin
      cmp := TIWFrame1.Create(Self);
      cmp.Name := IWBSGetUniqueComponentName(Self,'frame');
      cmp.Parent := IWBSRegion17;
      cmp.IWBSModal1.AsyncRenderComponent; // this is first region inside the TIWFrame 
    end;

you also remove it from dom with procedure

    IWBSRegion.AsyncRemoveComponent; 

IWBSModal region has also a property to auto destroy and remove component from DOM when you close it:

    IWBSModal.DestroyOnHide := True;
