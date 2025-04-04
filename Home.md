![Import Export](https://github.com/user-attachments/assets/87a6d3e6-60fc-49c7-9435-a2d7164f1183)

### What is the purpose of this asset?

I often times find myself working with assets in higher engine versions, and when it comes to getting those assets back in engine 5.0, there's no simple way to transfer them over. Migration fails because once assets come from a higher engine version, they are unreadable.

Bulk exporting works but can open a pop-up window for each asset, basically requiring manual processing for each import. When you have 10+ assets, it becomes painfully tedious.

This asset solves that problem by bulk exporting the assets to a specific folder, and in the target project, you can bulk import with a click of a button.

This was currently works for:
* Animations
* Skeletal Meshes (without materials)
* Static Meshes (without materials)

I will look into seeing how to seamless export meshes with their materials & textures intact in future updates