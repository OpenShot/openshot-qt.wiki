The following interactions and verifications should be done on OpenShot Video Editor before each release. They should also be done on all supported operating systems (Linux, Mac, and Windows). This list of tests is designed to verify the basic features and behavior of OpenShot, and to ensure no major regressions have happened during a release cycle. Once all these tests have passed, we are **go for launch**! :rocket: 

## Files
   - [ ] Drag and drop on Project Files (video, image, audio)
   - [ ] Drag and drop on Timeline (video, image, audio)
   - [ ] Use Add File dialog (video, image, audio)
   - [ ] Delete multiple files from Project Files
   - [ ] View file properties (video, image, audio)
   - [ ] Toggle between Thumbnail and Details view
   - [ ] Preview files (video, image, audio)
   - [ ] Split files (video, image, audio)
   - [ ] Details view: add tags to files
   - [ ] Filter files, type (video, audio, image) and tags
   - [ ] Drag and drop image sequence into Project Files, verify preview and timeline preview works

## Clips
   - [ ] Drag and drop Project Files onto timeline (video, image, audio)
   - [ ] Move single clip, and scrub timeline to verify preview
   - [ ] Move multiple clips, and scrub timeline to verify preview
   - [ ] Overlap two clips, transition should be automatically created
   - [ ] Context menu: fade clip in and out
   - [ ] Context menu: animate clip in and out
   - [ ] Split clip: move playhead over clip, and right click on clip
   - [ ] Split clips: move playhead over multiple clips, and right click on timeline
   - [ ] Remove single clip and multiple clips
   - [ ] Remove project file, and verify all matching clips are also removed
   - [ ] Verify snapping toggle works on timeline
   - [ ] Verify zoom slider works (and CTRL+scroll wheel)
   - [ ] Verify middle mouse click/drag moves the timeline scrollbars
   - [ ] Add to Timeline: verify adding multiple clips to timeline works

## Properties
   - [ ] Hide properties dock, view clip properties
   - [ ] Filter properties
   - [ ] Use property dropdown to select different selected clips
   - [ ] Adjust scale_x, scale_y, location_x, location_y, alpha, and rotation
   - [ ] Change waveform color property (verify color picker works)
   - [ ] Remove selected clip when properties are visible

## Effects
   - [ ] Filter effects
   - [ ] Drag and drop chromakey effect
   - [ ] Adjust color and fuzz, and verify color is removed
   - [ ] Drag and drop bars effect
   - [ ] Adjust top, bottom, left, and right sides of bars
   - [ ] Toggle between 2 effects on 1 clip (properties dropdown)
   - [ ] Remove selected effect, verify effect removal in preview

## Projects
   - [ ] New project should clear the current one (and prompt to save if changes were made)
   - [ ] Add files (video, audio, image) to project and timeline
   - [ ] Save project / Save project as: both should prompt for a project location and name
   - [ ] New project, to clear the saved one above
   - [ ] Open project, to reload the saved project from above
   - [ ] Undo/Redo history should still be intact, undo a few times, redo a few times
   - [ ] Change profile to 'VTC NTSC', verify preview is smaller
   - [ ] Change profile to 'HD 720p 30 fps', verify preview is clearer
   - [ ] Full screen button should make window large and small again when toggled
   - [ ] Verify profile is correctly set when loading saved project
 
## Exports
   - [ ] Simple: choose each profile in list (to verify formats and quality settings load for each one)
   - [ ] Simple: Export a video: All Formats, MP4 (h.264), high quality (non crf)
   - [ ] Simple: Export a video: All Formats, MP4 (h.264), low quality (non crf)
   - [ ] Verify file sizes are different for both videos above
   - [ ] Simple: Export a video: All Formats, WEBM (vp9), high quality (crf)
   - [ ] Simple: Export a video: All Formats, WEBM (vp9), low quality (crf)
   - [ ] Verify file sizes are different for both videos above

## Titles
   - [ ] Set SVG editor path and Blender path in preferences
   - [ ] Create title, it should appear in Project Files, and preview correctly on timeline
   - [ ] Edit the created title, both in the title editor, and using Inkscape/Advanced button
   - [ ] Duplicate title in Project Files, and verify new file is created and previews correctly
   - [ ] Create animated title, it should appear in Project Files, and preview correctly on timeline
   - [ ] Test with latest version of Blender (blender.org)

## Misc
   - [ ] Verify all help menus work correctly
   - [ ] Verify version in About screen
   - [ ] Verify About screen's 3 buttons (Credits, License, and Close)
   - [ ] Verify credits load with names and data, and filters correctly
   - [ ] Verify Views->Simple and Views->Advanced work correctly
   - [ ] Delete ~/.openshot_qt/ folder, and verify initial settings and screen size and layout
