## Submmit forms

Form tags for submit input values are not automatically created as in regular IW applications.</br>
If you need a form for submit input values you can set the property BSFormType of the IWBSRegion.</br>
You only need to take care that HTML doesn’t support nested form tags. So if you set a region to be an input form you should not set any other region inside in any deep level to be an input form too.