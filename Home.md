
# feature ideas
## most likely next version
- [x] ~~adding local parameter `-p $FABHOUSE`/`--production $FABHOUSE` to generate a zipfile with gerbers, and bom+position files readable by the importer of the fabhouse. eg jlcpcb needs special headers in BoM~~ - this is in latest kibot already included and needs no further changes by kicad-exports
- [x] include 3d parts in model output
- [ ] [kicad-boardview](https://github.com/whitequark/kicad-boardview)

## some when
- [ ] update to Kicad v6
- [ ] map 2d plots to 3d step models
- [ ] get some nice pinout drawings, like https://github.com/sparkfun/Graphical_Datasheets

## tools I would love to see integrated into kibot
- [ ] [kikit](https://github.com/yaqwsx/KiKit/releases/)

---

# known bugs
- pcbdraw seems to crash on cirular PCBs, but you can work around by using four arcs
- images plotted are not cropped at the PCB edge cuts, it includes all data from all layers. 