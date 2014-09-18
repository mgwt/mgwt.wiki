# UiBinder
mgwt is well integrated with the gwt UiBinder framework. To use mgwt widgets with UiBinder you have to import the mgwt namespace in your ui.xml files like this:

    xmlns:mgwt="urn:import:com.googlecode.mgwt.ui.client.widget"

After importing the namespace the scrollPanel for example can be used like this:

    <mgwt:panel.scroll.ScrollPanel>

### Example:

    <!DOCTYPE ui:UiBinder SYSTEM "http://dl.google.com/gwt/DTD/xhtml.ent">
    <ui:UiBinder xmlns:ui="urn:ui:com.google.gwt.uibinder"
        xmlns:g="urn:import:com.google.gwt.user.client.ui" 
        xmlns:mgwt="urn:import:com.googlecode.mgwt.ui.client.widget">

        <mgwt:panel.flex.RootFlexPanel>
          <mgwt:panel.scroll.ScrollPanel>
            <g:FlowPanel>
              <mgwt:form.Form>
                <mgwt:form.FormEntry text="Date">
                  <mgwt:input.MDateBox/>
                </mgwt:form.FormEntry>
                <mgwt:form.FormEntry text="First name">
                  <mgwt:input.MTextBox ui:field="firstname"/>
                </mgwt:form.FormEntry>
                <mgwt:form.FormEntry text="City">
                  <mgwt:input.listbox.MListBox/>
                </mgwt:form.FormEntry>
              </mgwt:form.Form>
              <mgwt:button.Button text="Send" ui:field="sendButton"/>
            </g:FlowPanel>
          </mgwt:panel.scroll.ScrollPanel>
        </mgwt:panel.flex.RootFlexPanel>
    </ui:UiBinder> 

This xml results in:

![uibinder](uibinder.png)

### Migration from mgwt 1.1.2
In mgwt 1.1.2 all widgets were in the package

    com.googlecode.mgwt.ui.client.widget;

In mgwt 2.0 the widgets moved to subpackages like

    package com.googlecode.mgwt.ui.client.widget.button;
    package com.googlecode.mgwt.ui.client.widget.panel.scroll;

This doesn`t mean that each namespace used in UiBinder needs to be imported separately. 

Only the namespace

    com.googlecode.mgwt.ui.client.widget;

needs to be imported and then the widgets can be accessed the following way:

    xmlns:mgwt="urn:import:com.googlecode.mgwt.ui.client.widget"
    <mgwt:panel.scroll.ScrollPanel>