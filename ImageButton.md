mgwt has buttons with images which have nice features:

* 140 buttons with different images
* Buttons are available in different resolutions
* Button colors can be changed with a single line
* Easily create your own ImageButtons

Here are the images that ship by default in mgwt:

<img src='icons1.png' width='500px'/>
<img src='icons2.png' width='500px'/>

An application that highlights the default ImageButtons available in MGWT. 
Here is the URL - http://mgwt-2-0-image-buttons.appspot.com/
source available at - https://github.com/ruhaim/mgwt-imagebuttons-demo

## Usage

All ImageButtons extend the ImageButton class and pass the image that they want to use to their super class. Any ImageResource will work.

    public class PreviousitemImageButton extends ImageButton {
      public PreviousitemImageButton() {
        super(ImageHolder.get().previousItem());
      }
    }

To use it, it just can be instantiated:

    new PreviousitemImageButton();

That`s it:

<img src='backbutton.png' width='40px'/>

## Image resolution
Since mobile devices have different resolutions / pixel densities, every button is available in different sizes. This makes buttons look crisp on every device, while keeping download size minimal.

The mgwt binding property ‘mgwt.density’ is based on the device pixel ratio of devices and the appropriate size is determined by mgwt internally depending on the devices device density.

The ImageHolder class uses deferred binding to select the correct resolution of any image for a certain device.

## Setting the color of an ImageButton

mgwt lets you set the color of buttons just by calling a method.

    imageButton = new PreviousitemImageButton();
    imageButton.setIconColor("#FF0000");

The color for the active state can be set like:
    imageButton.setIconActiveColor("#0000FF");

The format of the color has to follow this format #0000FF.

## Migration from mgwt 1.1.2
ImageButtons make the HeaderButtons in mgwt 1.1.2 unnecessary therefore they have been deprecated in mgwt 2.0. PreviousItemImageButton and NextitemImageButton can now be used as previous and next buttons instead.

<img src='backbutton.png' width='40px'/>
<img src='forwardbutton.png' width='40px'/>