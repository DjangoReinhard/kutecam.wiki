# Drill Operation

Select a circle or cylinder face from a hole and then choose
**Main menue -> Operations -> New -> Drill Cycle**.

![Drill Operation](res/kcw-drill001.jpg)

        A drill operation is an operation for that many targets you like
          with ONE drill tool,
               ONE diameter
           and ONE drilling depth.

You can select drill targets by clicking on a circle or by selecting a cylinder face. The latter has the advantage, that kuteCAM can determine the depth of the hole. You can always overwrite that value by changing "**Depth**" value.

The diameter of the selected circle or cylinder face is used for your information only (notebook tab "**Targets**"). That means, you can select a hole with diameter 6.8mm and a hole of M8 and drill both with the same drill operation.

![Drill Operation](res/kcw-drill002.jpg)

Drilling works with canned cycles:
- **G76** - fine Boring Cycle
- **G81** - Spot Drill Cycle
- **G82** - drill with Dwell
- **G83** - Peck drilling
- **G84** - Tapping
- **G85** - Boring Cycle

Each may require different parameters. Set them in UI and postprocessor takes the one it needs.

For convenience you can select a face with many holes. Then create a Drill Operation. kuteCAM treats every circle in the selected face as drill target. Most probably not what you want ...

... so go to notebook tab **Targets**, select the unwanted drill target (*radius / position*) and press **[Delete]**.

![Drill Operation](res/kcw-drill003.jpg)

To select hidden/unreachable surfaces you can use the clip functionality of **kuteCAM**: **Main menue -> View -> clip View**.
You can modify origin and direction of cutplane.
When you want to unclip the view, just use the same menu entry and deselect "enable Clipping" checkbox.

![Drill Secrets](res/kc-clip02.jpg)


## Note:
        if you need to select a different tool, set **Speed [Vc]** to 0. Only if speed is set to 0,
        the default cutting parameters of the new tools are imported.

        That step is used to protect your changes.

---
[Wiki Home](https://github.com/DjangoReinhard/kutecam/wiki)
