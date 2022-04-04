## Before taking a screenshot

* Resize the window to be as small as possible (avoid large empty areas). Images wider than ~900px or so will be scaled down even on a widescreen monitor when displayed in the Help Center.
  * GitHub Preview displays them slightly wider however, up to ~1000px.
* Keep it simple. Close unrelated tabs, etc.
* Take care to capture the entire window or other relevant part of the screen, making sure no elements are cut. The image can be more precisely cropped later, if needed.

### Windows 10

* PrtSc to copy fullscreen to clipboard. Paste in an image editor.
* Windows + PrtSc to save fullscreen to Pictures > Screenshots.
* Alt + Windows + PrtSc to save a window screenshot to the Videos/Captures folder.

### macOS

* CMD + Ctrl + 3 for fullscreen screenshot
* CMD + Ctrl + 4 for select area.
  * In this mode, press Space to take a window screenshot.

## Editing screenshots

### Style guide

In case you need to highlight a specific button or areas on the screen:

* If the screenshot is borderless with a light color, additional contract is needed. Increase the canvas width by 200 px and height by 100 px (total, not for each side), then add background color (see color codes below).
* Highlight using a 2px or 4px orange rectangle (see color codes below).
* If the highlighting is hard to discern, add a white overlay outside the highlighted box. 60% opacity is standard, but it may need to be adapted depending on the background.

| Color      | RGB             | HEX     |
|------------|-----------------|---------|
| Background | (210, 248, 246) | #d2f8f6 |
| Highlight  | (230, 126, 34)  | #e67e22 |

### Example

Here is a screenshot of the IDE taken with CMD + Ctrl + 4 on macOS, and pressing Space to capture the window.

![](https://content.arduino.cc/assets/hc_wiki_screenshot_example.png)

We can highlight the Serial Monitor button with a 2 px border:

![](https://content.arduino.cc/assets/hc_wiki_screenshot_example_highlight-2px.png)

The width is quite small for the resolution, let’s make it 4 px.

![](https://content.arduino.cc/assets/hc_wiki_screenshot_example_highlight-4px.png)

Still, since it’s far out in the corner, we can direct the eyes a bit more by adding an overlay.

![](https://content.arduino.cc/assets/hc_wiki_Screenshot_highlight-4px_overlay.png)

Now the screenshot is quite bright, to create some contrast on a white page we’ll add the colored background:

![](https://content.arduino.cc/assets/hc_wiki_screenshot_example_highlight-4px_overlay_background.png)

Done!

## Example using Inkscape

Inkscape is a free and open-source vector graphics editor. Learn how to use it to edit your screenshots.

---

1. [Download the screenshot template](https://drive.google.com/file/d/16QRdZam3GhCi-CWmEe2wQhVSAcxeN1CC/view?usp=sharing).

2. Select the Screenshot layer on the right side menu.

![Picture of menu with the "Screenshot" layer highlighted](https://drive.google.com/file/d/1RSVkO-iMRUi-g_HYc1d8xplT9zzyj5IR/view?usp=sharing)

> If the menu is not visible, you can access it by pressing the Ctrl+Shift+L.

3. Press Ctrl+I to import your screenshot.

4. Move the screenshot to the Working Area.

![Picture of Arduino IDE on top of canvas](https://drive.google.com/file/d/15ERJ4ulsAAOBmMJWk5S70NeDpv5fcj3c/view?usp=sharing)

5. To create contrast, press Ctrl+D to duplicate the *Background* and drag it under the screenshot.

![Picture of Arduino IDE on top of background](https://drive.google.com/file/d/11OGnr68hBD9mthiE32aPyPrww4dOEIex/view?usp=sharing)

6. Duplicate the 2px or 4px *Highlight* rectangle and place it over the part that you want to emphasise.

![Picture of highlight rectangle over the screenshot](https://drive.google.com/file/d/1QftWCuFnHOXATdB6xrOc7Ivfq98Lek-t/view?usp=sharing)

8. Duplicate the *Overlay* rectangle and drag it over the screenshot and background.

![Gif of "Overlay" rectangle being adjusted to the screenshot](https://drive.google.com/file/d/1eeCQC5Q2lgaRZQar1Tqqu1mN5j-IQGc7/view?usp=sharing)

9. To draw attention to the highlighted parts, we need to adjust the inner *Overlay* rectangle to the *Highlight* rectangle.

10. Double click on the *Overlay* rectangle.

![Picture of the inner "Overlay" rectangle selected](https://drive.google.com/file/d/1CL7RzVfBY2PkqclIraUXjZ3E0MLHExPp/view?usp=sharing)

> The cursor will change to *Edit path by nodes (N)* mode.

11. Left click over one of the corners and adjust it to the *Highlight* rectangle.

![Gif of the inner "Overlay" rectangle being adjusted to the "Highlight" rectangle](https://drive.google.com/file/d/11W9D8qyaLa3t63Q0gCuvLuP8cN20YBfT/view?usp=sharing)

> You can move each corner freely and use the *cusp to corner* function to surround the highlighted part with precision.

12. The screenshot is ready to export!

![Picture of finalized screenshot](https://drive.google.com/file/d/1r74MoEb7_9BYVVVfY6pL1jGUjOfA-aRZ/view?usp=sharing)

10. To export your screenshot, select the elements that you want to export.

![Picture of elements selected to export](https://drive.google.com/file/d/16KjYhMnBR497XVAYAgMRjbOGAodkBm_7/view?usp=sharing)

11. Press Shift+Crtl+E to open the Export menu.

11. Click on Export or Export As to export your file.

![Export menu with "Export and Export As" buttons highlighted](https://drive.google.com/file/d/1KQDT3G45dUa8BHfnb2SVcCwxtkA1x8gR/view?usp=sharing)
