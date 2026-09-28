**Do I need Mekanism, Powah or another tech mod?**
No. Any mod that produces or uses Forge Energy works with Energy Drawers.

**My cable says the drawer holds 2,147,483,647 FE, but the front says more.**
Both are right. That is the most the standard energy interface can report. See [[Compatibility]].

**My drawer does not give energy to my machine.**
Energy Drawers push into their neighbours on their own. Check that `PUSH_TO_NEIGHBOURS` is `true` in the [[Configuration]], and that the machine accepts FE on that side.

**The Storage Controller's screen does not show energy.**
Functional Storage builds that screen for items and fluids only. Look at the controller with Jade or The One Probe to see the energy total. See [[Storage Controller]].

**Can I lock an Energy Drawer?**
Locking makes a drawer remember what it holds when it is empty. Energy has only one kind, so there is nothing to remember: an Energy Drawer does not need locking.

**Can I put it in my modpack?**
Yes, as long as you ship the published jar unmodified.

**Fabric? Other Minecraft versions?**
No. Functional Storage is NeoForge on 1.21.1, and so is this mod.

**What will the next drawer be?**
Mekanism chemicals. Suggest the one after that in the [issues](https://github.com/DrimoZ/ImmaterialDrawers/issues/new/choose).
