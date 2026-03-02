![OhSnapArt](https://github.com/user-attachments/assets/07f72897-6ae0-4962-9c40-6937d0bd1422)


# Quick start

After installing the plugin from the marketplace (or compiling it yourself, but we won't go into that here), begin by ensuring that the plugin is enabled.

<img width="auto" height="auto" alt="Screenshot 2025-11-20 at 17 22 00" src="https://github.com/user-attachments/assets/b54a7471-cccd-4852-a13d-e4a5fcdf6a05" />

Then, you should see the entries in the Level Editor Context Snapping submenu show up when you have two actors selected.

### How do I use it?
Once installed & enabled, Oh Snap provides two Level Editor commands: _Snap A to B_ and its inverse, _Snap B to A_.

To use these snapping commands: 
1. With a Level loaded in the Editor, begin by selecting two actors.
2. Once selected, right-click on them, either in the Level Outliner or in the viewport. 
3. Under the "Snapping" submenu, you will find these commands listed as "Snap to", plus the Actor name. For example, if you select two actors, one called "Sphere" and one called "Cone", selecting "Snap to Sphere" will snap the **Cone** to the **Sphere**. Similarly, selecting the "Snap to Cone" will snap the **Sphere** to the **Cone**.

### How do I use Keyboard Shortcuts?
You can find the Keyboard Shortcuts and customize their bindings by going to **Editor Preferences** and searching for "Snap A to B" (or "Snap B to A").

### How do I customize the Snapping behavior?
To customize what Transform components are included when snapping Actors to each other (such as excluding T/R/S or specific channels), go to `Editor Preferences -> Level Editor -> Snapping`, or more easily, hold down `Alt` (Opt on Mac) to see the Snapping Options window prior to snapping.
