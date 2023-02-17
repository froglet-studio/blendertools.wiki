Tools for Blender by Froglet Studio

Tools:
-Addon Loader
- Settings Manager
- Marker Manager
- Text Manager


# Addon Loader
## Version 0.1
- Load an external File
- Install/Reinstall addons from the external file
- Acces in the Settings -> Addons -> Addon Loader

# Settings Manager
## Version 0.1
- Configure in Panel in Properties -> Scene - > Settings Manager 
- Save Settings in Sets:
  - start frame, end frame, frame step, current_frame
  - output, filename, format, image_quality, image_compression, overwrite
  - camera, view_layer
  - resolution_x, resolution_y resolution_percentage"
  - renderengine
  - cycles_samples_render_min, cycles_samples_render_max, cycles_samples_viewport_min, cycles_samples_viewport_max
  - evee_samples_render, evee_samples_viewport
- Assign sets to one of three categories: Edit, Render, Other (individual categories are comming)
- Add collections and objecs to this sets and save visibility attributes
- Create complex (and simple) set chains by parenting 
- Quickly acces this sets in the 3D View via a Quick Acced Panel

# Marker Manager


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