In summer 2025 i came in Bali for the [Dinacon](https://2025.dinacon.org) event at [Sea Communities](https://www.seacommunities.com/). During the summer we experimented and make some tags from recycled aluminum cans. The main idea was making some tags that last long in sea water on coral restoration tables.

![A tag example during our stay in Bali](./coraltags/img/tags_example1.jpg)


# What you need

- A bunch of empty soda cans.
- A soda can slicer.
- A [BrailleRAP](https://www.braillerap.org/en)..
- A bunch of paper sheets.
- Tape, painter blue tape work fine.
- [**DesktopBrailleRAP**](https://github.com/braillerap/DesktopBrailleRAP/releases) and [**Inkscape**](https://inkscape.org/) software.

# Slicing soda cans

During [Dinacon](https:/2025.dinacon.org), we experimented some can slicers. [This one is 3d printable and work fine](https://www.printables.com/model/1167253-soda-can-slicer). Of course you can open cans with a knife or scissors, but you will have far better results and clean edges with a can slicer. Remind that aluminum foil cut from soda cannister, can be very sharp ! beware of your fingers ! You'll find this [ring](./coraltags/canring-canring2.stl) useful to hold the can when you have cut bottom or top.

![Saad slicing some soda cans during Dinacon](./coraltags/img/slicing_can.jpg "Saad slicing some soda cans during Dinacon").
![Sliced cans, notice the clean edge](./coraltags/img/sliced_can.jpg "Sliced cans, notice the clean edge")

Once you get rid of top and bottom parts of the can, open the resulting cylinder with metal scissors and flatten the aluminum foil by sliding it along the edge of a table.

# Preparing aluminum foils for embossing

You can use aluminum foils straight away in the BrailleRAP, taping the foil on a 160g paper sheet will give you better results, and you don't need to adjust speed and acceleration. Once taped on paper you can use the aluminum foil as you would use standard paper. Don't worry of the tape position on the foil, you can emboss the aluminum foil thru the tape without quality drop. Remind to tape the aluminum foil on the suitable position correlated with your DesktopBrailleRAP document if you want to emboss the foil.

![taped aluminum foil on 160g paper sheet](./coraltags/img/taped_foil.jpg "taped aluminum foil on 160g paper sheet")

# Preparing DesktopBrailleRAP ready SVG file

## The fast easy way

Use any wysiwyg editor you love to make your tags schematics. Remember that DesktopBrailleRAP use edges as vectors and "fill" these vectors with embossed dots. Take account of the foil dimension for your tag creation, you don't want a tag half embossed on aluminum, and half on paper.

With your beloved software, print your document in **pdf** format.

With **Inkscape** import the pdf document, with these importation options:

![Inkscape import menu](./coraltags/img/coral_tags_inkscape_import.png)

![Importation options](./coraltags/img/coral_tags_inkscpape_import_options.png)

As DesktopBrailleRAP wil try to translate any text string in the final SVG document, you need to use the option **Draw all text**, this ensure that all characters in your document are translated in vector graphics.

Once your pdf is in **Inkscape** you can edit it, before saving your document in SVG format check:
- Your **Inkscape** document must be in **mm** units and in scale **1.0**.
- Your **Inkscape** document must be resized to fit your graphics
- Uncheck the **border** property to avoid unwanted rectangle around your graphic.

![Document properties before saving the SVG file](./coraltags/img/coral_tags_docproperties_final.png)

Save your tag in a **SVG** document. You are now ready to use the SVG document with **DesktopBrailleRAP**.

## The best way

Many softwares allowes you to build some vector graphics (word, openoffice ...). In fact they often use hidden geometries that will be reported on the tags, and it can result in les beautiful tags. The main issue you will also faced is that when you translate a standard character in vector graphic, standard process translate the stroke of the character in path, and the result is a character with 2 path and it will look like "doubled" once embossed. This is a standard issue in digital fabrication, you face the same issue in laser cutting or cnc.

![Tags creation method compared](./coraltags/img/coral_tags_process_comp.jpg "The two methods compared")

Instead of using a complex series of softwares, we will simply use **Inkscape** as it it is a native vector graphics creation tool.

### Creating the document

Create a new document in **Inkscape**, use the document properties to be sure to use **mm** units, suppress the document border and set the scale to 1.0.

![document properties to set at start in Inkscape](./coraltags/img/coral_tags_docproperties.png)

You can draw the tag border with **Inkscape** tool, you may find useful to open this templates. Open the template file with inkscape, copy the label you love, and paste it in your document.
The tag templates file is available [here](./coraltags/tags_template.svg), simply use the "save link as" feature of your browser.

### Create a text suitable for embossing

With the **Inkscape** text tool, create your tag label with a standard font like "Arial" or "Sans-Serif", select a font size and apply the text properties.

![Inkscape text properties](./coraltags/img/coral_tags_vector_test.png)

we will now translate the text in single beautiful vectors path using the **hershey** extension. Select the text with the mouse selection, use the option "Extensions/text/Hershey text" in the main menu.

![Hershey extension menu](./coraltags/img/coral_tags_hershey_ext.png)

In the Hershey option, select the **hershey-sans-stroke** font and activate the option **preserve original text**.
![Hershey extension options](./coraltags/img/coral_tags_hershey_option.png)

At then of the hershey process, you get another object with your text represented as a single beautiful path. If everything is ok, you can delete the original text object.

![Hershey process result](./coraltags/img/coral_tags_after_hershey.png)

Now you need to center the vectorized text on your tag. Select the text with the mouse, and select the tag with the mouse while pressing the `CTRL` key. Once you have the 2 elements selected (the tag stroke and the text), you can use the horizontal center and verticla center feature to center the text on the tag stroke.

![Center text on tag](./coraltags/img/coral_tags_center_vector.png)

When your tag is ready, you need to reduce the document size, just to have the SVG file using only needed size to display the tag. We will use the **document properties** on menu file/document properties to do that.

![The document properties menu](./coraltags/img/coral_tags_docproperties.png)

Once the Document properties are displayed, use the **resize to content** button.

![Document properties dialog box](./coraltags/img/coral_tags_docproperties_final.png) 

You can now save your tag as SVG file, and use it with **DesktopBrailleRAP**.

# Use **DesktopBrailleRAP** to emboss the tag

Insert the aluminum foil taped on a piece of paper in  the BrailleRAP and start **DesktopBrailleRAP** software.

Open **DesktopBrailleRAP** software and use the **SVG import** feature. Use the **Import** button to select your tag SVG file.

![DesktopBrailleRAP import SVG feature](./coraltags/img/coral_tags_desktopbrap_importsvg.png)


Once the tag imported in DesktopBrailleRAP, you need the set the position of your tag according to the position of the aluminum foil on the paper sheet. Use the **position** feature to set the position of your tag.

![DesktopBrailleRAP position feature](./coraltags/img/coral_tags_desktopbrap_position.png)

Select the tag with the mouse, and enter the tag desired X,Y position in the position section. Then use the **set position** button.

![DesktopBrailleRAP screenshot with tag on the top left](./coraltags/img/coral_tags_desktopbrap_positionok.png)

The last step is to set good option for aluminum embossing. Display the application options with the menu "Options". In option you should select **Forward Only** as path optimization and **step delta along path** to 1.8 (or select the aluminum preset depending on your version).

![DesktopBrailleRAP options](./coraltags/img/coral_tags_desktopbrap_option_step.png)

Your are now ready to go to the **Print** page and use the **Print** button to emboss your tag on the aluminum foil.

![Two tags embossed on aluminum foil from a recycled can](./coraltags/img/coral_tags_justembossed.jpg "Two tags embossed on aluminum foil from a recycled can").

Once BrailleRAP end the embossing process, use some scissors to get you tags and enjoy.

![Example of tags used on coral reef](./coraltags/img/coral_tags.jpg "Example of tags used on coral reef")


![a view of Sea Community sea shore](./coraltags/img/shore.jpg)
