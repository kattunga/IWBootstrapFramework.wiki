# How to make a Bootstrap Navbar

We are going to explain how to reproduce a bootstrap navbar using our components to represent each navbar element.

[[http://www.w3schools.com/bootstrap/bootstrap_navbar.asp]]
[[http://getbootstrap.com/components/#navbar]]

This example is by code to be more clear, but of course you can do it with the gui.

```pascal
var
  ...
begin

  // add a navbar
  Navbar := TIWBSNavBar.Create(Self);
  Navbar.BSFixed := True;

  // add a navbar header inside the container
  NavbarHeader := TIWBSNavBarHeader.Create(Self);
  NavbarHeader.Parent := Navbar;

  // add a navbar collapse inside the container
  NavbarCollapse := TIWBSNavBarCollapse.Create(Self);
  NavbarCollapse.Parent := Navbar;

  // add a navbar brand inside the header
  NavbarHeaderBrand := TIWBSButton.Create(Self);
  NavbarHeaderBrand.Parent := NavbarHeader;
  NavbarHeaderBrand.Anchor := True;
  NavbarHeaderBrand.CSS := 'navbar-brand';
  NavbarHeaderBrand.Caption := 'your brand';

  // add a collapse button inside the header
  NavbarHeaderCollapse := TIWBSButton.Create(Self);
  NavbarHeaderCollapse.Parent := NavbarHeader;
  NavbarHeaderCollapse.DataTarget := NavbarCollapse;

  // add an unordered list to NavBarCollapse

end
```






