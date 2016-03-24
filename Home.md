## Adobe Illustrator to SVG Tips


---

## Layer naming conventions

- Don't start with a number in layer name
- Don't use ```_``` in layer name
- You can use ```[SPACE]``` and it will be changed as ```_```
- Layer name are global, so using same name on different layer will cause an automatic changes

---

## Save Options

- Save as SVG 1.1
- Set ```Output fewer <tspan> elements``` to true
- Images Location: use ```Link```
- Fonts: ```None (Use System Fonts)```
- Do preserve Illustrator Edit capabilities

---

## Artboard 

- Use ```pixel``` as unit
- Use RGB color space only
- The size of the artboard will become the viewport of the prototype

---


    
## Font options

- You can use fonts installed on your computer but they will work only on your computer.
- Alternatively you can convert all text as outline in the SVG part only, a little bit heavier and text cannot be changed in runtime
- You can use GoogleFont, both on your local computer and on remote files as well
- You can use FontSquirrel and the Font-face declaration



---

## Images

- Can be linked (best option but you need to relink them from within AI if you move the file somewhere)
- Can be embed but pollute the svg code, not a good solution, hard to read




---

## Supported features are:

- gradients
- transparency
- compound shapes
- masks

---

## Don't use this native AI features (emulate with external image if you can't live without)

- Mesh
- Effects
- Filters
- Patterns

