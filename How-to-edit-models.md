Welcome to the Nexus-Buddy-Hades-2 wiki!
This will be the initial documentation on how to find, decompress, extract, modify, patch, and re compress 3d models in hades 2.
step 1
pull down the lz4 python files and use the python lz.py -d {.\filename} to decompress, and  lz.py -c {.\filename} to recompress

step 2 
install nexus buddy, you can review the files using the gr2_viewer bundled with the app.

step 3:
to extract the 3d model, to nb2 using nexus

step 4
install and setup blender 2.79, import scripts

step 5
import to blender, make edits, export to  br2
step 5x: remove uv map if you dont want to link a texture.
apply weights on all vertices or else it will fail.
match modifiers to armature (skeleton)


step 6, replace meshes with new br2

step 7, apply modifiers to original modiers. modifiers use .dd3 files if no modifiers exist

step 8
compress  lz.py -c {.\new gr2 file path} to recompress

animation:
continuing from step 5;
step 5.b
extract animation. using nexus
step5c
import animation into same 3d model as mesh

step 5d
edit or creat animation

step 6 export mesh to fbx as well


step 8
import original gr2 animation
step 7, import animation form fbx file. make sure there are no meshes
export to gr2 , either make the same name to overwrite the mesh (i.e _idle). or make a new file and reference the new animation through the sjson file.

additional thoughts:
boundary issue:

fully custom models and bone struct

theory:

future if the project doesn't immediately get forgotten about:






reference links:
nexus buddy 2 source: https://forums.civfanatics.com/threads/nexus-buddy-2-granny-editor-for-civ-5.496855/
extract models: https://forums.civfanatics.com/threads/extract-gr2-to-blender-with-mesh-and-skeleton-and-re-export-to-gr2.495207/
editing animations: https://forums.civfanatics.com/threads/extract-gr2-animations-into-blender-and-re-import-to-civ-v-civ-be.564873/
blender scripts: https://forums.civfanatics.com/resources/blender-scripts-for-civilization-v-and-civilization-vi.25925/
compress and decompress lz4: https://github.com/Huss-9/LZ4-Compression-algorithm
blender 2.79: https://download.blender.org/release/Blender2.79/
blender 2.49: https://download.blender.org/release/Blender2.49b/