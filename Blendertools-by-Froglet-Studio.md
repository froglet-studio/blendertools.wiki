Tools for Blender by Froglet Studio

Tools:
- Marker Manager
- Text Manager

# Marker Manager

## Version 0.4
- Pinn collection to action. New panel in the action editor. Only when there is an active 
- Overwrite action collection on object selection - if a collection is pinned to an action and there is also a collection pinned to an object, the objects collection is ignored unless you check the overwrite checkbox in the object's pinn collection panel. 
- Object's pinn collection panel now only appears, when there is an active object
- Locking markers in now possible in the markers panels. You can select markers but not add or change markers.
- Marker details below the markers panel has been removed. You can change every detail directly in the list.

## Version 0.3
- Pinn Collection to object. A New Panel in the object tab and in 3DView allows to select a marker collection per object.
When you select this object, this marker collection is automatically set. Short: different markers for different objects
- Panel is now available in all Node Editors and 3DView
- All Panels are Optional now, Set where you want the Panels to apear in the Addon Preferences (Where you Add/Remove Addons, select Marker Manager)

Bugs fixed:
- A bug that caused to automatically add a new marker, after clearing a collection
- A bug that doesn't set highest index of a collection after deleting the last member

## Version 0.2
- When installing the addon, existing markers are being added to the default collection
- Adding markers via menu or shortcut now works as expected
- register/unregister cleaned up
- Panels added to Graph, NLA, Sequencer sidebar
- wiki url added

## Version 0.1
- Panel for markers and marker collections in Dopesheet and timeline sidebar
- create marker collections
- marker options in the marker panel: Frame, Camera, Name
- Framestep. Jump a certain amount of frames after adding a marker. Allows to quickly add many markers.

# Text Manager

## Version 0.1
- Text browser panel in the Texteditor sidebar
- New, Save, Save as, Open, Make external - buttons in the panel
- Automatically reload changed files - checkbox - external files only
- Automatically run script, when externally changed - checkbox - external files only
- Manual resolve conflict button - external files only
- Manual reload button - external files only