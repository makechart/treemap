# Change Logs

## v0.0.9

 - add style presets ( `mod.styles` ): `default`, `bottom` ( legend below ), `large` ( large text ), `minimal`

## v0.0.8

 - fix bug: colors depended on how many times the chart was drawn ( the legend, in a different order than the marks, took colors first, and setting the palette reset that only on the first draw ), so the editor and the shared page could color categories differently. colors are now assigned in data order ( first appearance gets the first color ). snapshots updated


## v0.0.7

 - specify the `@makechart/base` version in `extend` ( `^0.2.2` ), instead of always loading the latest base ( main )


## v0.0.6

 - color blocks and legend by category name instead of the internal id, so a palette `tag` pins a category to its color
 - add test case `palette:tag`


## v0.0.5

 - add `tabinfo`: descriptions ( en / zh-TW ) of the config sections, shown on the section tabs in the makechart style panel ( needs @plotdb/chart >= 3.17.0 )


## v0.0.4

 - add `desc` ( en / zh-TW ) to the config items, shown under the label in the makechart style panel


## v0.0.3

 - extend the lite base ( `@makechart/base` `lite/index.html`, no d3 ): needs `@makechart/base` >= 0.2.0
   and `@plotdb/chart` >= 3.7.0. scales / shapes / transitions use `chart.utils`, and transitions run on
   `chart.anim`, so animation can be recorded frame by frame ( `anim.manual` / `step` )
 - `d3-hierarchy` is loaded as a dependency for stratify / treemap
 - add test cases ( `test/index.ls`, run with `npm test` via `@makechart/viewer` )


## v0.0.2

 - fix bug: potential bug of accessing hierarchy.children which is undefined 
 - fix bug: skip resize if @hierarchy is not available


## v0.0.1

init release
