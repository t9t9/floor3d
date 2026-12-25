# Floor3D

Drop in an image of a clinic floor plan and get it back as a furnished 3D model that you can walk through. Floor3D reads the dimensions printed on the drawing to set the scale, finds the walls, partitions, doors, windows and room names, recognises the furniture symbols and puts everything in place. It all happens in your browser, and the drawing never leaves your device. On a phone, the AR mode stands the finished model on your own table through the camera.

**[Run it in your browser](https://t9t9.github.io/floor3d/)** · [Watch the 30-second video](https://t9t9.github.io/floor3d/media/floor3d.mp4) · [Screenshots](#screenshots)

[![A tour of Floor3D: upload, reading, the 3D model, dimensions, comparison, walking, styles, editing, teaching a symbol, the phone layout and AR](media/preview.webp)](https://t9t9.github.io/floor3d/media/floor3d.mp4)

## Run it

1. Open [t9t9.github.io/floor3d](https://t9t9.github.io/floor3d/). The page is a single file of about 7 MB.
2. Click the sample drawing, or upload your own floor plan as PNG, JPG or WebP. You can also drop or paste an image.
3. Wait while it reads the drawing. The plan shown here took about 3 seconds on a desktop PC. Allow more time on a phone.

The sample is the drawing used in the video and in every screenshot ([image file](https://t9t9.github.io/floor3d/media/demo-plan.png)). "Sunnyhill Demo Clinic" is fictional and was drawn for this page.

**Offline:** save [`index.html`](index.html) and double-click it. It needs no server, installation or internet connection.

**Browser:** use an up-to-date browser with WebGL 2. It has been tested in Chrome on Windows, with the phone layout and AR tested in Chrome's phone mode rather than on a real phone.

## AR mode

Turn a drawing into a model first, then press **AR** and allow the camera. There are two ways to place it:

- **On a table or floor:** point the camera at the surface and tap. Drag to move the model, pinch to resize it and twist to turn it.
- **On the printed drawing:** point the camera at a print of the same drawing. The model stands on it by itself, wall on wall.

Then walk around it, lean in to look into the rooms, change the interior style or take a photo.

- Open the page at its `https://` address. Phones do not give the camera to a page opened from a file.
- The page follows the surface in the camera picture itself, so there is no app to install and no AR hardware is needed.
- The camera picture is used on your device only and is never uploaded.
- The surface needs something to see, such as wood grain, a book or a sheet of paper. A bare white or shiny table gives it nothing to hold on to.
- On a table, the model's size is whatever you make it. Only a printed drawing gives it the drawing's own scale.

## Which drawings work

- Walls must be **filled**, in black for concrete or grey for partitions. Plans that draw walls only as two thin lines are not read.
- Images at least 1,300 px wide work best. Export the image from your PDF or CAD program instead of taking a screenshot, because the coloured fringes that Windows adds to on-screen text get in the way.
- Room names are read from a dictionary of Korean hospital terms, plus some English ones such as WAITING AREA, X-RAY, LOBBY and NURSE STATION. Rooms with other names still appear, but are marked "Unlabelled".
- Furniture symbols differ from office to office, so some will be missed on a new drawing. You can teach Floor3D a symbol or add furniture by hand. Items it only inferred are marked "to check".

## Controls

| | Desktop | Phone |
| --- | --- | --- |
| Turn, move, zoom the model | Drag, right-drag, wheel | One finger, two fingers, pinch |
| Start walking | `W` or **Walk** | **Walk** |
| Walk and look around | `W` `A` `S` `D` and drag, `Shift` to hurry | Left stick and drag |
| Change the interior style | `1` `2` `3` or the thumbnails | Thumbnails |
| Edit furniture | Click, then drag. `R` rotates, `Delete` removes, `Ctrl`+`Z` undoes | Tap, then use the panel |
| Start AR | **AR** | **AR** |
| Place the model in AR | Click | Tap |
| Move, resize, turn it in AR | Drag, wheel, `Shift`-drag | Drag, pinch, twist |
| Leave the walk or AR | `Esc` | **Back to model** |

## Screenshots

### Upload
![Home screen with the upload button and the sample drawing](media/screenshots/01-upload.jpg)
Upload your own plan, or click the sample drawing to see the result right away. The interface is in English, with Korean one click away.

### Reading the drawing
![The floor plan with detected dimensions, walls, doors and windows highlighted, and a progress bar at the bottom](media/screenshots/02-reading.jpg)
You can watch it work. Dimension lines turn orange as they are matched, walls turn green, doors orange and windows blue. The bar along the bottom shows the current step and how far it has got.

### The 3D model
![The furnished 3D model of the clinic standing on its drawing](media/screenshots/03-model.jpg)
Walls, partitions, doors, windows, stairs, lift and furniture rise from the drawing at real size. Each room carries its name and floor area, and a slider sets the height at which the walls are cut.

### Scale from the printed dimensions
![A table comparing printed and measured lengths next to the plan view](media/screenshots/04-dimensions.jpg)
Floor3D works out the scale from the dimensions written on the drawing, then checks each one against the model. Point at a row to see that dimension on the plan.

### Compare with the original
![A slider with the original drawing on the left and the model on the right](media/screenshots/05-compare.jpg)
Slide the line to lay the original drawing over the model and check that every wall and chair is where it should be.

### Walk through it
![A consultation room at eye level with an examination bed, desk and chairs](media/screenshots/06-walk.jpg)
Press `W` to step inside and look around at eye level. Walls stop you, doors open, and lamps and daylight bounce softly around each room.

### Interior style: Clay & Oak
![Reception desk in oak with a white top](media/screenshots/07-style-clay-and-oak.jpg)
Oak fronts and slatted panels, clay-coloured accents and sheer vertical blinds.

### Interior style: Quiet Beige
![Beige reception desk with a vertical light line and a vase](media/screenshots/08-style-quiet-beige.jpg)
Plain beige surfaces, indirect light along the ceiling and roller blinds.

### Interior style: Bright Panel
![Stone reception desk with a glowing horizontal gap](media/screenshots/09-style-bright-panel.jpg)
A pale stone desk with a band of light, wood panels and large floor tiles. The styles switch on the spot, even while you walk.

### Edit the furniture
![A selected desk with its width and depth shown, and an editing card](media/screenshots/10-edit.jpg)
Pick any item to move, rotate, resize, duplicate or delete it, or change what it is. New pieces come from a shelf of furniture and medical equipment.

### Teach it a symbol
![A box drawn around a hexagonal symbol on the drawing](media/screenshots/11-teach.jpg)
If your drawing uses a symbol Floor3D does not know, draw a box around one and say what it is.

![The plan with four stools placed](media/screenshots/12-taught.jpg)
It finds all the others, places them and remembers the symbol for your next drawing.

### Set the scale by hand
![A 20,000 mm line marked across the plan](media/screenshots/13-scale-by-hand.jpg)
No dimensions on the drawing? Click both ends of a length you know and type it in.

### Save the result
![The saved picture of the model without buttons or panels](media/screenshots/14-saved-image.jpg)
Save a clean picture like this one, or export the whole model as a GLB file for Blender and other 3D programs.

### On a phone
![Three phone screens: home, model and walking](media/screenshots/15-phone.jpg)
The layout changes to large buttons at the bottom, touch gestures for the model and an on-screen stick for walking.

### AR on a table
![Three phone screens: aiming at a desk, the model standing on it, and the same model in another interior style](media/screenshots/18-ar-on-table.jpg)
Aim, tap, and the clinic stands on your desk with its shadow. It stays in place while you move around it. The desk in the AR pictures is a computer-generated test scene.

### AR on the printed drawing
![The 3D model standing exactly on a printed floor plan lying on a table](media/screenshots/17-ar-on-drawing.jpg)
Point the camera at the printed drawing and the model rises from it, lined up with the walls on the paper.

### In Korean
![The interface in Korean](media/screenshots/16-korean.jpg)
The KOR / ENG switch changes the whole interface. Room names then appear as they are printed on the drawing.

## Credits

Built with [three.js](https://threejs.org/) and [Tesseract.js](https://github.com/naptha/tesseract.js). The furniture, equipment and building are modelled in code. Materials and the typeface are listed in [CREDITS.md](CREDITS.md), and the licence texts are in [licenses.txt](licenses.txt).

This repository holds the finished app, not its source code.
