# How to make a Navbar

This example is by code to be more clear, but of course you can do it with the gui.

```pascal
var
  ...
begin
  Navbar := TIWBSRegion.Create(Self);
  Navbar.BSRegionType := bsrtNavbar;
  Navbar.BSNavbarOptions.Fixed := True;
  Navbar.BSNavbarOptions.Fluid := True;

  NavbarHeader := TIWBSRegion.Create(Self);
  NavbarHeader.BSRegionType := bsrtNavbarHeader;

end
```



1. Add a TIWBSRegion 
  1. set BSRegionType := bsrtNavbar
</pre>





