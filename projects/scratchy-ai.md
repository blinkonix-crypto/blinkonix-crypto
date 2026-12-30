<p align="center"><img src="../assets/scratchy-ai.svg" alt="Scratchy AI: from a photo of a garment to a flat drawing and a tech pack" width="100%"></p>

# Scratchy AI

Photograph a piece of clothing and get what a factory needs: a flat drawing, a tech pack and a size chart.

### The problem

A photo shows what a garment looks like. A factory needs to know how it is made: outline, seams, pockets, measurements, tolerances. The photo alone doesn't say.

### How it works

1. The garment is cut out of the photo and its outline is traced.
2. The outline is fitted against several templates, and the closest one wins.
3. The app reads construction details from the photo: sleeve type, pockets, hem, zip.
4. The result is a clean vector drawing, front and back, and a tech pack with callouts, a measurement page and an editable size table.

Logos and lettering are never redrawn by a generative model. They are cut from the photo and placed on the drawing as they were.

### The hard part

Real photos. Sleeves lie on the body and merge with it, so they had to be separated first. White shirts on white backgrounds had no visible border, so the app now falls back to searching for edges.

### Status

MVP in progress. On our reference set, 39 of 42 garments trace. The three that don't are trousers shot at an angle, a top photographed on a person, and a cap. Construction reading still makes mistakes, for example with some raglan sleeves.

### Next

Checking the whole route from photo to finished tech pack on five real photos, and finishing the step-by-step wizard.

[Back to the lab](../README.md)
