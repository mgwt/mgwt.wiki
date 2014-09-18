All mgwt widgets use the appearance pattern for styling purposes. This becomes interesting if you want to implement a customized styling. This allows developers to change the CSS and DOM of a widget can be changed without touching its logic. Therefore the widgets separate logic, styling and DOM from each other. The DOM is built in the uiBinder, the CSS is implemented using CSSResource and the widget itself only contains the logic. This way developer can easily write several appearances for one widget.

There are two ways to apply a style/appearance:
* globally: every widget in the application has a specific appearance as default
* locally: An appearance can be applied on a single instance by passing it to the constructor. This will override the global appearance

You find details in [Apply an appearance](#apply-an-appearance).

## Overview

That`s what a typical widget in mgwt looks like:

    public class MCheckbox extends Widget {
      private static final MCheckBoxAppearance DEFAULT_APPEARANCE =
        GWT.create(MCheckBoxAppearance.class);
      @UiField protected Element on;
      @UiField protected Element middle;
      @UiField protected Element off;

      private MCheckBoxAppearance appearance;

      public MCheckBox() {
        this(DEFAULT_APPEARANCE);
      }
  
      public MCheckBox(MCheckBoxAppearance appearance) {
        ...
      }
    }

mgwt widgets have two constructors. If a widget is created using the default constructor it will use the default appearance. If it is called with an appearance this specific instance of a widget gets the appearance passed to the constructor. The widget also contains UiFields. With the appearance pattern the DOM of a widget can be changed easily with the only constraint that these UiFields need to exist.

For every widget exist:
* an interface FooAppearance
* a class FooAbstractAppearance
* a class FooDefaultAppearance

The interface FooAppearance defines two methods. One method provides access to the DOM and one method provides access to the CSS.
 

The following sections explain the typical usecases and when the classes or interface become important.

## Usecases

### Changing CSS
In most cases developer just want to change the CSS of a widget without changing the DOM. In this case you need to do two things:

1. Extend FooAbstractAppearance which already implements the DOM access and implement the CSS access
2. Create a new CSS that overrides the existing CSS of the widget

Here is an example:

    public class MyCheckboxAppearance extends MCheckBoxAbstractAppearance {
      static {
        Resources.INSTANCE.css().ensureInjected();
      }

      public interface MyCheckboxCss extends CheckBoxCss {}
    
      interface Resources extends ClientBundle {
        Resources INSTANCE = GWT.create(Resources.class);

        @Source({"com/googlecode/mgwt/ui/client/widget/input/checkbox/checkbox.css",
				"mycheckbox.css", })
          MyCheckboxCss css();
      }

      @Override
      public CheckBoxCss css() {
        return Resources.INSTANCE.css();
      }
    }

This is the class you need to create to get access to the CSS and override it. The mycheckbox.css file needs also to be created by you and contains the CSS that overrides the CSS in the existing checkbox.css.

### Changing DOM
To change the DOM of a widget a class needs to be created which implements the interface FooAppearance and implements both FooAppearance methods. A new uiBinder file contains the appropriate DOM. The ui.xml needs to contain the UiFields of the widget as explained above. The MCheckBox requires the fields "on", "middle" and "off" in the ui.xml. That`s the only constraint. Apart from that the DOM can be constructed however you want. Here is again the widget containing the uiFields:

    public class MCheckbox extends Widget {
      private static final MCheckBoxAppearance DEFAULT_APPEARANCE =
        GWT.create(MCheckBoxAppearance.class);
      @UiField protected Element on;
      @UiField protected Element middle;
      @UiField protected Element off;

      private MCheckBoxAppearance appearance;

      public MCheckBox() {
        this(DEFAULT_APPEARANCE);
      }
  
      public MCheckBox(MCheckBoxAppearance appearance) {
        ...
      }
    }

And here is the customized appearance that needs to be created by you:

    public class MyCheckBoxAppearance implements MCheckBoxAppearance {	
      static {
        Resources.INSTANCE.css().ensureInjected();
      }
      private static final Binder UI_BINDER = GWT.create(Binder.class);

      @UiTemplate("MyCheckBoxAppearance.ui.xml")
      interface Binder extends UiBinder<Element, MCheckBox> {}
  
      interface Resources extends ClientBundle {
        Resources INSTANCE = GWT.create(Resources.class);
        @Source({"com/googlecode/mgwt/ui/client/widget/input/checkbox/checkbox.css",
				"mycheckbox.css", })
        CheckBoxCss css();
      }

      @Override
      public UiBinder<? extends Element, MCheckBox> uiBinder() {
        return UI_BINDER;
      }
  
      @Override
      public CheckBoxCss css() {
        return Resources.INSTANCE.css();
      }
    }

## Appearance Pattern Helper Projects
Since the customized appearance classes contain a lot of repetitive code, there is a helper project which reduces the code you need to write to a minimum.
The helper project can be cloned from github:
    git@github.com:mgwt/mgwt.themebase.git

The project contains three gwt.xml files:
* CustomThemeCode.gwt.xml - this makes all the code available to your project and doesn`t change any defaults
* CustomTheme.gwt.xml - includes custom theme code and changes the default appearance of all widgets to use the locale CSS
* CustomUiBinderTheme.gwt.xml - this changes the default CSS and the default DOM as well

The CustomTheme.gwt.xml provides the class and CSS file:

    public class MyCheckboxAppearance extends MCheckBoxAbstractAppearance {
      static {
        Resources.INSTANCE.css().ensureInjected();
      }

      public interface MyCheckboxCss extends CheckBoxCss {}
    
      interface Resources extends ClientBundle {
        Resources INSTANCE = GWT.create(Resources.class);

        @Source({"com/googlecode/mgwt/ui/client/widget/input/checkbox/checkbox.css",
				"mycheckbox.css", })
          MyCheckboxCss css();
      }

      @Override
      public CheckBoxCss css() {
        return Resources.INSTANCE.css();
      }
    }

CSS file with appropriate classes:

    .mgwt-ButtonBar-text {
  
    }
    .mgwt-ButtonBar {
  
    }

You can use the project, just write your CSS in the given file and that`s it.

The CustomUiBinderTheme.gwt.xml works the same way, it just provides the ui.xml in addition so that it can be changed by you.

## Apply an appearance

An appearance can be applied globally and locally. To apply it globally every widget needs a rule in the gwt.xml that defines that the appearance of a widget should be replaced with the customized appearance.

    <module>
      <replace-with class="mypackage.MyCheckBoxAppearance">
        <when-type-is class="com.googlecode.mgwt.ui.client.widget.input.checkbox.MCheckBoxAppearance" />
      </replace-with>
    </module>

To apply an appearance locally just pass the appearance into a widgets constructor:
    
    new MCheckBox(new MyCheckBoxAppearance());