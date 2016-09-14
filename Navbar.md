# How to make a Bootstrap Navbar

## The long way

We are going to explain how to reproduce a bootstrap navbar using our components to represent each navbar element. /
This gives you more flexibility that using a IWBSNavbar component.

[[http://getbootstrap.com/components/#navbar]]

This example is by code to be more clear, but of course you can do it with the gui.

```pascal
var
  ...
begin

  // add a navbar
  Navbar := TIWBSRegion.Create(Self);
  Navbar.BSRegionType := bsrtNavbar;
  Navbar.BSNavbarOptions.Fixed := True;

  // add a container inside the navbar
  NavbarContainer := TIWBSRegion.Create(Self);
  NavbarContainer.Parent := Navbar;
  Navbar.BSRegionType := bsrtContainerFluid;

  // add a navbar header inside the container
  NavbarHeader := TIWBSRegion.Create(Self);
  NavbarHeader.Parent := NavbarContainer;
  NavbarHeader.BSRegionType := bsrtNavbarHeader;

  // add a navbar collapse inside the container
  NavbarCollapse := TIWBSRegion.Create(Self);
  NavbarCollapse.Parent := NavbarContainer;
  NavbarCollapse.BSRegionType := bsrtNavbarCollapse;

  // add a navbar brand inside the header
  NavbarHeaderBrand := TIWBSButton.Create(Self);
  NavbarHeaderBrand.Parent := NavbarHeader;
  NavbarHeaderBrand.Anchor := True;
  NavbarHeaderBrand.CSS := 'navbar-brand';
  NavbarHeaderBrand.Caption := 'your brand';

  // add a collapse button inside the header
  NavbarHeaderCollapse := TIWBSButton.Create(Self);
  NavbarHeaderCollapse.Parent := NavbarHeader;
  NavbarHeaderCollapse.Anchor := True;
  NavbarHeaderCollapse.CSS := 'navbar-brand';
  NavbarHeaderCollapse.Caption := 'your brand';

end
```






